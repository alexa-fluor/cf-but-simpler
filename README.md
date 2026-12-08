# Logic Judge

Practice competitive programming by explaining your approach in plain English. You pick a Codeforces problem, describe how you'd solve it, and an LLM judges whether your reasoning is correct by checking it against a rubric and then translating it into code and running it against test cases. No coding required on your part.

## How the judging works

Your submission goes through up to three stages:

1. **Rubric check.** The LLM compares your description against a rubric (auto-generated from the editorial on first use, then cached). If your answer clearly misses the key idea, you get immediate feedback without burning compute on compilation. If you think the rubric was too strict, there's a "Run anyway" button that skips this step.

2. **Translate and execute.** The LLM converts your plain-English description into a C++ program, following your logic as literally as possible (it's told not to fix your mistakes). The program is compiled and run against the problem's test cases using the real time and memory limits, smallest test first.

3. **Second opinion.** If the first translation fails, a fresh, independent translation (optionally by a different model) runs before you're told you're wrong. Only when both translations fail does the judge report a wrong answer, along with the smallest failing input.

Identical resubmissions are cached so they don't cost additional API calls.

## Getting the problem set

The app ships with three hand-written starter problems. For the full Codeforces problem set, the data pipeline runs on GitHub Actions (not on your machine) because the source dataset (`open-r1/codeforces` on Hugging Face) has around 110 GB of generated tests. The pipeline processes one contest at a time, keeps a capped subset of tests per problem, and publishes compact `.sqlite` files as GitHub Release assets.

**Steps:**

1. Push the repo to GitHub. The CI workflow runs automatically on the first push, including a smoke test that imports a small slice of the real dataset.
2. Optionally, add a free Hugging Face read token as a repo secret called `HF_TOKEN` (under Settings > Secrets and variables > Actions) to avoid download rate limits.
3. Go to the Actions tab, select **Build Codeforces dataset shards**, and click **Run workflow**. You can configure:
   - `subset`: `verifiable` (recommended, problems with trustworthy tests) or `default` (every problem, including ones the dataset authors couldn't verify).
   - `rated_only`: whether to skip unrated problems.
   - `min_rating` / `max_rating` and `max_tests`.
4. Check the run summary. Each job reports how many problems were loaded and why any were excluded.
5. Download the `.sqlite` files from the repo's Releases page (tag `data-v1`) into the `data/` folder. Each file covers a range of contest IDs. Download as many or as few as your disk allows.

**What gets loaded:** everything that can be judged, including unrated problems, file-I/O problems, and problems with very few tests. The only exclusions are interactive problems (they need a grader the dataset doesn't provide), duplicate Div.1/Div.2 copies, problems with zero usable tests, and anything outside your chosen filters. Each exclusion is counted in the run summary.

Tests come from the dataset (official tests where available, plus generated tests verified against multiple human solutions). They're solid but not identical to Codeforces's hidden tests. Very large tests (over 3 MB) are dropped to save space, and affected problems are flagged.

## Running in GitHub Codespaces (nothing to install locally)

The repo includes a `.devcontainer/` configuration, so you can run the whole thing in a Codespace. Free GitHub accounts get 120 core-hours and 15 GB of storage per month, which is roughly 60 hours on a 2-core machine.

1. Build the dataset first (see above) so the release has shards to download.
2. Add your API key as a Codespaces secret **before creating the Codespace**: go to GitHub > Settings > Codespaces > New secret. Name it `GEMINI_API_KEY` (free, see below) or `ANTHROPIC_API_KEY`, and give it access to this repo. Optionally add `APP_PASSWORD` if you want the app to require a password.
3. On the repo page, click **Code > Codespaces > Create codespace on main**.
4. The first start installs dependencies and downloads up to 8 GB of shards (newest contests first), then starts the app. Open the **Ports** tab and click the globe icon next to port 5000. The port is private, so only you (logged in to GitHub) can access it.
5. Next time, reopen the same Codespace from github.com/codespaces. Your data and cached rubrics persist.

Useful terminal commands inside the Codespace:

```
python scripts/fetch_data.py --list              # see available shards
python scripts/fetch_data.py --max-gb 3          # download up to 3 GB
python scripts/fetch_data.py --only 'c19*'       # download specific contest ranges
pkill -f app.py; python app.py                   # restart the app
```

Keep total shard size well under 15 GB since stopped Codespaces still count against your storage quota. Don't make port 5000 public unless you've set `APP_PASSWORD`, because anyone who reaches it can spend your API quota and run generated code on the machine.

## Supported LLM providers

The judge works with several providers. The first one with a key set is used automatically (checked in this order: Anthropic, Gemini, Groq, OpenRouter, generic OpenAI-compatible).

| Provider | Environment variable | Default model |
|---|---|---|
| Google Gemini (free tier) | `GEMINI_API_KEY` (from aistudio.google.com) | `gemini-flash-latest` |
| Groq (free tier) | `GROQ_API_KEY` | set `JUDGE_MODEL` |
| OpenRouter (has free models) | `OPENROUTER_API_KEY` | set `JUDGE_MODEL` (use a model ending in `:free`) |
| Any OpenAI-compatible endpoint | `LLM_BASE_URL` + `LLM_API_KEY` | set `JUDGE_MODEL` |
| Claude Code CLI (your own subscription) | `LLM_PROVIDER=claude-cli` | `haiku` |
| Anthropic (paid) | `ANTHROPIC_API_KEY` | `claude-haiku-5-5` |

You can force a specific provider with `LLM_PROVIDER=gemini|groq|openrouter|openai|anthropic`. Run `python scripts/check_llm.py` to verify your setup, and `python scripts/check_llm.py --models` to list available models for your key.

**Using your Claude subscription:** the Codespace installs Claude Code automatically. Run `claude` once in the terminal to log in, then restart the app. The Codespace defaults to `LLM_PROVIDER=claude-cli`. Calls count against your plan's usage limits. I haven't been able to confirm that Anthropic's terms allow scripted use of a subscription login, so check their current terms yourself.

**Caveats about free tiers:**
- Free tier availability changes often. Run the check script to confirm things work.
- Free models are weaker than paid ones. The two-translation safeguard helps, but expect occasional wrong verdicts. Use "Run anyway" or resubmit if something feels off.
- Free tiers have per-minute and per-day rate limits. The app retries briefly, then tells you the quota is exhausted.
- On free tiers, the provider may use your prompts to train its models. Problem statements are public, but keep that in mind for your own text.

## Running locally

```
pip install -r requirements.txt
export GEMINI_API_KEY=...                # or ANTHROPIC_API_KEY, etc.
python app.py                            # open http://127.0.0.1:5000
```

You need `g++` installed (usually already there on Linux/macOS; on Windows, use MSYS2/MinGW or WSL). Without it, the app falls back to Python, which is significantly slower than what the Codeforces time limits assume (limits get multiplied by 4x as compensation).

**Configuration (environment variables):**

- `JUDGE_MODEL`: the model used for rubric generation, the rubric check, and the first translation. Required for Groq/OpenRouter/generic providers.
- `RETRY_MODEL`: the model for the second translation. Defaults to `JUDGE_MODEL`. Setting a different one gives a more independent second opinion.
- `JUDGE_LANG`: `cpp` or `python`. Forces the translation language.

## Tests

```
python tests/run_checks.py
```

This builds a fake dataset with the real schema and tests the importer, the store, the C++ judge, checkers, file I/O, and the HTTP API. Model calls are mocked; compilation and execution are real. `python tests/test_providers.py` tests the LLM provider layer against a fake server. CI runs both on every push.

## Starter problems

Three hand-written problems are included under `problems/`. To add more, edit `make_problems.py` and run `python make_problems.py`.

## Safety

Generated code runs in a subprocess with time and memory limits, but this is not a hardened sandbox. That's fine for local personal use, but don't expose the server to the public internet. API keys are kept in environment variables and `.env` files are gitignored.
