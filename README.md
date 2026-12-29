# job-ai-assist

[Русская версия](README.ru.md)

**job-ai-assist** — my personal job-search agent, running every day. Each morning it reads the new
postings on [Profesia.sk](https://www.profesia.sk), drops the obvious mismatches, scores the rest
against my resumes with Gemini and writes a short report in English and Russian. The report arrives
in Telegram; the scored vacancies go to my other project,
[job-apply-tracker](https://github.com/OleksiiShcherbynin/job-apply-tracker), where I act on them.

It is built to fit the Gemini free tier, where the best of its three models allows 20 calls a day.
So every step that costs something comes after a cheaper step that can rule the vacancy out first.

From 11 September to 29 December 2026 it ran on 109 days and went through 2,281 vacancies. 28% of
them were settled without a single model call, and 165 reached the final judge.

## How a run works

```mermaid
flowchart TD
    A[Search listing on Profesia.sk] --> B{Seen before?}
    B -- yes --> X[Skip]
    B -- no --> C{Title and pay pass the filter?}
    C -- no --> R[Listed as filtered out]
    C -- yes --> D{Repost of a scored job?}
    D -- yes --> V[Keeps the earlier verdict]
    D -- no --> E[Load the posting, extract its data<br/>gemini-3.1-flash-lite]
    E --> F[Rough score against a profile summary<br/>gemini-3.5-flash-lite]
    F --> G{Score 40+ and in the top 12?}
    G -- yes --> H[Final judgement against a full resume<br/>gemini-3.5-flash]
    G -- no --> O[Daily report, EN and RU]
    H --> O
    V --> O
    R --> O
    O --> T[Telegram]
    O --> J[job-apply-tracker]
```

A report entry looks like this (the vacancy is invented):

```markdown
# Vacancies — 2026-12-01

Seen 41 · scored 17 · above 40: 3 · filtered out 5

## 82 · Junior Python Developer

Example Labs s.r.o. · home office · 1 500 - 1 900 EUR/mesiac

- Python, SQL and Docker from the posting are all backed by projects in the resume.
- The role is open to students and offers mentoring.
- Asks for basic Kubernetes, which the resume does not mention.
- _Judged against: resume.pdf_

[Open the posting](https://www.profesia.sk/)
```

Vacancies below the threshold and those the filter dropped stay in the report, folded, each with its
reason, so a rule that cuts too much is easy to notice.

## What the code shows

- **Ports and adapters** — models and rules live in `core/`; Profesia, Gemini, Telegram and the
  tracker are adapters around it. Tests replace them with fakes.
- **Three models, three daily quotas** — extraction, rough scoring and the final judgement each spend
  their own limit. A pacer keeps to the per-minute and per-day limits instead of waiting for a 429,
  and tells a busy minute from a spent day from a billing problem.
- **Structured LLM output** — Pydantic schemas through `instructor`; both report languages come from
  one call.
- **A filter checked against real choices** — 20 postings I picked by hand are a test fixture, and the
  filter must reject none of them. That is why "senior" is looked for in the title only: junior ads
  often say "you will work with a senior colleague".
- **Nothing is paid for twice** — SQLite remembers every offer, and a job reposted under a new id is
  recognised by company and title.
- **One failure stays one failure** — a dead page or a spent quota removes one vacancy and is named in
  the report. Telegram and tracker deliveries wait in a queue until they succeed.
- **Untrusted input** — posting and resume text is fenced off from the instructions in every prompt,
  and only Profesia links are accepted. The threat model is in [SECURITY.md](SECURITY.md).
- **Container** — non-root, all capabilities dropped, the resume mounted read-only, no secrets in the
  image.

## Run it yourself

You need Docker, a [Gemini API key](https://aistudio.google.com/apikey) and your resume as a PDF with
selectable text. The resume text is sent to the Gemini API.

1. Clone the repository and create the settings file:

   ```bash
   git clone https://github.com/OleksiiShcherbynin/job-ai-assist.git
   cd job-ai-assist
   cp .env.example .env
   ```

2. Put your key into `.env` as `GOOGLE_API_KEY`.
3. Create a `data/` folder and put your resume there as `data/resume.pdf`.
4. In `config.toml`, list your file: `resume_paths = ["data/resume.pdf"]`. For your own search, set
   the filters on Profesia.sk and paste the address of the results page into `list_url`.
5. Start it:

   ```bash
   docker compose up -d --build
   docker compose logs -f
   ```

The container checks every 15 minutes whether today's run has happened, so on a laptop the report
appears soon after you open the lid. Reports are saved to `reports/YYYY-MM-DD.en.md` and `.ru.md`.

On Linux, create the output folders first, so that the container's user can write to them:
`mkdir -p state reports && sudo chown 10001 state reports`.

For a single run without Docker (Python 3.12):

```bash
pip install -r requirements.txt
python -m app.main --once
```

### Settings

Everything about the search is in [config.toml](config.toml), with the reason next to each value. The
ones worth changing first:

| Key | Now | Meaning |
|---|---|---|
| `list_url` | Bratislava, junior and student IT | The Profesia search to read |
| `deal_breakers` | senior, medior, architect, lektor, ucitel | Words that reject a vacancy by its title |
| `resume_paths` | two files | One resume per direction; each finalist is judged against the closest one |
| `min_score` | 40 | Below this a vacancy is folded away and never reaches the final judge |
| `final_judge_limit` | 12 | How many vacancies a day the final judge reads |
| `[quota."…"]` | free-tier limits | Yours are at [aistudio.google.com/rate-limit](https://aistudio.google.com/rate-limit) |

After editing `config.toml`, run `docker compose restart`; after editing `.env`, run
`docker compose up -d`.

### Telegram (optional)

Create a bot with [@BotFather](https://t.me/BotFather), put its token into `.env` as
`TELEGRAM_BOT_TOKEN` and run `docker compose up -d`. Send the bot `/start`: it replies with your chat
id. Add that as `TELEGRAM_CHAT_ID`, run the command again, send `/start` once more and pick a language.
The bot answers only that chat.

| Command | What it does |
|---|---|
| `/today` | Today's report |
| `/report 14.09` | The report for a date |
| `/start` | Change the language |

### job-apply-tracker (optional)

With `TRACKER_API_URL` and `TRACKER_API_TOKEN` set, every scored vacancy is pushed to the tracker.
Once a day the agent also checks which of the tracker's postings Profesia has closed and reports them
back.

## Tests

```bash
pip install -r requirements-dev.txt
python -m pytest tests/ -q
```

333 tests, with no network and no live model. They run locally; GitHub Actions run the security checks:
bandit, pip-audit and gitleaks over the full history.

## Limits

- It reads Profesia.sk only, and a change in the site's HTML can break the scraper.
- A score is a model's opinion. It decides what I read first, not where I apply.
- The search covers today and yesterday. Some postings enter the listing later with an old date and
  are missed: 30 of 600 over a month, measured in October 2026.

## Stack

Python 3.12 · Gemini API · instructor · Pydantic · httpx · Beautiful Soup · pypdf · SQLite ·
Telegram Bot API · pytest · Docker Compose · GitHub Actions

## License

[Apache 2.0](LICENSE)
