# CorpoFit AI

Plataforma fitness SaaS em português, construída **sobre o openGym** (rastreador de treino de código aberto, AGPL-3.0). O CorpoFit AI mantém o que o openGym já faz muito bem (planos de treino, registro guiado de sessões, progressão de carga, histórico e evolução, o Coach de IA, painel admin) e acrescenta o que falta para vender: contas por e-mail, planos Gratuito/Premium, cobrança recorrente pelo **Asaas** (cartão, Pix Automático e Pix mensal), limites e consumo da IA por plano, painel financeiro e site público.

O nome, as cores e o e-mail de suporte ficam centralizados e são fáceis de trocar (`frontend/src/saas/brand.js`, `api/saas/brand.js`, `BRAND_NAME`, `SUPPORT_EMAIL`).

> Primeira leitura: [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) (o que está pronto, o que foi verificado e o que depende de credenciais) e [LICENSES_AND_ATTRIBUTIONS.md](LICENSES_AND_ATTRIBUTIONS.md) (obrigações da AGPL e conteúdo de terceiros).

## Arquitetura (a do openGym, preservada) e como ela roda na Vercel

<<<<<<< HEAD
```
frontend/   React 19 + Vite (PWA).  src/saas/ = site público, assinatura, checkout, admin financeiro
api/        Node puro (node:http), sem framework.  api/saas/ = planos, Asaas, webhooks, IA com limites
              api/store/ = o "disco" do openGym sobre o PostgreSQL (modo Vercel)
              api/vercel-entry.js = a função da Vercel
vercel.json dois serviços (web + api), cron, cabeçalhos
catalogue/  catálogo de exercícios em texto (as mídias NÃO sobem para a Vercel; ver licenças)
=======
[Website](https://opengym.ch) · [Live demo](https://opengym.ch/demo/) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

<a href="https://buymeacoffee.com/duartesantos"><img src="assets/readme/badge-coffee.svg" alt="Buy me a coffee" height="40"></a>
<a href="https://ko-fi.com/opengym"><img src="assets/readme/badge-kofi.svg" alt="Support openGym on Ko-fi" height="40"></a>

</div>

## Why openGym

Most workout apps keep your data on their servers, push you towards a subscription, or vanish
when the company does. openGym runs on your own box, keeps your data in a folder you control, and
is yours to fork. It still behaves like a modern app: installable on the home screen, passkey
sign-in, works offline, syncs between your phone and your laptop.

No account on someone else's server, no subscription, no ads, no telemetry. One
`docker compose up` and it's running.

The [in-browser demo](https://opengym.ch/demo/) is the real app with example data,
if you want to try it before installing anything.

## Features

**Planning**

- A routine per weekday over a library of **over 5,600 exercises** with animated demos, searchable and
  browsable by muscle on a body map. Filter by the equipment you own.
- Four starter plans (Push/Pull/Legs, Upper/Lower, Full Body, 5×5) that load as ordinary,
  editable routines.
- Every session on the Plan page and today's on Home carries a tiny body map with the muscles it
  works lit up, so you know Leg Day is legs before you open it.
- Move a session to another day without touching the weekly plan. The week starts on Monday or
  Sunday, your choice.
- Or skip the weekdays altogether: a **rotation** (A, B, C, A, ...) where the next session is
  simply the next one you haven't done, however the week went.
- Supersets, warm-up sets, drop sets and rest-pause, timed exercises (planks, hangs, carries),
  cardio by time and speed, rest time per exercise, planned deloads.
- Your own exercises, with your own photo, GIF or short video. Location data is stripped on the
  device before upload.

**Training**

- Guided sessions: today's workout starts itself, weights are pre-filled from last time, a rest
  timer runs between sets, PRs are detected as you go. On a rest day it tells you when the next
  session is.
- A quiet workout screen: one menu per exercise, the set number as the set's own menu, card or
  list view. Switches in Settings bring the old button rows back if you liked them.
- Optional effort column as RIR or RPE, colour-coded, with a plain-language line per level.
- Plate math for barbell, EZ bar, trap bar and Smith machine, worked out from the plates you own.
  Train in more than one place? Each gym keeps its own plates, dumbbells, bars and machine stacks,
  and the phone can switch to the gym you just walked into.
- Bodyweight exercises know they carry no load: log reps, add a dip belt if you use one.
- Per-side reps for lunges and single-arm work, the screen stays awake while you train, and a
  rest-timer alert can flash the screen for loud gyms.
- Swipe a set left to delete it (with Undo) or right to copy it. Pyramid sets with their own reps
  and rest per set, and a scroll wheel for any rest time up to 15 minutes, or no timer at all.
- Machine taken? A planned backup exercise swaps in with one tap and keeps the slot's sets and reps.
  Machines can carry their real weight stack, odd steps included, and progression sticks to it.
- The session's volume runs live at the end of the progress bar.

**Progress**

- Progression rules per routine or per exercise: linear, Greyskull LP, double progression through a
  visible rep range, triple progression (reps, then sets, then load), or adding time. Each target explains why it is that number; missed reps never
  add load, stalls trigger a deload.
- Estimated 1RM per exercise with its own curve, Structural Balance ratios (Poliquin, Thibaudeau,
  ATG), a year-long activity heatmap.
- A muscle map in three modes: where your volume went, what is still recovering, and what has gone
  untrained.
- Body-weight chart against a goal line, with your weekly rate and an optional lose, gain or hold
  range, and progress photos on a timeline with a before/after slider.
- Lifts as a percentage of body weight, and a running total of everything you've ever lifted.
- Edit any saved workout after the fact, log one you did on paper, or move it to the right date.
  Records are re-read from the corrected history.

**Accounts and data**

- Passkeys (Face ID, Touch ID, fingerprint) with per-profile data synced across devices. Password
  sign-in can be switched on per instance; new devices pair with a one-time code or QR.
- Two devices editing at once merge field by field instead of overwriting each other (see
  [sync](#how-sync-works)).
- Import from FitNotes, Strong, Hevy (CSV or API key), Anneal and Apple Health weight exports. Export
  everything as one JSON file, or your workouts and body data as a spreadsheet (CSV).
- Share a plan as a small file or print it as a PDF.
- Optional admin dashboard with invite-only signup and an activity log.
- 26 languages, including right-to-left Arabic and Persian, and Traditional Chinese. Exercise names and
  instructions are translated for most of them.

**On the phone and the wrist**

- Apps for iPhone, iPad and Android that work on their own (no server, no account) or connected to
  yours. Rest timer in the notification shade, reminders, and Health Connect or Apple Health in both
  directions: workouts go out, weigh-ins and heart rate per set come back in.
- A gym reminder, off by default: walk into one of your gyms and the phone nudges you to hit
  Start. Once a day at most, never after you trained, and your gyms stay on the phone.
- An Apple Watch app: tick off sets with the Digital Crown, RPE or RIR right on the wrist, a
  full-screen rest countdown, heart rate per set, a Lock button against stray crown presses, and
  complications. No watch? AirPods Pro 3 do the heart rate on iOS 26.
- Widgets and a Live Activity on the iPhone: log a set, skip the rest or jump to the next exercise
  from the Lock Screen without opening the app.

**Only what you use**

- [Modules](docs/MODULES.md): switch whole parts of the app on and off in Settings → Modules, from
  "Just training" to "Everything". Body, Health, Motivation, the Coach, seasonal themes and more
  each disappear completely while they're off, and nothing is deleted.

**Optional extras, off by default**

- An [AI coach](docs/AI_COACH.md) that drafts a week of routines and later suggests changes based on
  what you logged, and answers questions about your training. You approve every change. It runs
  on your server, or on the phone alone, with your own provider key (Anthropic, OpenAI, Gemini or
  any OpenAI-compatible endpoint, Ollama included).
- An [MCP server](mcp/README.md) so an assistant like Claude Desktop can answer questions about your
  training history, and log a workout you describe to it. Local; not part of the Docker build.
- [Integrations](docs/INTEGRATIONS.md) in one place: Apple Health, Health Connect (Garmin, Fitbit,
  Withings and friends come in through them), imports, and signed webhooks to Home Assistant, n8n or
  ntfy when you finish a workout, set a record or weigh in.

The full list of what changed release by release is in the [changelog](CHANGELOG.md).

## Quick start

You need [Docker](https://docs.docker.com/get-docker/) with Compose.

```bash
git clone https://github.com/DuarteSantos8/openGym
cd openGym
cp .env.example .env
docker compose pull      # prebuilt images, amd64 + arm64 (skip this to build from source)
docker compose up -d
>>>>>>> v1.4.6
```

**Tudo na Vercel, sem VPS:** o app é estático, a API é uma função e **todo** o estado (contas, treinos, cobranças, configurações) fica no **PostgreSQL**. O servidor do openGym lê e grava arquivos de forma síncrona; em vez de reescrevê-lo, a pasta `api/store/` fornece um sistema de arquivos virtual cujas "linhas" são do PostgreSQL, carregado por requisição e gravado ao final com controle otimista de revisão. Os timers viraram um endpoint de cron. Detalhes e limites em [DEPLOY.md](DEPLOY.md).

Em modo SaaS (`SAAS_MODE=1`, padrão na Vercel) o servidor ganha planos, Asaas e IA com limites. **Sem as variáveis, a API é o openGym de sempre** (arquivos em disco, para quem quiser hospedar em casa) e os testes originais continuam valendo.

<<<<<<< HEAD
| Camada | Onde vive na Vercel |
|---|---|
| Contas, senhas, sessões, passkeys, convites | PostgreSQL (`KvFile`: o antigo `db.json`) |
| Treinos, histórico, medidas, progressão, Coach | PostgreSQL (`KvFile`: o antigo `state-<uid>.json` e arquivos do Coach) |
| Assinaturas, cobranças, eventos do webhook, uso de IA, auditoria admin | PostgreSQL (tabelas Prisma) |
| IA | o Coach do openGym, com a chave da plataforma e os limites do plano |
=======
> [!NOTE]
> Images are published from the same tag to `ghcr.io/duartesantos8/opengym-{api,web}`
> (what `docker-compose.yml` pulls) and `registry.gitlab.com/duartesantos8/opengym/{api,web}`. Swap
> the `image:` lines if you prefer GitLab's registry, or run `docker compose up -d --build` to build
> locally. Either way you don't need Node on the host.

<details>
<summary><b>Configuration reference</b> (all through <code>.env</code>)</summary>

| Variable | What it does | Default |
|---|---|---|
| `RP_ID` | Hostname passkeys are bound to | `localhost` |
| `ORIGIN` | Full URL the app is served from | `http://localhost:8080` |
| `WEB_PORT` | Host port for the web UI | `8080` |
| `NGINX_PORT` | Port the web container listens on inside the container | `80` |
| `BACKEND` | Name of the API service that `/api` is proxied to | `api` |
| `PORT` | Port the API listens on; the web container proxies to the same value | `3000` |
| `RP_NAME` | Name shown in the passkey prompt | `openGym` |
| `SESSION_DAYS` | How long a sign-in lasts, in days | `90` |
| `ADMIN_UIDS` | User ids that get the admin dashboard, comma-separated | *(none)* |
| `FIRST_USER_ADMIN` | `1`: the first profile created on an empty instance becomes its admin | *(off)* |
| `INVITE_ONLY` | Require an invite code to create a profile | *(off)* |
| `ALLOW_GUEST` | Offer "Continue without account"; `0` requires a profile | *(on)* |
| `PASSWORD_LOGIN` | Offer name-and-password sign-in next to passkeys | *(off)* |
| `TRUST_PROXY` | Let the sign-in throttle read the client address from proxy headers | `1` in `docker-compose.yml` |
| `AUDIT_LOG` | Record sign-ins and admin actions; `0` records nothing | *(on)* |
| `AUDIT_MAX` | Events kept in the activity log; `0` for no limit | `5000` |
| `AUDIT_DAYS` | Days kept in the activity log; `0` keeps until `AUDIT_MAX` | `90` |
| `AUDIT_IP` | Record the caller's address: `off`, `net` (network only) or `full` | `off` |
| `ALLOWED_PRIVATE_IPS` | Private addresses push endpoints may resolve to (FakeDNS, split-horizon DNS): comma-separated IPs, `a-b` ranges or CIDR blocks | *(none)* |
| `INTEGRATIONS` | Server integrations to offer, comma-separated: `webhook` ([integrations](docs/INTEGRATIONS.md)) | *(none)* |
| `INTEGRATIONS_ALLOW_LAN` | `1`: webhooks may reach your home network (Home Assistant), http included; never loopback | *(off)* |
| `VAPID_SUBJECT` | Contact URL sent with push notifications | your `ORIGIN` |
| `API_TARGET` | API image to build: `default`, or `coach` with the Claude Agent SDK and Codex CLI | `default` |
| `COACH_DISABLED` | `1` forces the AI coach off instance-wide | *(unset)* |
| `COACH_EFFORT` | Effort level for the Claude (Anthropic) Coach provider: `low`, `medium`, `high`, `xhigh` or `max` | the model's default |

Push-notification keys are generated on first run into `./data/vapid.json`. `DATA_DIR` is pinned to
`/data` inside the container and mapped to `./data` on the host; change the volume, not the
variable. The [self-hosting guide](docs/SELF_HOSTING.md) covers every option in detail.

</details>

## Phone app

The same codebase builds the phone apps with Capacitor. Use them on their own (everything stays on
the phone, no account) or connect them to your server and sync.

| | Get it |
|---|---|
| **iPhone and iPad**, with the **Apple Watch** app | The [App Store](https://apps.apple.com/app/id6822275400), in every App Store country |
| **Android** | The signed APK from the [latest release](https://github.com/DuarteSantos8/openGym/releases/latest) or [opengym.ch](https://opengym.ch), in three sizes: **Standard** (`openGym-X.Y.Z.apk`, animations at 180 px, about 315 MB), **Plus** (`openGym-Plus-X.Y.Z.apk`, 240 px, about 424 MB) and **HD** (`openGym-HD-X.Y.Z.apk`, 360 px, about 760 MB). It updates itself and stays the kind you picked |
| **Google Play** | In closed testing: Google wants 12 testers for 14 days before it lets everyone in. Join the [tester group](https://groups.google.com/g/opengym-testers/about), then [opt in](https://play.google.com/apps/testing/ch.duartesantos.opengym). It installs right over the APK and keeps your data |
| **Wear OS watch** (beta) | Rides along with the Google Play test: once Google's watch review is done, "openGym Beta" shows up in the Play Store on your Galaxy Watch, Pixel Watch and friends. Details: [docs/WEAR_OS.md](docs/WEAR_OS.md) |
>>>>>>> v1.4.6

## Início rápido (desenvolvimento)

```bash
npm ci && (cd api && npm ci --omit=optional) && (cd frontend && npm ci)
cp .env.example .env                      # veja a seção Vercel/CorpoFit AI
(cd api && npm run db:dev)                # PostgreSQL embutido (outro terminal)
cd api && DATABASE_URL=postgresql://corpofitai:corpofitai@localhost:5433/corpofitai npx prisma migrate deploy
# a API exatamente como roda na Vercel, atrás de um servidor local:
cd api && APP_SECRET=$(openssl rand -base64 48) DATABASE_URL=postgresql://corpofitai:corpofitai@localhost:5433/corpofitai   ORIGIN=http://localhost:5173 RP_ID=localhost PORT=3000 npm run dev:serverless
# em outro terminal:
cd frontend && API_ORIGIN=http://localhost:5173 npm run dev      # http://localhost:5173
```

Passo a passo em [INSTALL.md](INSTALL.md); publicação em [DEPLOY.md](DEPLOY.md).

## Documentação

| Arquivo | Conteúdo |
|---|---|
| [INSTALL.md](INSTALL.md) | Instalação, execução local, primeiro administrador, atualização |
| [ENVIRONMENT.md](ENVIRONMENT.md) | Todas as variáveis de ambiente |
| [DATABASE.md](DATABASE.md) | Modelo de dados, migrações, o que fica no PostgreSQL e o que fica em arquivos, backup |
| [AI_SETUP.md](AI_SETUP.md) | A CorpoFit AI (Coach), limites por plano, consumo, segurança das respostas |
| [PAYMENTS_SETUP.md](PAYMENTS_SETUP.md) | Asaas: sandbox, produção, webhooks, testes, homologação |
| [DOCKER.md](DOCKER.md) | Docker (opcional: desenvolvimento local ou hospedagem própria) |
| [DEPLOY.md](DEPLOY.md) | **Implantação somente na Vercel** (passo a passo, plano, limites) |
| [SECURITY.md](SECURITY.md) | Decisões e práticas de segurança |
| [LICENSES_AND_ATTRIBUTIONS.md](LICENSES_AND_ATTRIBUTIONS.md) | AGPL-3.0, mídias, créditos de terceiros |
| [ROADMAP.md](ROADMAP.md) | Próximos passos |
| [docs/](docs/README.md) | A documentação do openGym (arquitetura, API, Coach, integrações…) |
| [docs/upstream/](docs/upstream) | README, ROADMAP e SECURITY originais do openGym |

## Testes

```bash
cd api && npm test                 # openGym + SaaS (testes SaaS precisam de PostgreSQL; sem ele são pulados)
cd frontend && npm test            # vitest (openGym)
cd frontend && node scripts/check-locales.mjs && node scripts/check-source-strings.mjs --strict
```

## Licença

<<<<<<< HEAD
AGPL-3.0-or-later, como o openGym. A página `/#/licenca` do app mostra o link do código-fonte correspondente (`SOURCE_CODE_URL`). As mídias de exercício do openGym **não** são AGPL, **não** são usadas aqui e não vão na imagem; veja [LICENSES_AND_ATTRIBUTIONS.md](LICENSES_AND_ATTRIBUTIONS.md) e [NOTICE.md](NOTICE.md).
=======
| I want to | Read |
|---|---|
| Get a quick answer | [FAQ](docs/FAQ.md) |
| Set up my own instance | [Self-hosting](docs/SELF_HOSTING.md) |
| Use the Android or iPhone app | [Phone app](docs/MOBILE.md) |
| Bring my history from another app | [Importing data](docs/DATA_IMPORTS.md) |
| Turn on the AI coach | [AI coach](docs/AI_COACH.md) |
| Contribute code | [Contributing](CONTRIBUTING.md) |
| Report a security problem | [Security](SECURITY.md) |

## Roadmap

A release roughly every one to two weeks, each one whatever has passed testing by then. The full
plan is in [ROADMAP.md](ROADMAP.md), and the issues sit in the
[GitHub milestones](https://github.com/DuarteSantos8/openGym/milestones).

| Release | When | Theme |
|---|---|---|
| v1.4.0 | released Oct 2026 | A new exercise database with 5,632 exercises, plus two rounds of community work |
| v1.4.1 | released Oct 2026 | Bug fixes for v1.4.0 |
| v1.4.2 | released Oct 2026 | The App Store, the Apple Watch, widgets, three APK sizes |
| v1.4.3 | released Oct 2026 | The Halloween and community release: gym reminder, health data read back, watch upgrades, CSV export |
| v1.4.4 | released Nov 2026 | Programmes, a fresh look, Modules, a tour with tutorials, AirPods heart rate, kg or lb per exercise, the Google Play closed test and a Wear OS beta |
| v1.4.5 | released Nov 2026 | The watch redesign on all three watches with one shared rest timer, Garmin in its store, circuits, a live widget, a Coach that acts, trainers and gyms, OIDC, a community library |
| v1.4.6 | Dec 2026 | Google Play for everyone, F-Droid, Wear OS out of beta, set marks and calories from the watch, routine folders, the fixes waiting in review |
| later | dates are guesses | The rest of the progression engine, accounts, skins, more integrations, database storage |

## Community

- **[Discord](https://discord.gg/e62jY6fwVb)** for release announcements, self-hosting help and
  quick back-and-forth. Usually the fastest way to get an answer.
- **[Discussions](https://github.com/DuarteSantos8/openGym/discussions)** for questions and ideas
  you want the next person to find by searching.
- **[Issues](https://github.com/DuarteSantos8/openGym/issues)** for reproducible bugs and agreed-on
  work. Login trouble is almost always an `RP_ID`/`ORIGIN` mismatch; the
  [self-hosting guide](docs/SELF_HOSTING.md) covers it.
- **[Pull requests](https://github.com/DuarteSantos8/openGym/pulls)** are welcome; start with
  [CONTRIBUTING.md](CONTRIBUTING.md).

<a href="https://github.com/DuarteSantos8/openGym/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=DuarteSantos8/openGym&max=60" alt="Contributors">
</a>

### Where the code lives

GitHub is the home of the project. [gitlab.com/DuarteSantos8/opengym](https://gitlab.com/DuarteSantos8/opengym)
is a mirror, updated by a GitHub Actions workflow on every push to `main` and every release tag. It
exists because its CI builds the multi-arch images and the SBOMs for its registry (the APKs are
built and signed on the release machine and attached to the GitHub release). Nothing is merged there by hand. In the changelog, `!NN` refers to a GitLab merge request
from the weeks in August and September 2026 when the project lived there.

## How openGym is built

People have asked about this, so plainly: **openGym is developed with
[Claude Code](https://claude.com/claude-code)**, Anthropic's coding agent. A large share of the
code, tests and documentation is drafted in Claude Code sessions, and the repository carries a
[`CLAUDE.md`](CLAUDE.md) with the project context those sessions start from.

What that does and doesn't mean:

- **A person decides and ships.** What goes in, what gets reviewed and merged, and every release
  are the maintainer's call. Changes are tested on a staging instance and on real phones before
  they are tagged.
- **Tests hold the logic in place.** The training logic is covered by unit tests, and pull requests
  run the frontend, API and MCP suites in CI. That is the guard against plausible-looking code
  that is wrong, whoever or whatever wrote it.
- **The app itself doesn't need an LLM.** Nothing in a default install calls an AI service. The AI
  coach and the MCP server are opt-in, and the coach only talks to the provider you configure, with
  your own key.

Community pull requests are written by their authors, with whatever tools they like, and reviewed
the same way.

## Sponsors

**[ElfHosted](https://store.elfhosted.com/product/opengym/?utm_source=opengym&utm_medium=github&utm_campaign=opengym-sponsor)** sponsors openGym. If you'd rather not run a server, ElfHosted
runs your own private openGym for you, and your data stays yours. There's no Docker or HTTPS to set up, the AI coach is included with no API key needed, and updates and daily backups are handled for you. Try it with a $1, 7-day trial.

Sponsoring keeps the lights on. It buys no say in what openGym does: nothing is held back for
sponsors, and nothing ever will be.

## Support

openGym is free and stays free: AGPL, no paid tier, nothing held back for sponsors. If it replaced a
paid tracker for you and you'd like to chip in, there's Buy Me a Coffee, Ko-fi and GitHub Sponsors
(the app has the same three under Settings → About & updates, and on the iPhone a shortcut to
leaving an App Store review). A star, a bug report or a pull request helps just as much.

<a href="https://buymeacoffee.com/duartesantos" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="60" width="217">
</a>
<a href="https://ko-fi.com/opengym" target="_blank"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support openGym on Ko-fi" height="60"></a>

[GitHub Sponsors](https://github.com/sponsors/DuarteSantos8)

[![Star History Chart](https://api.star-history.com/svg?repos=duartesantos8/opengym&type=Date)](https://star-history.com/#DuarteSantos8/openGym&Date)

## License

**openGym's own code** is licensed under the [GNU AGPL v3.0](LICENSE). You can self-host, use,
modify and share it; if you run a modified version as a network service, you have to offer that
version's source under the same license.

> [!IMPORTANT]
> **The exercise media is not covered by that license.** The stills and animations are
> © Aliaksandr Makatserchyk, [Gym visual](https://gymvisual.com/), licensed for use in openGym only:
> 180 px in this repository and on self-hosted servers, larger only inside the app packages. A
> non-commercial fork may keep them unmodified with the notice; anything else needs your own licence
> from gymvisual.com. The exercise text in `catalogue/` is openGym's and open to contributions.

**Contributing:** pull requests are signed off once with the [Contributor License Agreement](CLA.md):
you keep the copyright in your work, openGym may use and relicense it (so the app can stay in the
App Store and Google Play long term), and every version released under the AGPL stays AGPL.

Full third-party notices, including the body-diagram geometry, are in [NOTICE.md](NOTICE.md).
>>>>>>> v1.4.6
