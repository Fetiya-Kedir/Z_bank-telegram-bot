# ZamZam Bank Telegram Bot

Customers can browse FAQs and find branches in Telegram. The bot runs as **one long-polling Python worker per token**. It reads two local JSON files and needs outbound HTTPS to `api.telegram.org`. There is no HTTP server, inbound port, database or migration step.

> **Before using a real token**, set `LOG_LEVEL=WARNING`. The default `INFO` level can put the bot token in HTTP request logs. Use a separate test bot for development and staging.

[Local setup](#local-setup) · [Configuration](#configuration) · [Run and verify](#run-and-verify) · [Deployment](#deployment) · [Troubleshooting](#troubleshooting) · [Next steps](#next-steps)

## Current features

| Action | What the bot does |
| --- | --- |
| `/start` | Prompts new users to choose English, Amharic or Afaan Oromo. Returning users see the main menu while the worker retains their language. |
| `/language` or **Language** | Opens the language chooser again. |
| **FAQs** | Browse 20 questions in six categories. Choose a category, select a question and use **Back** to return. Answers are available in all three languages. |
| **Find Branch → Search by area/name** | Matches the next text message against branch name, city, region, address and Plus Code. Returns up to five ranked matches with Google Maps links. |
| **Find Branch → Nearest branch** | After the user shares a location, shows up to five branches by straight-line distance in kilometres, with map links. Distances do not represent driving routes. |

The directory contains **103 branch records**. ATM Services is an FAQ category. There is no ATM locator or free-text FAQ search. **Contact Support** and **About** display placeholder messages. Contact Support does not create or forward tickets.

## Local setup

Use Git and Python 3.12 with `venv` and `pip`. The commands below use a virtual environment outside the checkout. The pinned packages are in [requirements.txt](requirements.txt), including `python-telegram-bot==21.6` and `python-dotenv==1.0.1`.

```sh
git clone https://github.com/Fetiya-Kedir/Z_bank-telegram-bot.git
cd Z_bank-telegram-bot
```

Choose one setup block. Keep the repository root as the working directory for all commands. The copy step preserves an existing `.env`.

**Linux or macOS**

```sh
python3.12 -m venv ../.venv-zbank
. ../.venv-zbank/bin/activate
python -m pip install -r requirements.txt
test -f .env || cp .env.example .env
```

**Windows PowerShell**

```powershell
py -3.12 -m venv ..\.venv-zbank
..\.venv-zbank\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

If PowerShell blocks activation, use `..\.venv-zbank\Scripts\python.exe` in place of `python` for installation and subsequent commands.

## Configuration

Create a test bot with `/newbot` in [@BotFather](https://t.me/BotFather). Edit the local `.env` in a text editor, replace `your_token_here` with the issued token and change `LOG_LEVEL` to `WARNING`. Keep credentials out of Git, screenshots and shared logs. For a hosted worker, inject the values through the host's secret and environment settings.

[bot/config.py](bot/config.py) loads `.env` with python-dotenv. Existing process variables take precedence. Restart the worker after changing settings.

| Variable | Default | Runtime use |
| --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` | Required | Missing or blank values stop startup. The sample placeholder is nonempty and will fail authentication. |
| `LOG_LEVEL` | `INFO` | Controls the root logger, including HTTPX. Use `WARNING` to suppress routine request URLs. Unrecognized levels fall back to `INFO`. |
| `APP_ENV` | `development` | Read into settings only. Setting it to `production` does not change logging or enable extra safeguards. |
| `DATABASE_URL` | Unused | Present in [.env.example](.env.example). The worker never reads it. |
| `WEBAPP_URL` | Unused | Present in the example only. No WebApp is launched. |

## Run and verify

**Offline checks.** Run these from the activated environment. They check dependencies, compile the application and exercise both JSON loaders without contacting Telegram or using a token.

```sh
python -m pip check
python -m compileall -q bot services
python -c "from services.faq_service import FaqRepository; c = FaqRepository().list_categories(); print(len(c), 'categories,', sum(len(x.items) for x in c), 'questions')"
python -c "from services.branch_service import BranchRepository, search_branches, nearest_branches; b = BranchRepository().all(); print(len(b), 'branches,', search_branches(b, 'Bole')[0].name, nearest_branches(b, 9.038003, 38.741628, 1)[0][0].name)"
```

Expect `No broken requirements found.`, a successful compile, `6 categories, 20 questions` and `103 branches, BOLE BULBULA ABA-KORAN` with the current data.

**Start the worker** from the repository root with a test token configured.

```sh
python -m bot.main
```

The process stays in the foreground. At `WARNING`, a healthy worker may be silent. To confirm delivery, open a private chat with the test bot and complete these checks.

1. Send `/start`, choose English and open **FAQs → Mobile Banking → What is an MPIN?** Confirm an answer appears and **Back** returns to the questions.
2. Open **Main Menu → Find Branch → Search by area/name** and send `Bole`. Check that **BOLE BULBULA** appears with a map link. Select Search again before a second query.
3. Choose **Find Branch → Nearest branch** and send a test location. Check for five results ordered by distance and the return of the main menu.
4. Send `/language`, switch to Amharic and then Afaan Oromo, and check the menu and an FAQ in each language.

Stop with `Ctrl+C`. Stop the local worker before starting another instance with the same token.

## Deployment

Configure an always-on background worker on the target host. [bot/main.py](bot/main.py) starts Telegram [long polling](https://core.telegram.org/bots/api#getupdates). The library clears any existing webhook on startup, so use a dedicated token.

| Worker setting | Value |
| --- | --- |
| Runtime and working directory | Python 3.12 in the repository root, including `bot/`, `services/` and `data/` |
| Install command | `python -m pip install -r requirements.txt` |
| Start command | `python -m bot.main` |
| Environment | Set `TELEGRAM_BOT_TOKEN` as a secret and `LOG_LEVEL=WARNING`. Optionally set `APP_ENV=production`. |
| Process policy | One replica per token. Restart on failure and stop the old process before its replacement starts. |
| Health checks | Monitor process exits and restart counts. Confirm replies with the private-chat checks above. There is no HTTP health endpoint. |

The [API entry point](api/app.py), [Compose file](docker-compose.yml), database modules, seed scripts and WebApp files are empty scaffolding. There is no API command or Compose stack to start for this revision.

**Data and restarts.** [FAQ content](data/faq.json) and [branch records](data/branches.json) load on first use and stay cached. Validate changes with the offline checks, deploy both files with the code and restart. [User state](bot/state.py) lives in memory. A restart clears language preferences and pending searches.

**Rollback.** Record the last working commit before a release. If verification fails, stop the new worker, redeploy that commit with its matching data and dependencies, and repeat the chat checks. Keep secrets in the host configuration.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Missing token or authentication failure | Check the variable name, remove the sample value and check for an overriding process variable. Never print the token. |
| `No module named bot` or missing JSON files | Run the module from the repository root. Confirm both `data/` files were included in the deployment. |
| Polling conflict or intermittent replies | Check for another local or hosted poller using this token. Keep only one running. |
| SOCKS proxy dependency error | On hosts that require a SOCKS proxy, add `python -m pip install "httpx[socks]==0.28.1"` to the environment after installing requirements. |
| Token appears in logs | Revoke and replace it through BotFather, update the worker secret, restrict access to affected logs and restart with `WARNING`. Review error logs for sensitive data before sharing them. |

## Next steps

1. **Before customer use**, review translated content and branch coordinates with the bank. Confirm whether the following branch pairs should share map pins. Review location handling and add token redaction for errors as well as routine logs.

   - ABDI-NONNO and Akaki-Rahman Branch
   - ANWAR MESJID and UMER-SEMETER
   - Beyetel Al AQSA and LEBU KHERAT

2. Clear pending branch actions when users leave search or change language. Currently, returning to the menu can leave the next text message routed to branch search. Add regression tests for this flow, FAQ navigation and distance ordering.

3. Complete or hide **Contact Support** and **About**. Add FAQ keyword search if customers need it. Decide whether language preferences should survive restarts before adding persistent storage.
