# Wait Without You

[![Wait Without You](guia/assets/banner-en.jpg)](https://inematds.github.io/espera-sem-voce/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

**You want to hand a long job to the AI, go about your life, and get only the notice that it's done.** This free kit explains, with animated diagrams, the three ways INEMA's systems wait between one phase and the next: a **watcher** that checks from time to time and starts a new AI conversation when the work is ready, a **flow with a gate** that stops and waits for your "go ahead", and a **queue that resumes** the work after a crash. It also includes a ready-to-use watcher. To get started, just paste a request into Claude Code or Codex.

## 📖 User guide

Full guide (landing page + animated diagrams): **https://inematds.github.io/espera-sem-voce/guia/en/**

## How to start (without installing anything by hand)

Open Claude Code or Codex in your project folder and paste:

> Read the repository https://github.com/inematds/espera-sem-voce (the README and the vigia folder). Then look at my project and ask me which jobs take a long time (video, render, transcription, external generator) and how I wait for them today. Tell me, in plain language, which of the three ways fits each one (watcher, flow with a gate, or queue that resumes), how much time I would no longer have to keep the conversation open, and what the watcher would need in order to ask "is it ready?". Don't install or change anything before I say yes. Once I say yes: copy the example watcher, run its test, and set up the first handoff note and the first check for one of my jobs.

## The three ways of waiting

| | Watcher | Flow with a gate | Queue that resumes |
|---|---|---|---|
| Who waits | a separate program, no AI | the bot itself, phase by phase | the assistant itself, task by task |
| Good for | a one-off job started in a conversation with the AI | recurring production, with approval along the way | everyday requests that need to survive a restart |
| Checks | every 5 min | every 1 to 5 min (set per phase) | specialists every 15–20 s; heartbeat every 30 s |
| Gives up | 8 h without being ready (adjustable) | at each phase's limit (1 h to 40 h; 10 h in r7ex, 40 h for the promoavatar avatar) | chat/agent request: 1 attempt; if it dies → `failed` + notice, resume with `/job N`. Scheduled task: 2 attempts (retry after 30 s) |
| Approval along the way | no (instructions go in the handoff note) | yes, at the gate | no; resume later with `/job` |
| Source | `continua` watcher (internal, private project) → copy in [`vigia/`](vigia/) | [inemaccbot](https://github.com/inematds/inemaccbot) | [openpcbotv3](https://github.com/inematds/openpcbotv3) |

## How much it costs

The guide and the kit are free, and waiting spends no AI. You need a computer that stays on and a Claude or Codex subscription, because setting up the job and finishing the final part spend your plan's limit. Check the price on the official site.

- **🧠 AI:** Helps set up the note and the check and, when the job is ready, opens a new conversation that finishes the work. Both parts spend your plan's limit.
- **⚙️ Software, no AI:** The watcher checks every 5 minutes, the inspection looks for problems and the test runs in seconds. All on your computer, spending no AI.
- **🔌 External service:** Telegram, optional, for the phone alert. The kit doesn't expect any charge per alert. If your job uses an external generator, it may charge separately.

## What’s in the kit

This kit helps you leave a long job waiting without sitting in front of the screen: the watcher checks, calls a new AI conversation and alerts you to how it ended. Here’s what you get:

**The main pieces**

- **[Watcher](vigia/vigia.py)**: checks whether the job is ready and calls a new AI conversation. It alerts you if the job finished, failed or ran past the time limit.
- **[Note template (in Portuguese)](vigia/CONTINUAR.exemplo.md)**: shows how to write to the new AI what has been done, what's left, your orders and what it must not do.
- **[Watcher inspection](vigia/vistoria.py)**: checks whether the watcher has stopped or a job has gone missing, and puts together a daily report with the attempts.

**What comes with it**

- **[Schedules for Linux](vigia/systemd/)**: come with the times already set: watcher every 5 minutes, inspection every hour and report at 8 a.m. You only need to adjust the path.
- **[Test without AI](vigia/testar.sh)**: simulates fake jobs in a temporary folder and shows whether the waiting, the alerts and the retries work.

---

## Technical setup

### Prerequisites

- Linux or macOS with Python 3.9+ (standard library only). Timer: user systemd on Linux; on macOS, `cron` (`*/5 * * * * python3 …/vigia.py rodada`).
- The machine stays on and does not suspend while waiting (a laptop with the lid closed usually goes to sleep).
- For the default phase 2: `claude` (Claude Code) logged in through your subscription. You can swap it for any command with `VIGIA_FASE2` (e.g. `codex exec`).
- Optional: user systemd for the timer (or cron).

### Test the watcher (a few seconds, no AI)

```bash
git clone https://github.com/inematds/espera-sem-voce && cd espera-sem-voce
bash vigia/testar.sh        # 5 of 5 ok
```

The test covers: (1) not ready → keeps waiting; (2) ready → starts phase 2 → closes as done; (3) exceeded the time limit → stops and notifies; (4) phase 2 ran past 3 h → terminated and notified.

### Use it with a job of your own

```bash
# 1. in the job folder, the phase 2 handoff note (what's left, instructions, guardrails)
mkdir -p ~/trabalhos/video-x && cp vigia/CONTINUAR.exemplo.md ~/trabalhos/video-x/CONTINUAR.md

# 2. register: --confere is any command whose LAST line is "pronto" once the work is ready
python3 vigia/vigia.py add ~/trabalhos/video-x \
  --confere '[ -f saida/final.mp4 ] && echo pronto || echo aguardando' --teto-h 8

# 3. the timer triggers a check round every 5 min
mkdir -p ~/.config/systemd/user && cp vigia/systemd/vigia.service vigia/systemd/vigia.timer ~/.config/systemd/user/
# vigia.service assumes the kit is in ~/espera-sem-voce: adjust the path to vigia.py if you cloned it elsewhere
systemctl --user daemon-reload && systemctl --user enable --now vigia.timer

# 4. who watches the watcher: hourly inspection (only warns if there is a problem) + report at 08:00
cp vigia/systemd/vistoria-*.service vigia/systemd/vistoria-*.timer ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now vistoria-hora.timer vistoria-dia.timer

python3 vigia/vigia.py status      # last run + each job's chain of attempts
python3 vigia/vistoria.py ver      # the report, without sending alerts
```

**New attempt = same chain.** Registering the same `--nome` again after it fails, stops or finishes opens the next attempt in the same chain: the chain ID stays, the attempt gets a number (`video-x#t2` in every notice and in the log), the previous one goes to the history with its result, and the old `CONTINUAR.resultado` becomes `CONTINUAR.resultado.t1` (the new attempt never inherits the other one's result). What changed is noted automatically from the hash of `CONTINUAR.md`: same = "mesma entrada, nova chance" (same input, new chance); different = the text from `--mudou "<what>"`. `status` shows the whole chain, one line per attempt. Within phase 2, each redone step becomes a `REFEITO: <step> — <what changed>` line in the result. The health checks follow along too: the hourly one cites the attempt (`nome#tN`) in each problem, and the daily report counts every attempt that finished in the last 24 h and lists the chains with a new attempt, with what changed in each one, warning when the same input failed again.

Variables: `VIGIA_ESTADO` (state file), `VIGIA_FASE2` (phase 2 command, receives `$PASTA`), `VIGIA_AVISO` (command that sends the notice, receives `$MSG`). Without `VIGIA_AVISO` the notice only goes to the log; to get it on your phone, connect your Telegram bot:

```bash
export VIGIA_AVISO='curl -s "https://api.telegram.org/bot$TG_TOKEN/sendMessage" --data-urlencode chat_id=$TG_CHAT --data-urlencode text="$MSG" > /dev/null'
```

The systemd timer does not see a terminal `export`: put the same line in `vigia.service` (and in both `vistoria-*.service`) as `Environment=VIGIA_AVISO=...` (with `TG_TOKEN` and `TG_CHAT`), or in an `EnvironmentFile=`, then run `systemctl --user daemon-reload`.

**Phase 2 permissions:** the default is `claude -p --permission-mode bypassPermissions`, because with nobody in front of the screen it can't stop to ask for permission. The handoff note is the authorization: run it in a folder dedicated to that job and write the guardrails in `CONTINUAR.md`. Want another engine? `VIGIA_FASE2='codex exec --full-auto "Leia $PASTA/CONTINUAR.md …"'`.

### Files

| File | What it is |
|---|---|
| `vigia/vigia.py` | the watcher (add, rodada, status) |
| `vigia/vistoria.py` | who watches the watcher (hora, dia, ver) |
| `vigia/testar.sh` | test without AI, 5 cases |
| `vigia/CONTINUAR.exemplo.md` | template for the phase 2 handoff note |
| `vigia/systemd/` | timer every 5 min + inspection every hour and at 08:00 |
| `guia/` | the page with the animated diagrams (PT, `en/`, `es/`) |

### Watcher time limits

| What | Limit | If exceeded |
|---|---|---|
| Check | every 5 min (timer) | — |
| A single check | up to 25 min | counts as "not yet" |
| Waiting | 8 h (`--teto-h`) | 🟥 "waited N h" notice |
| Dead job (`--log` stalled and no process from the folder) | 20 min | 🟥 notice before the time limit |
| Phase 2 | up to 3 h (checked during the round) | 🟥 if it runs past 3 h or ends without `CONTINUAR.resultado` |
| Watcher stopped (`ultima-rodada` not changing) | 15 min, checked every hour by `vistoria.py` | 🟥 inspection alert (repeats at most every 6 h) and ✅ when it is back |
| Forgotten job / missing phase 2 | cap + 30 min / process dead for 15 min | 🟥 inspection alert |
| Daily report | 08:00 | if it does not arrive, the machine is down |

### Where each piece lives in the source projects

- **Flow with a gate (inemaccbot):** waiting phase = `espera: {intervalo, timeout}` in `src/dominio/flow.ts`; gate = `pausa_apos`; the phase that downloads the HeyGen video, finding it by title (which makes it possible to resume after a crash), in `src/fila/tarefas/heygen.ts`. How to plug in: `docs/plugar-fluxo.md`.
- **Queue that resumes (openpcbotv3):** states `queued | running | done | failed | canceled` in `src/fila/types.ts`; 120 s lease renewed every 30 s in `src/index.ts`; an expired lease goes back to `queued` if there are attempts left, otherwise `failed` with a notice (`recuperarLeasesVencidos` in `src/fila/store.ts`). Chat and agent requests are queued with `max_tentativas: 1` (`src/orquestrador/orquestrador.ts`); scheduled tasks with 2, and the retry waits 30 s × 2ⁿ⁻¹. The lead waits for the specialists using `aindaNao` every 15–20 s (`src/orquestrador/tarefas-fila.ts`); `/status` and `/job N continue de onde parou` in `src/orquestrador/comandos.ts`.
- **Watcher (continua):** private INEMA repository; the design is reproduced here in `vigia/vigia.py`, without the machine-specific parts (bot notices, serial queue, configurable AI engine). The inspection over there (`continua/vistoria.py`, since November 25, 2026) reads the systemd journal instead of the `ultima-rodada` file; the one here uses the file so it also runs with cron on macOS.

## The process, start to finish

🧠 = session with you · ⚙️ = script/timer · 🤖 = `claude -p` (subscription)

| # | Step | Command / what happens | Who |
|---|---|---|---|
| 1 | Phase 1 | the AI does the thinking part (script, approval) and launches the long-running job | 🧠 |
| 2 | Handoff note | writes `<pasta>/CONTINUAR.md`: what's left, your instructions as quoted, the guardrails | 🧠 |
| 3 | Register | `vigia.py add <pasta> --confere "<cmd>" [--teto-h 8] [--mudou "…"]` → notice "Phase 1 complete, you can close it" | 🧠 |
| 4 | Wait | the timer runs `vigia.py rodada` every 5 min; no AI running | ⚙️ |
| 5 | Ready | last line of `--confere` = `pronto` → starts phase 2 (up to 3 h) | ⚙️ |
| 6 | Phase 2 | the new AI reads only `CONTINUAR.md`, finishes the job and writes `CONTINUAR.resultado` | 🤖 |
| 7 | Close | the watcher reads the result and notifies you: ✅ done or 🟥 failed (also on time limit and dead job) | ⚙️ |
| 8 | Inspection | `vistoria.py hora` every hour: watcher stopped, forgotten job, missing phase 2 → 🟥; `vistoria.py dia` at 08:00 sends the report | ⚙️ |

## License

MIT. Made by [INEMA.CLUB](https://inema.club): open and free content.
