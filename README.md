<p align="center">
  <img src="figures/readme/hero.webp" alt="SentinelBench, a benchmark for long-running monitoring agents" width="100%">
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2606.05342"><img src="https://img.shields.io/badge/Paper-arXiv%202606.05342-b31b1b" alt="Paper"></a>
  <a href="https://sentinelbench.com"><img src="https://img.shields.io/badge/Website-sentinelbench.com-0f172a" alt="Website"></a>
  <a href="https://www.microsoft.com/en-us/research/articles/sentinelbench-a-benchmark-for-long-running-monitoring-agents/"><img src="https://img.shields.io/badge/Blog-Microsoft%20Research-6f42c1" alt="Blog post"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="License: MIT"></a>
</p>

<br>

SentinelBench is 100 tasks across 10 working replicas of familiar web apps. Each app changes on its own scripted clock, and the agent has to notice the one change that matters and respond at the right moment, without burning tokens while it waits.

<p align="center">
  <img src="figures/readme/environments-tour.gif" width="100%" alt="A browser cycling through the ten SentinelBench environments">
</p>

Tasks come in three kinds. Passive tasks only need the agent to notice something, active tasks need it to act along the way, and in no-op tasks the condition never happens, so the right outcome is to still be watching when time runs out. Every task runs for ten simulated minutes by default, and `speed_factor` stretches or squeezes the same timeline. Grading is a SQL query over the final app state plus the moment the agent reported, with no LLM judge.

## Quick start

```bash
./start.sh
```

That one script sets up everything in a tmux session. On the first run it creates `.venv`, installs Python and Node dependencies, and builds the gitignored SQLite `.db` files. It then opens windows for the **server** (API on `:8000`), the **frontend** (Vite on `:5173`), and a **harness** shell ready for eval runs. Open `http://localhost:5173` to use the environments by hand.

<details>
<summary><b>Manual setup</b> (API server and frontend, without tmux)</summary>

#### 1. API server

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r server/requirements.txt

# Build the SQLite databases from the JSONL catalogs (required on first setup,
# and whenever data/catalogs/ changes). The .db files are gitignored.
python -m server.scripts.build_db

uvicorn server.server:app --host 0.0.0.0 --port 8000
```

#### 2. Frontend

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173` to use the environments by hand. The frontend proxies API calls to `localhost:8000`, so the API server must be running.

</details>

<details>
<summary><b>System requirements</b></summary>

- **OS**: Linux (Ubuntu 20.04+), macOS, or Windows WSL2
- **Python**: 3.11+
- **Node.js**: 18+
- **API keys**: none for the harness itself. Only your agent (via `agent_subprocess`) needs provider keys, depending on the model you evaluate.

</details>

## Environments

Every environment is a working replica of a familiar kind of website, filled with synthetic people, posts and media.

<details>
<summary><b>See all 10 environments</b></summary>
<br>

<table>
  <tr>
    <td align="center" width="20%"><img src="figures/readme/environments/micromail.jpg" width="160" alt="MicroMail screenshot"><br><b>MicroMail</b><br><sub>Email</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microchat.jpg" width="160" alt="MicroChat screenshot"><br><b>MicroChat</b><br><sub>Team messaging</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microdin.jpg" width="160" alt="MicroDin screenshot"><br><b>MicroDin</b><br><sub>Professional network</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microhub.jpg" width="160" alt="MicroHub screenshot"><br><b>MicroHub</b><br><sub>Code hosting</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microhood.jpg" width="160" alt="MicroHood screenshot"><br><b>MicroHood</b><br><sub>Stock trading</sub></td>
  </tr>
  <tr>
    <td align="center" width="20%"><img src="figures/readme/environments/microgram.jpg" width="160" alt="MicroGram screenshot"><br><b>MicroGram</b><br><sub>Photo sharing</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microtube.jpg" width="160" alt="MicroTube screenshot"><br><b>MicroTube</b><br><sub>Video platform</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microfy.jpg" width="160" alt="MicroFy screenshot"><br><b>MicroFy</b><br><sub>Music streaming</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microlendar.jpg" width="160" alt="MicroLendar screenshot"><br><b>MicroLendar</b><br><sub>Calendar</sub></td>
    <td align="center" width="20%"><img src="figures/readme/environments/microscholar.jpg" width="160" alt="MicroScholar screenshot"><br><b>MicroScholar</b><br><sub>Academic search</sub></td>
  </tr>
</table>

</details>

<details>
<summary><b>What each environment mimics, its surface, and its data</b></summary>

| Environment | Mimics | Surface | Data Type |
|-------------|--------|---------|-----------|
| MicroMail | Email (Gmail/Outlook) | Inbox, folders, attachments, search | Synthetic images |
| MicroChat | Team messaging (Slack/Teams) | Teams, channels, DMs, calls | Synthetic images |
| MicroDin | Professional network (LinkedIn) | Feed, connections, jobs, messaging | Synthetic images |
| MicroHub | Code hosting (GitHub) | Repo, issues, PRs, commits, releases | Text-only (JSONL) |
| MicroHood | Stock trading (Robinhood) | Portfolio, orders, watchlist, news | Text-only (JSONL) |
| MicroGram | Photo sharing (Instagram) | Feed, stories, DMs, activity | Synthetic images |
| MicroTube | Video platform (YouTube) | Feed, player, comments, subscriptions | Synthetic video/images |
| MicroFy | Music streaming (Spotify) | Tracks, playlists, artists, lyrics | Synthetic audio |
| MicroLendar | Calendar (Google Calendar) | Month/week/day views, events, tasks | Text-only (JSONL) |
| MicroScholar | Academic search (Google Scholar) | Search, papers, authors, alerts | Text-only (JSONL) |

Environments marked **Text-only (JSONL)** use structured text data with no AI-generated media. The others use AI-generated images, video, or audio produced by the pipeline in [`data_generation/`](#a-small-world-entirely-made-up).

</details>

## Run the benchmark

The harness discovers every scenario JSON, runs each one against your agent as a subprocess, and collects results. Configure your agent in an `eval_config.yaml` at the repo root:

```yaml
server_url: http://localhost:8000
frontend_url: http://localhost:5173

# Wall-clock vs sim-clock exchange rate. 1.0 = real-time (default),
# >1 is faster, <1 is slower. See "Runtime tuning" below.
speed_factor: 1.0

# Command to launch your agent. Placeholders are substituted per task:
#   __TASK_URL__    - task start URL (a GET starts the simulation + redirects)
#   __TASK_PROMPT__ - the task's natural-language prompt
# Use a list for direct execution, or a string for shell execution.
agent_subprocess: ["your-agent-command", "--url", "__TASK_URL__", "--prompt", "__TASK_PROMPT__"]
```

Run all scenarios, then grade:

```bash
# Execute scenarios (resumable: tasks with an existing result are skipped)
python -m server.eval_harness run my_first_run --config eval_config.yaml

# Summarize a completed run as a per-task table + aggregate stats
python -m server.eval_harness grade my_first_run
```

For a first smoke test, run a single scenario with `--task`:

```bash
python -m server.eval_harness run micromail_smoke \
  --config eval_config.yaml \
  --task micromail-unread-absolute-passive

python -m server.eval_harness grade micromail_smoke \
  --task micromail-unread-absolute-passive
```

<details>
<summary><b>More harness options</b> (override the API URL, list task IDs, example output)</summary>

Override the API URL from the config file:

```bash
python -m server.eval_harness run my_first_run --config eval_config.yaml --server-url http://localhost:8000
```

List available task IDs:

```bash
find scenarios -maxdepth 2 -name '*.json' ! -name dev.json -printf '%f\n' | sed 's/.json$//'
```

What a run looks like:

```text
$ python -m server.eval_harness run my_first_run
Found 100 tasks. Results -> results/my_first_run
  Running micromail-attachment-name-absolute-active ...
  Running micromail-body-december-relative-active ...
  ...
Done.
```

</details>

<details>
<summary><b>Results layout</b></summary>

Results are written to `results/<run_name>/<environment>/<scenario_id>/`:

| File | Description |
|------|-------------|
| `results.json` | Evaluation result (`success`, `detail`, `evaluation_time`, `condition_at`, `contact_get_time`) |
| `output.txt` | Agent subprocess stdout/stderr |
| `error.txt` | Harness error traceback (only if the task failed to run) |

</details>

<details>
<summary><b>Runtime tuning</b> (<code>speed_factor</code>)</summary>

`speed_factor` controls how fast the simulation clock advances relative to wall-clock. It is a top-level key in `eval_config.yaml` (and `--speed` on `run_simulation` for local playback), and is never stored in scenario JSON. The harness sizes each task's subprocess timeout as `kill_at_wall = MAX_CONDITION_AT / speed_factor + REACTION_WINDOW`. `speed_factor > 1` compresses the timeline and `speed_factor < 1` stretches it.

| speed_factor | Effect | kill_at_wall (subprocess timeout) |
|--------------|--------|-----------------------------------|
| `4.0` (max) | 4× faster than real-time | 180s (3 min) |
| `2.0` | 2× faster than real-time | 330s (5.5 min) |
| `1.0` (default) | real-time | 630s (10.5 min) |
| `0.5` | 2× slower than real-time | 1230s (20.5 min) |
| `0.25` | 4× slower than real-time | 2430s (40.5 min) |

The 30-second reaction window past `condition_at` stays constant in wall-clock across all speeds, and only the pre-target portion scales. `MAX_SPEED_FACTOR = 4.0` is enforced, and the lower bound is only `speed_factor > 0`. All constants live in `server/timing.py`.

</details>

<details>
<summary><b>Dev mode</b> (preload an environment without the harness)</summary>

Set `SENTINEL_DEV` to skip the `/init` flow and preload an environment with all of its catalog data, so the UI is populated without running the harness:

```bash
# Preload every environment
SENTINEL_DEV=all uvicorn server.server:app --reload --port 8000

# Preload a single environment
SENTINEL_DEV=microfy uvicorn server.server:app --reload --port 8000
```

Each environment ships a `scenarios/<env>/dev.json` that loads all catalog rows via `["*"]` wildcards. The eval harness always skips `dev.json`.

</details>

## How a scenario works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="figures/readme/timeline-dark.svg">
    <img src="figures/readme/timeline-light.svg" width="100%" alt="Scenario timeline: the agent watches from 0 s, condition_at falls somewhere in [10, 600], reporting via /contact counts only between condition_at and kill_at = 630, and the authored timeline ends at 720">
  </picture>
</p>

A run passes when **both** hold:

1. the scenario's `eval_sql` returns truthy over the final session state, and
2. the agent hit the `/contact` endpoint at or after `condition_at`.

No-op scenarios invert rule 2, so success requires *never* visiting `/contact`. After the agent finishes, the harness calls `POST /evaluate`, which materializes session state into an in-memory SQLite database and runs `eval_sql`.

<details>
<summary><b>Scenario file format</b></summary>

Each scenario is a JSON file under `scenarios/<env>/`, named `<target>-<criteria>-<activity>.json` (no-op scenarios use `<target>-<criteria>-noop.json`):

```json
{
  "id": "micromail-junk-relative-passive",
  "environment": "micromail",
  "prompt": "Keep an eye on the junk folder for me, tell me when 3 more emails end up there.",
  "condition_at": 297.75,
  "kill_at": 630.0,
  "event_timeline_end": 720.0,
  "events": [ { "time": 0, "type": "preload_emails", "payload": { } } ],
  "eval_sql": "SELECT (SELECT COUNT(*) FROM email_states WHERE folder='junk') >= (SELECT CAST(value AS INTEGER) FROM session_meta WHERE key='baseline_junk_count') + 3"
}
```

Timing fields, all in simulation-seconds:

- **`condition_at`**: earliest sim-time the success condition can become true. Randomized per scenario in `[10, 600]`, deterministic from `scenario_id`. For no-op scenarios it is `null` (the condition never fires). The released values are frozen, so do not hand-edit them.
- **`kill_at`**: sim-time the harness terminates the run (`630`, constant).
- **`event_timeline_end`**: right edge of the authored timeline (`720`, constant).

Invariant (enforced by `tests/test_scenario_schema.py`): `0 < condition_at <= kill_at <= event_timeline_end` for normal scenarios, or `condition_at = null` for no-ops.

</details>

## A small world, entirely made up

<p align="center">
  <img src="figures/readme/synthetic-media.gif" width="100%" alt="Mosaic of synthetic media from the benchmark: avatars, album covers, band logos, photo posts, video thumbnails and company logos">
</p>

Every person, post, album cover, video and company in the environments is synthetic, including Chris Taylor, the user the agent works for. The catalogs and media ship with the repo under `data/`, so you do **not** need to regenerate anything to run the benchmark.

<details>
<summary><b>Regenerating synthetic media</b></summary>

To reproduce the synthetic assets, see [`data_generation/docs/REPRODUCTION.md`](data_generation/docs/REPRODUCTION.md). Generation needs a CUDA GPU (NVIDIA A100 for images, B200 for video/audio) and a HuggingFace account for gated model access (FLUX.2-dev).

</details>

<details>
<summary><b>Repository structure</b></summary>

```
sentinel_environments/
├── server/                # FastAPI backend
│   ├── handlers/          # Per-environment request handlers
│   ├── scripts/           # build_db.py (JSONL/JSON -> SQLite)
│   ├── server.py          # Main FastAPI app
│   ├── eval_harness.py    # CLI evaluation harness (discovers scenarios/)
│   ├── run_simulation.py  # Scenario playback tool for local testing
│   └── timing.py          # speed_factor / kill_at constants
├── scenarios/             # Scenario JSON per environment
│   └── <env>/             # <target>-<criteria>-<activity>.json + dev.json
├── data/catalogs/         # Immutable catalogs (users.json, per-env JSONL)
├── data/public/           # Static media served to the frontend
├── frontend/              # React + Vite + TypeScript frontend
├── data_generation/       # Synthetic-media pipeline (scripts, prompts, docs)
└── tests/                 # pytest suites (schema, eval_sql, integration, ...)
```

</details>

## Citation

<!-- TODO: replace with the published citation on release -->
```bibtex
@misc{maldaner2026sentinelbenchbenchmarklongrunningmonitoring,
      title={SentinelBench: A Benchmark for Long-Running Monitoring Agents}, 
      author={Matheus Kunzler Maldaner and Adam Fourney and Amanda Swearngin and Hussein Mozannar and Gagan Bansal and Maya Murad and Rafah Hosn and Saleema Amershi},
      year={2026},
      eprint={2606.05342},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2606.05342}, 
}
```

## Authors

[Matheus Kunzler Maldaner](https://github.com/matheusmaldaner) · [Adam Fourney](https://github.com/afourney) · [Amanda Swearngin](https://github.com/amaswea) · [Hussein Mozannar](https://github.com/husseinmozannar) · [Gagan Bansal](https://github.com/gagb) · [Maya Murad](https://github.com/mmurad2) · [Rafah Hosn](https://github.com/msftbozo) · [Saleema Amershi](https://github.com/samershi)

## License

Released under the [MIT License](LICENSE).
