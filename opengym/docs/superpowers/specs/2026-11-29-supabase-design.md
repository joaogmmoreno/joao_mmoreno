# Design: openGym no Supabase, com planos

Data: 2026-11-29
Base: fork de `DuarteSantos8/openGym`, commit `e4a68a94` (2026-11-15), copiado para `joao_mmoreno/opengym/`.

## Intenção

Transformar o openGym num app nosso, multiusuário, com os dados de cada usuário guardados no
Supabase em tabelas de verdade. O motivo: poder consultar a base com SQL para montar fichas de
treino, acompanhar a evolução de cada usuário e fazer análises no futuro.

O app terá planos de assinatura: `basic`, `premium`, `pro`, `vip`. Por enquanto tudo fica liberado
no `pro`, e as features vão sendo distribuídas entre os planos conforme o app cresce.

## Objetivos

- Dados de cada usuário em tabelas normalizadas no Supabase (Postgres), consultáveis por SQL.
- RLS em todas as tabelas: cada usuário só lê e escreve o que é dele.
- Controle de acesso por plano, no banco (RLS) e no app (esconder o que o plano não libera).
- Fichas (routines) criadas direto no banco por nós aparecem no app do usuário.
- Login pelo Supabase Auth.
- O app continua funcionando offline e sincroniza quando volta a conexão.

## Não objetivos (fase 1)

- Cobrança/pagamento real (Stripe etc.). O plano é trocado à mão pelo admin.
- Apps nativos (Android/iPhone), relógios (Apple Watch, Wear OS, Garmin, Zepp).
- AI coach, MCP, integrações/webhooks, Web Push, trainers, compartilhamento, WebDAV.
- Manter o backend `api/` (Node + arquivos JSON). Ele sai de cena para o app web.

## Antiobjetivos (seria fracasso mesmo funcionando)

- Um usuário conseguir ver ou alterar dados de outro.
- Usuário conseguir trocar o próprio plano.
- Perder treinos registrados offline ou em dois aparelhos ao mesmo tempo.
- Quebrar a lógica de treino existente (progressão, 1RM, aquecimento, recovery).

## Restrições

- **Licença AGPL-3.0**: se o app modificado for oferecido a usuários pela rede, o código-fonte
  modificado precisa estar disponível para eles. Manter LICENSE e avisos.
- **Mídia dos exercícios** (Gym visual) não é AGPL. Só os arquivos de 180 px podem ir para repo,
  web ou servidor. Nunca maiores. Uso comercial (planos pagos) precisa ser conferido com a licença
  da Gym visual antes de cobrar. Nunca mandar a mídia para ferramenta de IA.
- O cliente inteiro (812 arquivos em `frontend/src/lib`) trabalha sobre um documento de estado
  único `S` (Zustand, `store/useStore.js`). Reescrever essa lógica está fora de questão.
- Dados de treino e corpo são dados de saúde (LGPD, dado sensível): consentimento explícito
  para guardar e analisar, e forma de apagar a conta.

## Abordagens consideradas

| | Como | Troca |
|---|---|---|
| A. JSON por usuário | uma linha `user_state(user_id, doc jsonb)` | quase zero mudança no app; consultas ruins, fichas no banco não chegam ao app |
| B. JSON + projeção | app grava o JSON; trigger copia para tabelas | app intacto, análise boa; tabelas são só leitura, fichas no banco não chegam ao app |
| **C. Tabelas como fonte da verdade (escolhida)** | app lê e grava nas tabelas por um adaptador | mais trabalho no sync; é a única que permite montar fichas pelo banco |

Escolhida **C**, porque o usuário quer criar fichas e dados direto no banco e vê-los no app,
o que A e B não permitem.

## Como (decidido)

### Adaptador de sync na borda

O store `S` continua igual dentro do app. Um módulo novo `lib/supabase-sync.js` faz a ponte:

- **Ler**: ao entrar, busca as tabelas do usuário e monta `S` (`rowsToState`).
- **Gravar**: ao mudar `S`, calcula o que mudou por entidade (`stateToRows` + diff contra o último
  estado sincronizado) e faz `upsert` por linha.
- **Offline**: `S` segue no `localStorage`; as escritas pendentes vão para uma fila (outbox) no
  `localStorage` e são enviadas quando houver conexão.
- **Conflito**: cada linha tem `updated_at`; vence a escrita mais nova por linha. Apagar é
  `deleted_at` (soft delete), para o apagado não voltar de outro aparelho.
- **Fichas do banco**: Supabase Realtime (ou nova leitura ao abrir o app) traz linhas criadas por
  fora para dentro de `S`.

`lib/api.js` deixa de chamar `/api/data`; login, registro e sessão passam pelo `supabase-js`.
As funções puras de `lib/` ficam intactas e ganham testes para `rowsToState`/`stateToRows`
(ida e volta sem perda).

### Tabelas (schema `public`)

Todas com `user_id uuid references auth.users`, `created_at`, `updated_at`, `deleted_at`.

- `profiles`: `id` (= auth uid), `display_name`, `plan` (fk `plans.id`, default `'pro'`),
  `settings jsonb` (as ~90 preferências de `S`: unidade, tema, timers, placas etc.),
  `consent_at`, `is_admin bool`.
- `routines`: ficha. `id`, `user_id`, `name`, `weekday` / ordem na rotação, `created_by`
  (uid de quem montou; pode ser admin), `notes`.
- `routine_exercises`: `routine_id`, `position`, `exercise_id`, séries/reps/carga alvo,
  descanso, regra de progressão, superset group, `extra jsonb`.
- `workouts`: sessão feita. `id`, `user_id`, `routine_id`, `started_at`, `finished_at`,
  `effort`, `notes`, `extra jsonb`.
- `workout_sets`: `workout_id`, `exercise_id`, `position`, `set_index`, `kind`
  (normal/warmup/drop/rest-pause), `weight_kg`, `reps`, `seconds`, `distance`, `speed`, `rpe`, `done`.
- `body_weight`: `user_id`, `date`, `kg`.
- `measurements`: `user_id`, `date`, `values jsonb` (circunferências e campos próprios).
- `custom_exercises`: exercícios criados pelo usuário.
- `exercise_state`: por usuário e exercício: carga atual (`exWeights`), notas, aliases, favorito.

Campos de `S` que não caberem nessas colunas vão para `extra jsonb` da linha certa, para nada
se perder. O catálogo de 5.632 exercícios continua no app (arquivos estáticos), não no banco;
`exercise_id` é o id do catálogo ou de `custom_exercises`.

### Planos

- `plans(id text pk, name, rank int)`: `basic`(1), `premium`(2), `pro`(3), `vip`(4).
- `features(id text pk, description)`: uma linha por feature (ex: `routines.unlimited`,
  `progress.charts`, `export.csv`).
- `plan_features(plan_id, feature_id)`: o que cada plano libera. Começa com todas as features
  em `pro` (e em `vip`, que inclui o `pro`).
- Função `public.has_feature(feature text) returns bool` (security definer): olha o plano do
  usuário logado. Usada nas policies de RLS onde a feature precisa de bloqueio no banco.
- No app: `lib/plan.js` com `can(feature)`, lido de uma view `my_features`.
- Durante o desenvolvimento, todo usuário novo nasce em `pro` (default da coluna).

### RLS

- Toda tabela: `user_id = auth.uid()` para select/insert/update/delete.
- `profiles`: o usuário pode atualizar o próprio perfil, **menos** `plan` e `is_admin`
  (trigger que bloqueia a mudança se não for service role ou admin).
- `plans`, `features`, `plan_features`: leitura para todos os logados, escrita só service role.
- Admin (`is_admin = true`): pode ler tudo e criar `routines` para qualquer usuário
  (`created_by` = admin, `user_id` = aluno).
- Análises: pelo SQL editor do Supabase (service role, passa por cima da RLS) e por views no
  schema `analytics` (ex: volume por semana, PRs, evolução de peso), sem acesso pelo app.

### Login

Supabase Auth com e-mail/senha e Google. As telas de passkey, convite e pareamento de aparelho
saem da fase 1. Um trigger em `auth.users` cria a linha em `profiles`.

### Consentimento (LGPD)

A tela de consentimento existente (`consent.js` no backend, telas no front) é adaptada:
aceite grava `profiles.consent_at`; sem aceite, nada é sincronizado. Botão de apagar conta
apaga as linhas do usuário (cascade).

### Idioma

`pt-BR` como idioma padrão (já existe pack de tradução).

## Fases

1. Schema, RLS, planos e seeds (migrations SQL em `supabase/migrations/`), com testes de RLS.
2. Login pelo Supabase Auth no front.
3. Adaptador de sync (`rowsToState`/`stateToRows`, outbox, conflito), com testes de ida e volta.
4. `lib/plan.js` e gates no app.
5. Views de `analytics` e um exemplo de ficha criada pelo banco aparecendo no app.
6. Deploy do front (site estático).

## Deixado para quem for construir

- Nomes exatos de colunas a partir dos campos reais de `S`.
- Lista inicial de `features`.
- Onde hospedar o front (ex: Vercel/Netlify/Cloudflare Pages).
- Se Realtime é necessário já na fase 1 ou se ler ao abrir o app basta.

## Precisa do usuário antes de construir

- Projeto Supabase: URL e chaves (`anon` no app; `service_role` nunca no app).
