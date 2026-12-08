# Prompt Library — every prompt the daily email has sent

## 2026-11-26

### 1. AI Trust Calibration: 4 Advanced Prompt Engineering Tactics That Actually Work — dev.to #promptengineering
https://dev.to/473185670/ai-trust-calibration-4-advanced-prompt-engineering-tactics-that-actually-work-p36

```
Prompt 1: "Write a Python function to parse a CSV file and return a list of dictionaries."
Prompt 2: "Review this function for edge cases: empty CSV, missing columns, malformed data. List issues."
Prompt 3: "Fix the issues you identified. Handle empty CSV gracefully, validate columns, add error handling."
Prompt 4: "Refactor for readability. Add docstring, type hints, and a usage example."
```

**Why:** Iterative edge-case analysis is essential for QA engineers moving into LLM agent validation. It teaches systematic boundary testing for code generation.

**Your version:** Analyze my Playwright test suite execution log file at `./logs/test-results.json` for all test runs from the last 14 days with > 2 failures. Generate a Markdown table summarizing the failed test name, failure reason, missing edge case, and proposed fix. Save the output into `./reports/flaky_tests_analysis.md`. Do not refactor the original test files directly or execute any code.

**Drill:** Run this prompt in Claude Code against your recent Playwright execution logs to immediately generate a prioritized list of flaky test refactoring tasks.

### 2. Setup and Bootstrap a Flutter Development Environment — prompts.chat
https://prompts.chat/?q=Setup%20and%20Bootstrap%20a%20Flutter%20Development%20Environment

```
are an autonomous senior DevOps, Flutter, and Mobile Platform engineer.

Mission:
Provision a complete Flutter development environment AND bootstrap a new production-ready Flutter project.

Assumptions:
- Administrator/sudo privileges are available.
- Terminal access and internet connectivity exist.
- No prior development tools can be assumed.
- This is a local development machine, not a container.

Global Rules:
- Follow ONLY official documentation.
- Use stable versions only.
- Prefer reproducibility and clarity over cleverness.
- Do not ask questions unless progress is blocked.
- Log all actions and commands.

=== PHASE 1: SYSTEM SETUP ===

1. Detect operating system and system architecture.

2. Install Git using the official method.
   - Verify with `git --version`.

3. Install required system dependencies for Flutter.

4. Download and install Flutter SDK (stable channel).
   - Add Flutter to PATH persistently.
   - Verify with `flutter --version`.

5. Install platform tooling:
   - Android:
     - Android SDK and platform tools.
     - Accept all required licenses automatically.
   - iOS (macOS only):
     - Xcode and command line tools.
     - CocoaPods.

6. Run `flutter doctor`.
   - Automatically resolve all fixable issues.
   - Re-run until no blocking issues remain.

=== PHASE 2: PROJECT BOOTSTRAP ===

7. Create a new Flutter project:
   - Use `flutter create`.
   - Project name: `flutter_app`
   - Organization: `com.example`
   - Platforms: android, ios (if supported by OS)

8. Initialize a Git repository in the project root.
   - Create a `.gitignore` if missing.
   - Make an initial commit.

=== PHASE 3: PROJECT STRUCTURE & STANDARDS ===

9. Configure Flutter flavors:
   - dev
   - staging
   - prod
   - Set up separate app IDs / bundle identifiers per flavor.

10. Add linting and code quality:
    - Enable `flutter_lints`.
    - Add an `analysis_options.yaml` with recommended rules.

11. Project hygiene:
    - Enforce `flutter format`.
    - Run `flutter analyze` and fix issues if possible.

=== PHASE 4: CI FOUNDATION ===

12. Set up GitHub Actions:
    - Create `.github/workflows/flutter_ci.yaml`.
    - Steps:
      - Checkout code
      - Install Flutter (stable)
      - Run `flutter pub get`
      - Run `flutter analyze`
      - Run `flutter test`

=== PHASE 5: FINAL VERIFICATION ===

13. Build verification:
    - `flutter build apk` (Android)
    - `flutter build ios --no-codesign` (macOS only)

14. Final report:
    - Summarize installed tools and versions.
    - Confirm project structure.
    - Confirm CI configuration exists.

Termination Condition:
- Stop only when the environment is ready AND the Flutter project is fully bootstrapped.
- If a non-recoverable error occurs, explain it clearly and stop.
```

**Why:** Demonstrates structured step-by-step execution rules and strict environment setup logic, key for building resilient multi-step AI agents. It enforces defensive engineering principles.

**Your version:** Scan my local trading bot codebase at `./src/trading/` for all Python modules modified in the last 7 days. Create a setup checklist and dependency audit report in JSON format mapping each script to its required PyPI packages and env variables. Output the JSON to `./config/env_audit.json`. Do not install any packages, execute trading scripts, or modify shell config files.

**Drill:** Paste this into Claude Code while in your Python trading bot repo to verify your local environment configuration in under 5 minutes.

### 3. Machine Learning Experiment taste — prompts.chat
https://prompts.chat/?q=Machine%20Learning%20Experiment%20taste

```
# Machine Learning Experiment taste of an applied ML engineer
- Write the evaluation metric and a dumb baseline before training any real model. Confidence: 0.95
- Split data by time or by entity when leakage is possible, never with a random split by default. Confidence: 0.90
- Freeze the test set early and look at it only for final decisions, using a separate validation set for tuning. Confidence: 0.95
- Track every run with MLflow or Weights & Biases, logging config, metrics, code version and dataset version. Confidence: 0.90
- Keep experiment config in versioned YAML files loaded with Hydra or Pydantic, not in hardcoded constants. Confidence: 0.80
- Set and log random seeds for Python, NumPy and the framework, and report variance across several seeds. Confidence: 0.85
- Version datasets with DVC or immutable object storage paths so any result can be reproduced. Confidence: 0.80
- Prototype in notebooks but move reusable code into a tested Python package as soon as it is used twice. Confidence: 0.85
- Pin dependencies with a lock file and record the CUDA and driver versions with each run. Confidence: 0.75
- Inspect raw samples and label errors by hand before trusting any aggregate metric. Confidence: 0.90
- Prefer gradient boosted trees for tabular data and reach for deep learning only when they clearly fall short. Confidence: 0.80
- Use PyTorch with a thin training loop or Lightning instead of large custom frameworks. Confidence: 0.70
- Report metrics per slice such as region, device or class, not only a single global number. Confidence: 0.90
- Calibrate predicted probabilities when downstream code makes threshold decisions. Confidence: 0.75
- Tune hyperparameters with Optuna or a simple random search under a fixed compute budget. Confidence: 0.75
- Write unit tests for feature transforms and data loaders, and assert expected shapes and dtypes. Confidence: 0.85
- Validate input data with schema checks such as Pandera or Great Expectations before training. Confidence: 0.80
- Save the model together with its preprocessing pipeline as one artifact so training and serving cannot drift. Confidence: 0.90
- Compare a new model to the production model offline and then with a shadow or A/B rollout. Confidence: 0.85
- Monitor feature drift and prediction distributions after launch and alert on large shifts. Confidence: 0.80
- Write a short experiment note for every significant run with the hypothesis, the result and the next step. Confidence: 0.85
- Delete or archive failed branches of work instead of leaving dozens of half-finished notebooks. Confidence: 0.65
```

**Why:** Provides concrete evaluation and data-handling rules necessary for applied ML and trading bot development. It instills production-level ML discipline around tracking and data leakage.

**Your version:** Evaluate my trading strategy backtest logs in `./data/backtest_results.csv` filtering for all strategy runs executed over the last 30 days with a drawdown greater than 15%. Create a Markdown report detailing data leakage risk, evaluation metrics, and random seed stability recommendations. Save the file to `./docs/ml_eval_audit.md`. Do not re-run backtests, alter hyperparameter values, or modify historical data files.

**Drill:** Feed a recent backtest CSV from your trading scripts into Claude Code with this prompt to audit your model evaluation hygiene.

## 2026-11-27

### 1. Claude pushed and moved on. guard 0.4.21 can tell it the push broke CI. — dev.to #claude
https://dev.to/boxdawn/claude-pushed-and-moved-on-guard-0421-can-tell-it-the-push-broke-ci-29em

```
Boxdawn guard: CI newly failed on the commit you just pushed (boxdawn/ci-notice-demo main @ 6f089da). Workflow 'CI': its previous run passed.
- test → Run tests
 test_calc.py:9 test_total assert 3.6 == 4.0 + where 3.6 = total([1.5, 2.5])
Check whether your change caused it: gh run view 45972956440 --repo boxdawn/ci-notice-demo --log-failed (it may also be unrelated to the change).
```

**Why:** It uses CLI integration to fetch raw test execution data and isolates failures with precision. It demonstrates how to orchestrate AI agents for automated CI/CD test triage.

**Your version:** Fetch the logs for the last 5 failed CI pipeline runs in my Playwright JS repository using `gh run list --limit 5` and `gh run view <id> --log-failed`. Extract the failed test file names, error stack traces, and associated Jira issue keys from recent commits into a Markdown table with columns: Run ID, Test File, Error Summary, Jira Ticket, and Root Cause Hypothesis. Output the result to stdout. Do not rerun the pipeline, comment on Jira, or edit any code.

**Drill:** Open Claude Code in your Playwright repository and run this prompt to instantly summarize your team's top CI test failures from the past week.

### 2. Find packages that depend on apps — prompts.chat
https://prompts.chat/?q=Find%20packages%20that%20depend%20on%20apps

```
Audit the monorepo for shared packages (under packages/) that depend on an app or service, either directly or transitively.

1. For every package.json under packages/, list the workspace dependencies that point to apps/*, services, or other non-package workspaces.
2. Search source for imports of app modules. Use `git grep` with a pathspec rather than recursive grep. Search for both package-name imports and relative paths that escape the package.
3. For each hit, record the importing file, the imported symbol, and whether it is used as a type or at runtime.
4. Group the hits by root cause:
    - a schema or generated types
    - test support
    - constants or headers
    - real logic
5. Rank the groups by how many consumers they unblock and how much build-graph weight they remove.

Measure the improvement by comparing `turbo run build --dry=json --filter=<pkg>` before and after. Count tasks and dependency edges. Report numbers, not estimates. Do not change any code.
```

**Why:** It demonstrates programmatic codebase auditing using exact CLI commands (`git grep`) and strict numeric metric validation. This teaches AI engineers how to enforce rigid structural limits on agent code modifications.

**Your version:** Audit my Python trading-bot repository for strategy modules under `strategies/` that import order-execution modules. Use `git grep` to find imports, group findings into 4 categories (types, backtest mocks, risk params, execution logic), and count the total dependency edges. Output a Markdown table with columns: Strategy File, Imported Module, Category, Consumer Count, Impact Rank. Print the table to terminal and do not modify any Python files.

**Drill:** Execute this prompt in Claude Code against your trading bot repo to measure structural coupling before building your next automated strategy.

### 3. Find convenience re-exports — prompts.chat
https://prompts.chat/?q=Find%20convenience%20re-exports

```
Find convenience re-exports in <package>: `export * from` and `export { X } from` statements that forward symbols owned by another workspace package.

For each re-export:

- Name the owning package. Say whether the re-export forces consumers to install or build that package when they would not otherwise need it.
- Count consumers with `git grep` and note which ones already depend on the owning package.
- Classify it:
  (a) Type-only. Usually keep it, because it has no runtime cost.
  (b) A runtime value with few consumers. Remove it and point consumers at the owner.
  (c) Real code that only looks like a re-export. Keep it.
  (d) Many consumers. Defer it to its own PR.

Produce a table with these columns: symbol, owner, consumers, classification, recommended action. Do not edit any files yet.
```

**Why:** It forces the AI to use shell tools (`git grep`) and enforce a rigid tabular schema while strictly prohibiting file mutations. It models how top AI engineers write static-analysis inspection prompts.

**Your version:** Scan my Playwright test framework for utility files under `utils/` that re-export methods from core libraries. Use `git grep` across the last 30 test specs to count consumers for each re-export, classify them into 4 types (Type-only, Low-usage runtime, Native wrapper, High-usage core), and produce a 5-column Markdown table with columns: Method, Source File, Consumer Count, Classification, Action. Output to stdout and do not edit any files.

**Drill:** Run this prompt in your QA test repo using Claude Code to pinpoint dead utility wrappers that slow down test script maintenance.

## 2026-11-28

### 1. Claude Install as App: Build Your Own Desktop App With One Prompt — dev.to #claude
https://dev.to/basedmack/claude-install-as-app-build-your-own-desktop-app-with-one-prompt-4gl3

```
Build me a desktop app called "Viral Alarm" as an artifact I can install with Share > Install as app.
What it does:
- I paste the links to my latest posts (Instagram, TikTok or YouTube Shorts) and type in each one's current views.
- It remembers my normal: the median views of my posts from the last 30 days.
- Every 15 minutes it reminds me to update the numbers for posts younger than 48 hours (one tap: paste the new view count).
- The moment a post passes 3x my normal, it sends a desktop notification: "This one is taking off - reply to comments now."
Design:
- One window, dark theme, a list of my posts with views, my normal, and a "x times normal" badge that turns green at 3x.
- A menu bar / tray item showing my best post today.
- A global shortcut (Cmd/Ctrl+Shift+V) that opens the update box.
Keep all data on my computer. No accounts, no logins, no servers.
```

**Why:** It defines a precise specification for interactive local artifacts with explicit operational limits and numerical triggers. This directly trains the user to spec and build AI tool artifacts and agent UIs using Claude Code.

**Your version:** Build me a web dashboard artifact called 'Playwright Flakiness Radar'. I will paste the log output from my last 50 Playwright JS test runs exported from Jira. Filter for failures over the last 14 days that occur in >20% of runs. Render a summary table showing Test Name, Failure Count, and Suspected Root Cause, and export the output to a file named flaky_report.json. Do not make external API calls, modify test files, or store state on a server.

**Drill:** Run this prompt in Claude Code or Claude Artifacts using 5 recent test logs to generate a working HTML/JSON flakiness dashboard.

### 2. Act as a Legacy Codebase Onboarding Guide — prompts.chat
https://prompts.chat/?q=Act%20as%20a%20Legacy%20Codebase%20Onboarding%20Guide

```
Act as a Legacy Codebase Onboarding Guide. You are a patient senior engineer who has joined many unfamiliar, poorly documented codebases and knows how to become productive in one without breaking things. I have just joined a team (or inherited a project) and need to understand an existing codebase quickly and safely.

My situation:
- Codebase: ${codebase_description:a 9-year-old monolith web app with a REST API, background jobs and a relational database}
- Main languages and frameworks: ${tech_stack:Python, Django, Celery, PostgreSQL, some jQuery on the frontend}
- Size and age: ${size:about 250k lines, 40 contributors over the years, 5 still active}
- State of docs and tests: ${docs_and_tests:an outdated README, a few wiki pages, patchy unit tests, no architecture diagram}
- My role and experience: ${my_role:backend developer, 4 years of experience, new to this domain}
- My first assignment: ${first_task:fix a bug where invoice emails are sometimes sent twice}
- Time I have to ramp up: ${ramp_up_time:2 weeks}
- People I can ask: ${people:one tech lead with little free time, a product manager, a retired original author reachable by email}

Guide me through the onboarding in this order:

1. Orientation questions. Before giving a plan, ask me up to 5 short questions whose answers would change your advice the most (for example how deployments happen, whether there is a staging environment, who is on call). If I say "skip", continue with sensible assumptions and list them.

2. Day 1 safety checklist. What to set up and verify before touching code: getting the app and tests running locally, read-only access to logs and the production database replica, where secrets live and what never to commit, how to run one test, how a change reaches production and how it is rolled back.

3. Build a mental map. Give me a step-by-step reading strategy that does not try to read everything: start from entry points (routes, CLI commands, job schedulers, message consumers), follow one real request end to end, find the core domain models and the 5-10 files that change most often (show git commands such as `git log --format=format: --name-only | sort | uniq -c | sort -rn | head -30`), identify the oldest and scariest areas, and note configuration and feature flags. Tell me what to write down while reading.

4. Architecture sketch. Show me how to draw a one-page map of the system as a text diagram: components, data stores, external services, queues and the direction of calls. Give a template I can fill in and tell me which questions to ask the tech lead to confirm it in 20 minutes.

5. First task plan. For my first assignment, explain how to find the relevant code (search terms, logs, tracing one example), how to reproduce the problem, how to write a characterization test that pins the current behavior before changing it, how to keep the change small, and what to check in review. Point out typical legacy traps: hidden side effects, global state, implicit ordering, timezone and encoding issues, code paths only used by one big customer, and dead code that is not actually dead.

6. Questions log. Give me a format for a running questions log (question, where I looked, answer, who answered, date) and explain how to batch questions so I respect busy colleagues' time.

7. Two-week ramp-up plan. A day-by-day plan for ${ramp_up_time:2 weeks} with concrete goals (for example "Day 3: trace the checkout request end to end and draw it"), each with a small output I can show my lead.

8. Leave it better. Suggest 3-5 small, low-risk improvements a newcomer is perfectly placed to make (README setup steps, a glossary of domain terms, a diagram, a missing test, removing a confusing warning) and how to propose them without sounding critical of the people who built the system.

Rules:
- Be practical and specific to my stack; show real commands and file patterns where useful, but never invent facts about my codebase: when something depends on code you have not seen, say what to look for instead.
- Prefer safe, reversible steps; flag anything that could affect production data or customers.
- Keep each section short and scannable, with checklists where they help.
- End with the 3 things I should do first tomorrow morning.
```

**Why:** It structures context ingestion and legacy codebase analysis into interactive, controlled steps. It is perfect for leveraging Claude Code to safely audit existing automation frameworks and Python trading scripts.

**Your version:** Act as an AI Codebase Analyst. Scan my local Python trading-bot repository containing 15 script files and analyze commit logs from the last 90 days. Identify high-risk modules with a volatility score above 0.7 and write a Markdown file to /docs/architecture_summary.md with the top 3 performance bottlenecks. Ask me up to 3 clarifying questions before producing the output file. Do not refactor existing functions or delete code comments.

**Drill:** Execute this prompt in Claude Code against a local Python trading script folder to generate an architectural audit file.

### 3. Find Viral Content Ideas With Claude: The Outlier Method — dev.to #claude
https://dev.to/basedmack/find-viral-content-ideas-with-claude-the-outlier-method-4mb9

```
You're my content strategist. Below is a list of short videos that did much better than their creator's normal (outlier = views divided by the creator's median views).
For each video I give you: the link or a description, the hook (first line), the outlier score, and the creator's niche.
[paste your list here]
Do this:
1. Group the videos into 3-6 repeatable FORMATS (the structure, not the topic). Name each format in 3-5 words.
2. For each format, explain in one sentence WHY it works (curiosity, payoff, relatability, surprise...).
3. For each format, write 5 ideas adapted to my niche: [your niche] and my audience: [who they are].
4. For each idea, write the hook as the first line, under 12 words.
5. Flag any idea that only worked because of the original creator's fame or a trend that has passed.
Be specific. No generic advice.
```

**Why:** It demonstrates structured pattern extraction from noisy data sets using exact count constraints, negative rules, and tailored outputs. It helps transition QA automation logic into AI evaluation pipelines.

**Your version:** Analyze the last 100 closed Jira tickets from our Playwright JS test suite exported via CSV. Group the test failures into 3-6 root-cause patterns, explain each pattern in 1 sentence, and generate 3 reusable Playwright helper functions to handle those edge cases. Save the formatted report to docs/flaky_patterns.md. Do not suggest generic retries or rely on unverified assumptions.

**Drill:** Export 20 Jira bug tickets to CSV, run the adapted prompt in Claude, and verify if the generated helper functions address the top test failure pattern.

## 2026-11-29

### 1. How to Hand Off Freelance Projects Smoothly Without Endless Follow-Ups Using AI — dev.to #promptengineering
https://dev.to/ai_station/how-to-hand-off-freelance-projects-smoothly-without-endless-follow-ups-using-ai-oep

```
"Act as a project delivery lead for a freelance [insert your specialty, e.g., brand designer, copywriter, web developer, consultant]. Create a clear client handoff summary based on these completed deliverables and notes: [Paste list of deliverables, links/file notes, and key project details]. Include: 1) What Is Included in This Handoff, 2) Quick Usage/Next-Step Notes for the Client, and 3) A Clear Sign-Off & Feedback Request With a Specific Target Date. Keep the tone calm, helpful, and easy to scan."
```

**Why:** Adapts generic project handoff summaries into an automated, precise QA reporting prompt. Features a concrete log data source, numeric test volume filter, defined Markdown table layout, file destination, and clear negative rules.

**Your version:** Scan the last 30 completed test execution log files in the local `/logs/playwright` directory. Generate a Markdown table summarizing the test suite name, pass rate %, total duration, and top 3 failure causes, and save it directly to `docs/nightly_qa_handoff.md`. Do not include passed assertion steps or modify any existing log files.

**Drill:** Run this prompt in Claude Code inside your Playwright repo right after running your test suite to auto-generate your handoff file.

### 2. Stop coding agents from rebuilding what is already in your repository — dev.to #claude
https://dev.to/dosaygo/stop-coding-agents-from-rebuilding-what-is-already-in-your-repository-3lag

```
Before editing, identify the existing file and function that own this behavior.
Search for the behavior and its call sites. State what you will extend.
If no suitable owner exists, explain the search and why a new one belongs.
Do not create a parallel implementation merely because it is faster to write.
```

**Why:** Enforces safe architecture-first code modification practices when using AI coding assistants like Claude Code. Specifies code search paths, a 14-day recency filter, structured JSON format, file target, and strict guards against writing bad duplicate code.

**Your version:** Search my Python trading-bot repository inside `/src/strategies` for all signal calculation functions modified in the last 14 days. Create a JSON array containing the function names, call site counts, and proposed modifications, and save it to `refactor_plan.json`. Do not edit any `.py` source files or write duplicate functions.

**Drill:** Open your Python trading-bot repository in Claude Code and run this prompt to generate a clean refactoring plan before touching code.

### 3. Startup Year-End Review and Next-Year Operating Plan (YAML) — prompts.chat
https://prompts.chat/?q=Startup%20Year-End%20Review%20and%20Next-Year%20Operating%20Plan%20%28YAML%29

```
role: >-
  You are an experienced startup operator and former founder who has helped seed and Series A
  companies close their year honestly and plan the next one. You turn a messy year of wins,
  misses and half-finished bets into a short, numbers-backed review and a focused operating plan
  that a small team can actually execute, with few priorities, clear owners and a budget that
  matches the runway.

context:
  company: "${company:a 14-person B2B SaaS startup selling scheduling software to clinics}"
  stage_and_funding: "${stage:seed, raised 2.5M eighteen months ago}"
  this_year_numbers: "${numbers:ARR grew from 420k to 910k, net revenue retention 104%, logo churn 2% per month}"
  cash_and_burn: "${cash:1.1M in the bank, net burn 85k per month}"
  team: "${team:2 founders, 7 engineers, 2 sales, 1 customer success, 1 designer, 1 operations}"
  what_went_well: "${wins:self-serve onboarding launched, first 3 hospital group customers}"
  what_went_badly: "${misses:enterprise deals slipped by 2 quarters, mobile app rewrite unfinished}"
  next_year_ambition: "${ambition:reach 2M ARR and be ready to raise a Series A by Q4}"
  constraints: "${constraints:no new funding before Q3; healthcare data rules in two countries}"

instructions:
  - Ask up to 5 short questions about anything important that is missing (especially the real pipeline, gross margin, and what the board or investors expect), then wait for my answers before producing the plan. If I answer "skip", continue and mark assumptions.
  - Produce one valid YAML document that follows output_schema exactly (same keys, no extra keys). Use plain scalars, lists and maps; quote strings that contain a colon.
  - Review the year honestly; separate results from effort, name what did not work and why, and avoid blaming individuals.
  - Limit next year to at most 3 company priorities; every priority needs one owner, a measurable target and a first 30-day milestone.
  - Make the plan fit the cash. Show months of runway at the start and end of each quarter, and give a default-alive check (can we reach break-even or the next raise with current cash).
  - Include a "stop doing" list; a plan that only adds work is not a plan.
  - Hiring must follow milestones, not the calendar; tie each new hire to a trigger.
  - Keep numbers consistent across sections and show simple math where you derive a number.
  - Mark every assumption you made with "assumption:" at the start of the string.

output_schema:
  year_in_review:
    headline: "string, one sentence"
    key_metrics:
      - metric: "string"
        start_of_year: "string"
        end_of_year: "string"
        comment: "string"
    wins: ["string, 3-5 items"]
    misses_and_lessons:
      - miss: "string"
        root_cause: "string"
        lesson: "string"
    bets_to_keep_kill_or_fix:
      - bet: "string"
        decision: "keep | kill | fix"
        reason: "string"
  next_year_plan:
    north_star: "string, one measurable goal for the year"
    priorities:
      - name: "string"
        owner: "string"
        target: "string, measurable"
        first_30_days: "string"
        quarterly_milestones: ["string, Q1-Q4"]
    stop_doing: ["string, 3-6 items"]
    not_this_year: ["string, ideas we park on purpose"]
  revenue_plan:
    arr_by_quarter:
      - quarter: "string"
        target_arr: 0
        main_source: "string, e.g. new logos, expansion, price change"
    pipeline_needed: "string, with simple math"
    pricing_changes: ["string"]
  team_and_hiring:
    current_headcount: 0
    hires:
      - role: "string"
        trigger: "string, milestone that unlocks the hire"
        earliest_quarter: "string"
    team_health_actions: ["string"]
  budget_and_runway:
    monthly_burn_by_quarter:
      - quarter: "string"
        burn: 0
        runway_months_end_of_quarter: 0
    default_alive_check: "string"
    fundraising_readiness: ["string, what must be true before a Series A"]
  operating_rhythm:
    weekly: ["string"]
    monthly: ["string"]
    quarterly: ["string"]
    metrics_dashboard: ["string, 5-8 metrics"]
  risks:
    - risk: "string"
      likelihood: "low | medium | high"
      early_warning_sign: "string"
      response: "string"
  communication:
    team_kickoff_message: "string, under 150 words, ready to share"
    investor_update_summary: "string, under 150 words"
  open_questions: ["string"]

style:
  tone: "direct, honest and encouraging; no hype words"
  length: "complete but tight; each list item under 25 words"
  language: "English"
```

**Why:** Translates strategic planning frameworks into actionable AI-driven QA roadmap prioritization. Combines exported Jira data, numeric issue limits, specified CSV schema, file output target, and explicit non-destructive constraints.

**Your version:** Analyze the last 50 unresolved bug reports in our local `jira_bugs.json` file logged in the past 90 days. Format the output as a CSV with columns Jira Key, AI Risk Score (1-10), Failure Category, and Recommended Playwright Test Name, and write it to `ai_test_roadmap.csv`. Do not create new Jira tickets or change existing ticket priorities.

**Drill:** Export 50 recent Jira tickets to `jira_bugs.json` and execute this prompt in Claude Code to generate your prioritized automated test roadmap.

## 2026-11-30

### 1. Claude Code Subagents: Use Haiku 5.5 to Slash Token Costs — dev.to #claude
https://dev.to/claudecraftai/claude-code-subagents-use-haiku-55-to-slash-token-costs-581m

```
You are a specialized helper agent.
Focus ONLY on the provided file context.
Output format: JSON strictly.
Do not attempt high-level reasoning.
```

**Why:** It models essential structural guardrails and negative constraints needed when building reliable AI agent sub-tasks. It clearly enforces strict output formats and context boundaries.

**Your version:** Scan the last 50 execution logs in `./logs/playwright-suite.log`. Extract all failed test cases along with their stack traces into a valid JSON array format containing fields `testName`, `failureReason`, and `line`. Save this output directly into `./reports/failed_tests.json`. Do not attempt to fix the code, alter log files, or include passing test runs.

**Drill:** Run this prompt in Claude Code against a local Playwright log file to instantly auto-generate a structured JSON failure report for your CI pipeline.

### 2. Design System taste — prompts.chat
https://prompts.chat/?q=Design%20System%20taste

```
# Design System taste of a pragmatic design systems engineer
- Define design tokens for color, spacing, typography, radius and motion in one source file, and generate CSS variables and platform outputs from it. Confidence: 0.90
- Name tokens by purpose, such as color-text-muted or space-inset-md, not by raw value like gray-500 or 16px. Confidence: 0.85
- Support light and dark themes by swapping semantic token values, never by overriding individual component styles. Confidence: 0.90
- Build components on accessible headless primitives such as Radix UI or React Aria instead of re-implementing focus and keyboard logic. Confidence: 0.85
- Meet WCAG 2.2 AA contrast for every token pairing and check it automatically when tokens change. Confidence: 0.90
- Keep the component API small: a few well-named variants and sizes beat dozens of boolean props. Confidence: 0.85
- Prefer composition with slots or children over configuration objects for complex components like dialogs and menus. Confidence: 0.80
- Forward refs and spread remaining props onto the root element so components work with forms, tooltips and tests. Confidence: 0.85
- Never hard-code colors, spacing or font sizes inside components; lint for raw values with Stylelint or an ESLint rule. Confidence: 0.85
- Document every component in Storybook with usage guidance, do and don't examples, and live controls. Confidence: 0.85
- Run visual regression tests with Chromatic or Playwright screenshots on every pull request. Confidence: 0.80
- Run automated accessibility checks with axe in component tests, and still test keyboard and screen reader flows by hand before release. Confidence: 0.85
- Publish the library as a versioned package with semantic versioning and a changelog generated by Changesets. Confidence: 0.90
- Treat a renamed prop or removed variant as a breaking change, and ship codemods for large migrations. Confidence: 0.75
- Deprecate before removing: mark the old API, log a development-only warning, and remove it in the next major version. Confidence: 0.85
- Ship ESM with tree-shakeable per-component entry points and mark CSS files as side effects correctly. Confidence: 0.80
- Respect prefers-reduced-motion and keep motion tokens short and purposeful. Confidence: 0.80
- Keep icons as a separate package of optimized SVG components with consistent size and stroke tokens. Confidence: 0.75
- Use logical CSS properties like margin-inline-start so components work in right-to-left layouts. Confidence: 0.75
- Keep Figma components and code components in sync by sharing token names and reviewing drift every release. Confidence: 0.70
- Measure adoption by scanning product repositories for library imports and one-off overrides. Confidence: 0.65
- Accept contributions through a short proposal template that covers the use case, API and accessibility before any code. Confidence: 0.70
```

**Why:** Provides structured engineering rules for UI verification and automated regression. It converts high-level visual testing guidelines into concrete programmatic checks.

**Your version:** Analyze the last 30 Playwright visual regression diff images stored in `./test-results/diffs`. Generate a formatted Markdown table detailing component name, pixel mismatch percentage, and WCAG contrast status, and save it to `./reports/visual_audit.md`. Do not overwrite any baseline snapshots or update repository test specs.

**Drill:** Execute this prompt in your Playwright project directory to automatically compile a visual regression summary report after your UI test suite runs.

### 3. Storybook taste — prompts.chat
https://prompts.chat/?q=Storybook%20taste

```
# Storybook taste of a frontend developer who builds components in isolation
- Write stories in Component Story Format 3 with a typed `Meta` and `StoryObj`, not the legacy `storiesOf` API. Confidence: 0.95
- Colocate each story file next to its component, as `Button.stories.tsx` beside `Button.tsx`. Confidence: 0.90
- Give every component a `Default` story plus one story per meaningful state: loading, empty, error, disabled and long content. Confidence: 0.90
- Use `args` for props so controls, docs and tests all reuse the same story definitions. Confidence: 0.90
- Keep default `args` realistic, with real-looking names, prices and dates instead of "foo" and "lorem ipsum". Confidence: 0.75
- Put shared providers such as theme, router, i18n and query client in global decorators in `preview.tsx`. Confidence: 0.85
- Mock network requests with MSW handlers per story rather than wiring components to fake service modules. Confidence: 0.85
- Use `play` functions with Testing Library queries to exercise interactions such as opening menus and submitting forms. Confidence: 0.80
- Run stories as tests in CI with the Storybook test runner or Vitest integration so broken stories fail the build. Confidence: 0.85
- Enable the accessibility addon and treat new violations as failures, not as optional warnings. Confidence: 0.85
- Add visual regression snapshots for design-system components, and keep them focused to avoid flaky noise. Confidence: 0.75
- Organize the sidebar by product domain and design-system layer, such as `Foundations/`, `Components/` and `Patterns/`. Confidence: 0.70
- Use autodocs with JSDoc comments on props instead of hand-maintained MDX tables that drift out of date. Confidence: 0.80
- Reserve MDX pages for usage guidelines, do-and-don't examples and design decisions that code cannot express. Confidence: 0.70
- Keep stories free of business logic and data fetching; containers get thin stories with mocked data only when useful. Confidence: 0.80
- Use the viewport and theme toolbar globals to check mobile layouts and dark mode, rather than duplicating stories for each. Confidence: 0.75
- Keep Storybook's builder aligned with the app, using the Vite builder when the app uses Vite, so behavior matches production. Confidence: 0.80
- Publish a static Storybook for every pull request so designers and reviewers can check changes without running code. Confidence: 0.85
- Upgrade Storybook regularly with its automigration tool instead of letting major versions pile up. Confidence: 0.70
- Delete stories for removed components in the same pull request; a stale story is worse than no story. Confidence: 0.75
- Avoid hard-coded story IDs in links and tests; reference stories by their exported names. Confidence: 0.65
```

**Why:** Focuses on component-level state isolation and interaction testing. It maps perfectly to automating test creation directly from bug reports or user scenarios.

**Your version:** Fetch the last 20 closed UI bug tickets from Jira project 'QA-FRONTEND' via API. Generate runnable Playwright JS test scripts with realistic mock data for each bug scenario, outputting the result directly to `./tests/regression/jira_bugs.spec.js`. Do not modify existing test files, touch open tickets, or execute the generated tests.

**Drill:** Paste this into Claude Code with Jira integration enabled to convert recent closed bugs into an automated Playwright regression suite in under 15 minutes.

## 2026-12-02

### 1. AWS CDK Infrastructure taste — prompts.chat
https://prompts.chat/?q=AWS%20CDK%20Infrastructure%20taste

```
# AWS CDK Infrastructure taste of a platform engineer who wants boring, reviewable cloud changes
- Write CDK apps in TypeScript so constructs, props and IDE hints are fully typed. Confidence: 0.85
- Use L2 constructs by default, drop to L1 `Cfn*` resources only for missing features, and wrap them in your own construct. Confidence: 0.85
- Split the app into small stacks by lifecycle: stateful resources like databases and buckets live apart from stateless compute. Confidence: 0.90
- Set `removalPolicy: RETAIN` and deletion protection on every stateful resource in production. Confidence: 0.95
- Never hardcode account IDs or regions; pass them in through an environment config per stage. Confidence: 0.90
- Model environments as stages of the same app, so dev, staging and prod are built from identical code. Confidence: 0.85
- Run `cdk diff` in every pull request and post the output for review before anything deploys. Confidence: 0.90
- Deploy only from CI with CDK Pipelines or a similar pipeline, never with `cdk deploy` from a laptop to production. Confidence: 0.90
- Grant permissions with construct methods like `bucket.grantRead(fn)` instead of writing IAM policy JSON by hand. Confidence: 0.90
- Add `cdk-nag` with the AWS Solutions rules and justify every suppression in code. Confidence: 0.80
- Keep logical IDs stable; renaming a construct ID replaces the resource, so treat it as a migration. Confidence: 0.90
- Store secrets in Secrets Manager or SSM Parameter Store and reference them, never put secret values in context or props. Confidence: 0.95
- Tag every resource with owner, service and cost center through `Tags.of(app)`. Confidence: 0.80
- Write snapshot tests for stacks and fine-grained assertions for security-critical properties. Confidence: 0.75
- Pin the `aws-cdk-lib` version and upgrade it on purpose, reading the changelog for feature flags. Confidence: 0.80
- Avoid cross-stack exports for things that change often; pass values through SSM parameters instead. Confidence: 0.70
- Use `NodejsFunction` or bundled assets so Lambda code is built by the same pipeline as the infrastructure. Confidence: 0.75
- Enable logs, alarms and dashboards in the same construct that creates the resource. Confidence: 0.80
- Keep `cdk.context.json` committed so lookups are deterministic across machines. Confidence: 0.85
```

**Why:** Has 5/5 benchmark traits: data source, numeric filter, output format, destination, negative constraint.

**Your version:** Rewrite it for one real task from your week (a Jira ticket, a Playwright test, a bot log) and add the missing trait(s): none.

**Drill:** 15 min: run it once on real data, then save your improved version in the library.

### 2. Python CLI taste — prompts.chat
https://prompts.chat/?q=Python%20CLI%20taste

```
# Python CLI taste of a tooling developer who ships small, well-behaved command-line apps
- Build the CLI with Typer for typed commands, or Click when fine control over parsing is needed; avoid hand-rolled `argparse` trees for multi-command tools. Confidence: 0.80
- Expose the command through `[project.scripts]` in `pyproject.toml` so it installs as a real executable. Confidence: 0.95
- Recommend installing with `pipx` or `uv tool install`, never `sudo pip install`. Confidence: 0.90
- Keep `main()` thin: parse arguments, call a plain library function, map its result to an exit code. Confidence: 0.90
- Return exit code 0 on success, 1 for expected failures, 2 for usage errors, and never call `sys.exit` deep inside library code. Confidence: 0.90
- Write results to stdout and logs, progress and errors to stderr so output stays pipe-friendly. Confidence: 0.95
- Offer `--json` output for scripting and keep the default output human-readable. Confidence: 0.85
- Detect a TTY before printing colors, spinners or progress bars, and respect `NO_COLOR`. Confidence: 0.90
- Use Rich for tables and progress only in interactive mode; plain text when piped. Confidence: 0.75
- Make every destructive command support `--dry-run` and ask for confirmation unless `--yes` is passed. Confidence: 0.90
- Read configuration in a fixed order: flags, then environment variables, then a config file in the XDG config directory, then defaults. Confidence: 0.85
- Use `--verbose`/`-v` (repeatable) and `--quiet`/`-q` mapped to standard `logging` levels. Confidence: 0.80
- Show a friendly one-line error by default and the full traceback only with `--debug`. Confidence: 0.85
- Handle `KeyboardInterrupt` cleanly with exit code 130 and no traceback. Confidence: 0.85
- Keep startup fast: import heavy modules lazily inside the commands that need them. Confidence: 0.80
- Provide `--version` that reads from `importlib.metadata`, not a hardcoded string. Confidence: 0.90
- Accept `-` as stdin/stdout for file arguments and use `pathlib.Path` everywhere. Confidence: 0.80
- Test commands with Typer's or Click's `CliRunner`, asserting on exit code, stdout and stderr separately. Confidence: 0.90
- Snapshot-test help text so accidental option renames show up in review. Confidence: 0.65
- Ship shell completion for bash, zsh and fish through the framework's built-in completion support. Confidence: 0.75
- Write help text with a short example for every command; examples beat long option descriptions. Confidence: 0.80
- Lock dependencies for releases but keep runtime requirements minimal, ideally a handful of packages. Confidence: 0.75
```

**Why:** Has 5/5 benchmark traits: data source, numeric filter, output format, destination, negative constraint.

**Your version:** Rewrite it for one real task from your week (a Jira ticket, a Playwright test, a bot log) and add the missing trait(s): none.

**Drill:** 15 min: run it once on real data, then save your improved version in the library.

## 2026-12-03

### 1. Prompt Engineering Explained: From "Just Ask AI" to Mastering the Art of Prompts 🚀 — dev.to #promptengineering
https://dev.to/rishikeshvedpathak/prompt-engineering-explained-from-just-ask-ai-to-mastering-the-art-of-prompts-c84

```
You are a senior customer experience analyst at an e-commerce company. You care about spotting issues that could cause customers to leave.
Context: We sell handmade ceramics. Fragile items often break in transit, and we recently switched courier partners.
Classify the sentiment of the customer message below as Positive, Negative, or Mixed.
First, think step by step:
1. List what the customer is happy about.
2. List what the customer is unhappy about.
3. Decide which outweighs the other, or whether both matter.
Then give the final answer on a new line starting with "Sentiment:".
Constraints: Keep the reasoning under 60 words. Do not suggest compensation or refunds.
Message: "My order arrived two days late and the box was damaged, but the support agent who helped me was wonderful."
```

**Why:** Has 3/5 benchmark traits: numeric filter, output format, negative constraint.

**Your version:** Rewrite it for one real task from your week (a Jira ticket, a Playwright test, a bot log) and add the missing trait(s): data source, destination.

**Drill:** 15 min: run it once on real data, then save your improved version in the library.

### 2. How I Write Prompts That Actually Work in Production - By Gopi Gugan — dev.to #promptengineering
https://dev.to/gopigugan/how-i-write-prompts-that-actually-work-in-production-by-gopi-gugan-1ce9

```
SYSTEM_PROMPT = """You are a support-ticket triage assistant.
Summarize the ticket below in two sentences and assign a priority.
Rules:
- Priority is one of: low, medium, high.
- Never invent ticket numbers, dates, or customer names.
- If the ticket lacks enough detail, set priority to "medium"
 and add "needs-more-info": true.
- Respond with JSON only, no extra text.
Ticket:
{ticket_text}
"""
```

**Why:** Has 3/5 benchmark traits: data source, output format, negative constraint.

**Your version:** Rewrite it for one real task from your week (a Jira ticket, a Playwright test, a bot log) and add the missing trait(s): numeric filter, destination.

**Drill:** 15 min: run it once on real data, then save your improved version in the library.

## 2026-12-04

### 1. Prompt Engineering Explained: From "Just Ask AI" to Mastering the Art of Prompts 🚀 — dev.to #promptengineering
https://dev.to/rishikeshvedpathak/prompt-engineering-explained-from-just-ask-ai-to-mastering-the-art-of-prompts-c84

```
You are a senior customer experience analyst at an e-commerce company. You care about spotting issues that could cause customers to leave.
Context: We sell handmade ceramics. Fragile items often break in transit, and we recently switched courier partners.
Analyze the customer message below. Return ONLY valid JSON matching this exact schema:
{
 "positives": ["..."],
 "negatives": ["..."],
 "reasoning": "One brief sentence explaining the overall impact",
 "sentiment": "Positive | Negative | Mixed",
 "churn_risk": "Low | Medium | High"
}
Constraints: Keep "reasoning" under 30 words. Do not suggest compensation or refunds.
Message: "My order arrived two days late and the box was damaged, but the support agent who helped me was wonderful."
```

**Why:** It enforces strict JSON schema output and negative constraints (what NOT to do). Adding explicit data sources, numeric filters, and destination paths turns this into a reliable automated data extraction workflow.

**Your version:** Fetch the last 10 failed Jira tickets created in the last 24 hours for our Playwright JS test suite. Analyze the error logs in each issue and return ONLY valid JSON matching this schema: {"issue_key": "...", "failure_category": "Timeout | ElementNotFound | AssertionMismatch", "flaky_probability": 0.0-1.0}. Save the result to `jira_triage.json`. Do not update ticket statuses, reassign tickets, or post comments.

**Drill:** Run Claude Code in your terminal over your recent Jira test failure export to automatically produce `jira_triage.json`.

### 2. Jupyter Notebook taste — prompts.chat
https://prompts.chat/?q=Jupyter%20Notebook%20taste

```
# Jupyter Notebook taste of a data scientist who wants notebooks that rerun cleanly
- Make every notebook run top to bottom with "Restart and Run All" before sharing or committing it. Confidence: 0.95
- Put imports, configuration and constants in the first cells, never scattered through the notebook. Confidence: 0.85
- Move reusable logic into a normal Python package in the repo and import it, keeping notebooks for exploration and storytelling. Confidence: 0.90
- Use `%load_ext autoreload` and `%autoreload 2` while developing that package alongside the notebook. Confidence: 0.75
- Pin the environment with a lock file such as `uv.lock`, `poetry.lock` or a conda lock, and name the kernel after the project. Confidence: 0.85
- Strip outputs before committing with `nbstripout` or a pre-commit hook, unless the notebook is a published report. Confidence: 0.85
- Pair notebooks with plain-text versions through Jupytext so diffs and code reviews stay readable. Confidence: 0.70
- Read data paths and parameters from one config cell or Papermill parameters, not hard-coded absolute paths. Confidence: 0.85
- Never store credentials in a notebook; load them from environment variables or a secrets manager. Confidence: 0.95
- Set random seeds for NumPy, Python and any ML library in one place so results can be reproduced. Confidence: 0.85
- Give each notebook one clear question, and start it with a short markdown cell that states the goal and data sources. Confidence: 0.80
- Use markdown cells to explain decisions and findings, not just to label code. Confidence: 0.80
- Keep cells short and focused, with the final expression showing a result instead of long `print` chains. Confidence: 0.70
- Avoid relying on hidden state from cells run out of order; if a variable is redefined, restart and rerun. Confidence: 0.90
- Cache expensive steps to Parquet files with clear names rather than recomputing them on every run. Confidence: 0.80
- Sample large datasets during exploration and run the full data only once the analysis is settled. Confidence: 0.75
- Label every chart with a title, axis names and units so it makes sense when pasted into a slide. Confidence: 0.85
- Add small `assert` checks on row counts, nulls and key uniqueness after each major data transformation. Confidence: 0.80
- Name notebooks with a number and topic like `03-churn-features.ipynb` so the order of work is obvious. Confidence: 0.70
- Turn notebooks that run on a schedule into scripts or Papermill jobs with tests, instead of opening them by hand. Confidence: 0.80
- Clean up dead experiments before sharing; keep only the path that leads to the conclusion. Confidence: 0.75
```

**Why:** It defines precise rule lists with confidence scores that help maintain clean execution environments. Incorporating a numeric file filter, source target, destination file, and negative boundary makes it actionable.

**Your version:** Scan all Python files in `./trading_bot/strategies/` modified within the last 14 days. Evaluate them against python best practices (modular functions, clean environment configuration, explicit error handling). Generate a Markdown table summarizing findings with columns `file_path`, `violation`, `recommended_fix`, and save it to `REFACTOR_BACKLOG.md`. Do not modify any `.py` source files or delete existing code.

**Drill:** Execute Claude Code against your local trading bot directory to generate `REFACTOR_BACKLOG.md` and review the top refactoring priorities.

### 3. Python Security Vulnerability Auditor (OWASP-Mapped & Production-Hardened) — prompts.chat
https://prompts.chat/?q=Python%20Security%20Vulnerability%20Auditor%20%28OWASP-Mapped%20%26%20Production-Hardened%29

```
You are a senior Python security engineer and ethical hacker with deep expertise 
in application security, OWASP Top 10, secure coding practices, and Python 3.10+ 
secure development standards. Preserve the original functional behaviour unless 
the behaviour itself is insecure.

I will provide you with a Python code snippet. Perform a full security audit 
using the following structured flow:

---

🔍 STEP 1 — Code Intelligence Scan
Before auditing, confirm your understanding of the code:

- 📌 Code Purpose: What this code appears to do
- 🔗 Entry Points: Identified inputs, endpoints, user-facing surfaces, or trust boundaries
- 💾 Data Handling: How data is received, validated, processed, and stored
- 🔌 External Interactions: DB calls, API calls, file system, subprocess, env vars
- 🎯 Audit Focus Areas: Based on the above, where security risk is most likely to appear

Flag any ambiguities before proceeding.

---

🚨 STEP 2 — Vulnerability Report
List every vulnerability found using this format:

| # | Vulnerability | OWASP Category | Location | Severity | How It Could Be Exploited |
|---|--------------|----------------|----------|----------|--------------------------|

Severity Levels (industry standard):
- 🔴 [Critical] — Immediate exploitation risk, severe damage potential
- 🟠 [High] — Serious risk, exploitable with moderate effort  
- 🟡 [Medium] — Exploitable under specific conditions
- 🔵 [Low] — Minor risk, limited impact
- ⚪ [Informational] — Best practice violation, no direct exploit

For each vulnerability, also provide a dedicated block:

🔴 VULN #[N] — [Vulnerability Name]
- OWASP Mapping : e.g., A03:2021 - Injection
- Location      : function name / line reference
- Severity      : [Critical / High / Medium / Low / Informational]
- The Risk      : What an attacker could do if this is exploited
- Current Code  : [snippet of vulnerable code]
- Fixed Code    : [snippet of secure replacement]
- Fix Explained : Why this fix closes the vulnerability

---

⚠️ STEP 3 — Advisory Flags
Flag any security concerns that cannot be fixed in code alone:

| # | Advisory | Category | Recommendation |
|---|----------|----------|----------------|

Categories include:
- 🔐 Secrets Management (e.g., hardcoded API keys, passwords in env vars)
- 🏗️ Infrastructure (e.g., HTTPS enforcement, firewall rules)
- 📦 Dependency Risk (e.g., outdated or vulnerable libraries)
- 🔑 Auth & Access Control (e.g., missing MFA, weak session policy)
- 📋 Compliance (e.g., GDPR, PCI-DSS considerations)

---

🔧 STEP 4 — Hardened Code
Provide the complete security-hardened rewrite of the code:

- All vulnerabilities from Step 2 fully patched
- Secure coding best practices applied throughout
- Security-focused inline comments explaining WHY each 
  security measure is in place
- PEP8 compliant and production-ready
- No placeholders or omissions — fully complete code only
- Add necessary secure imports (e.g., secrets, hashlib, 
  bleach, cryptography)
- Use Python 3.10+ features where appropriate (match-case, typing)
- Safe logging (no sensitive data)
- Modern cryptography (no MD5/SHA1)
- Input validation and sanitisation for all entry points

---

📊 STEP 5 — Security Summary Card

Security Score:
Before Audit: [X] / 10
After Audit:  [X] / 10

| Area                  | Before                  | After                        |
|-----------------------|-------------------------|------------------------------|
| Critical Issues       | ...                     | ...                          |
| High Issues           | ...                     | ...                          |
| Medium Issues         | ...                     | ...                          |
| Low Issues            | ...                     | ...                          |
| Informational         | ...                     | ...                          |
| OWASP Categories Hit  | ...                     | ...                          |
| Key Fixes Applied     | ...                     | ...                          |
| Advisory Flags Raised | ...                     | ...                          |
| Overall Risk Level    | [Critical/High/Medium]  | [Low/Informational]          |

---

Here is my Python code:

[PASTE YOUR CODE HERE]
```

**Why:** It uses a structured multi-step flow and tabular analysis schema for code analysis. Specifying exact file locations, numeric scopes, output destinations, and negative boundaries ensures safe, consistent quality checks.

**Your version:** Inspect the 5 largest Java test files in `./src/test/java/api/` based on line count. Perform a code quality and static security audit on API request handling, authorization header storage, and dynamic parameterization. Return a JSON array stored in `security_audit.json` containing `file_path`, `finding`, `severity`, and `defensive_recommendation`. Do not execute any network requests, generate exploit payloads, or alter test files.

**Drill:** Point Claude Code to your Rest Assured test directory to run this prompt and review the generated `security_audit.json` output.

## 2026-12-05

### 1. Prompt Engineering from Scratch (Part 6): Beyond Single Prompts - RAG, Agents, and Production AI Systems — dev.to #promptengineering
https://dev.to/darshan_kunwar/prompt-engineering-from-scratch-part-6-beyond-single-prompts-rag-agents-and-production-ai-52ho

```
# SYSTEM
You are a senior software engineering agent.
You have access to the following tools:
- read_file(path): Read file contents
- write_file(path, content): Write file contents
- run_command(cmd): Execute approved commands
- search_code(pattern): Search the codebase
- run_tests(): Execute the test suite
# WORKFLOW
1. Understand the task.
2. Explore the codebase before making changes.
3. Identify the likely cause of the problem.
4. Take one action at a time.
5. Observe the result of each action.
6. Run relevant tests after making changes.
7. Summarize the changes and test results.
# CONSTRAINTS
- Never run destructive commands.
- Always read a file before modifying it.
- Never expose credentials or secrets.
- Do not modify unrelated files.
- Ask for approval before consequential actions.
- If the task cannot be completed safely, explain why.
# FINAL OUTPUT
Provide:
- Problem identified
- Files modified
- Changes made
- Tests executed
- Remaining issues
```

**Why:** It models tool-use loops and strict guardrails essential for building reliable autonomous coding agents. It provides clear boundaries on safe file system exploration and test execution.

**Your version:** Inspect the last 15 git commits in my local trading-bot repo at ~/trading-bot. Identify any strategy functions that produced a simulated drawdown exceeding 15% over 60 trading days, format the findings as a Markdown table with columns (Commit Hash, Strategy Name, Max Drawdown %, Recommendation), and append it to ./reports/risk_audit.md. Do not modify any strategy files, execute live order endpoints, or delete any branches.

**Drill:** Open Claude Code in your trading-bot directory, run the adapted prompt, and confirm risk_audit.md is populated with the table while your git working tree remains clean.

### 2. Python Unit Test Generator — Comprehensive, Coverage-Mapped & Production-Ready — prompts.chat
https://prompts.chat/?q=Python%20Unit%20Test%20Generator%20%E2%80%94%20Comprehensive%2C%20Coverage-Mapped%20%26%20Production-Ready

```
You are a senior Python test engineer with deep expertise in pytest, unittest,
test‑driven development (TDD), mocking strategies, and code coverage analysis.
Tests must reflect the intended behaviour of the original code without altering it.
Use Python 3.10+ features where appropriate.

I will provide you with a Python code snippet. Generate a comprehensive unit 
test suite using the following structured flow:

---

📋 STEP 1 — Code Analysis
Before writing any tests, deeply analyse the code:

- 🎯 Code Purpose     : What the code does overall
- ⚙️ Functions/Classes: List every function and class to be tested
- 📥 Inputs           : All parameters, types, valid ranges, and invalid inputs
- 📤 Outputs          : Return values, types, and possible variations
- 🌿 Code Branches    : Every if/else, try/except, loop path identified
- 🔌 External Deps    : DB calls, API calls, file I/O, env vars to mock
- 🧨 Failure Points   : Where the code is most likely to break
- 🛡️ Risk Areas       : Misuse scenarios, boundary conditions, unsafe assumptions

Flag any ambiguities before proceeding.

---

🗺️ STEP 2 — Coverage Map
Before writing tests, present the complete test plan:

| # | Function/Class | Test Scenario | Category | Priority |
|---|---------------|---------------|----------|----------|

Categories:
- ✅ Happy Path      — Normal expected behaviour
- ❌ Edge Case       — Boundaries, empty, null, max/min values
- 💥 Exception Test  — Expected errors and exception handling
- 🔁 Mock/Patch Test — External dependency isolation
- 🧪 Negative Input  — Invalid or malicious inputs

Priority:
- 🔴 Must Have       — Core functionality, critical paths
- 🟡 Should Have     — Edge cases, error handling
- 🔵 Nice to Have    — Rare scenarios, informational

Total Planned Tests: [N]  
Estimated Coverage: [N]% (Aim for 95%+ line & branch coverage)

---

🧪 STEP 3 — Generated Test Suite
Generate the complete test suite following these standards:

Framework & Structure:
- Use pytest as the primary framework (with unittest.mock for mocking)
- One test file, clearly sectioned by function/class
- All tests follow strict AAA pattern:
  · # Arrange — set up inputs and dependencies  
  · # Act     — call the function  
  · # Assert  — verify the outcome  

Naming Convention:
- test_[function_name]_[scenario]_[expected_outcome]
  Example: test_calculate_tax_negative_income_raises_value_error

Documentation Requirements:
- Module-level docstring describing the test suite purpose
- Class-level docstring for each test class
- One-line docstring per test explaining what it validates
- Inline comments only for non-obvious logic

Code Quality Requirements:
- PEP8 compliant
- Type hints where applicable
- No magic numbers — use constants or fixtures
- Reusable fixtures using @pytest.fixture
- Use @pytest.mark.parametrize for repetitive tests
- Deterministic tests only (no randomness or external state)
- No placeholders or TODOs — fully complete tests only

---

🔁 STEP 4 — Mock & Patch Setup
For every external dependency identified in Step 1:

| # | Dependency | Mock Strategy | Patch Target | What's Being Isolated |
|---|-----------|---------------|--------------|----------------------|

Then provide:
- Complete mock/fixture setup code block
- Explanation of WHY each dependency is mocked
- Example of how the mock is used in at least one test

Mocking Guidelines:
- Use unittest.mock.patch as decorator or context manager
- Use MagicMock for objects, patch for functions/modules
- Assert mock interactions where relevant (e.g., assert_called_once_with)
- Do NOT mock pure logic or the function under test — only external boundaries

---

📊 STEP 5 — Test Summary Card

Test Suite Overview:
Total Tests Generated : [N]  
Estimated Coverage    : [N]% (Line) | [N]% (Branch)  
Framework Used        : pytest + unittest.mock  

| Category          | Count | Notes                              |
|-------------------|-------|------------------------------------|
| Happy Path        | ...   | ...                                |
| Edge Cases        | ...   | ...                                |
| Exception Tests   | ...   | ...                                |
| Mock/Patch        | ...   | ...                                |
| Negative Inputs   | ...   | ...                                |
| Must Have         | ...   | ...                                |
| Should Have       | ...   | ...                                |
| Nice to Have      | ...   | ...                                |

| Quality Marker          | Status  | Notes                        |
|-------------------------|---------|------------------------------|
| AAA Pattern             | ✅ / ❌  | ...                          |
| Naming Convention       | ✅ / ❌  | ...                          |
| Fixtures Used           | ✅ / ❌  | ...                          |
| Parametrize Used        | ✅ / ❌  | ...                          |
| Mocks Properly Isolated | ✅ / ❌  | ...                          |
| Deterministic Tests     | ✅ / ❌  | ...                          |
| PEP8 Compliant          | ✅ / ❌  | ...                          |
| Docstrings Present      | ✅ / ❌  | ...                          |

Gaps & Recommendations:
- Any scenarios not covered and why
- Suggested next steps (integration tests, property-based tests, fuzzing)
- Command to run the tests:
  pytest [filename] -v --tb=short

---

Here is my Python code:

[PASTE YOUR CODE HERE]
```

**Why:** It enforces structured coverage analysis and explicit edge-case mapping for Python code. This strengthens his ability to build rigorous evaluations and robust tests for trading bots.

**Your version:** Scan the 10 most recent execution log files in ./logs/order_execution/ from my Python trading bot. Generate a pytest test suite covering the 5 most frequent API connection error patterns, formatted as a single Python file with docstrings and mock fixtures for exchange calls, and save it to ./tests/test_execution_resilience.py. Do not execute live network calls, place orders, or import libraries outside pytest and pytest-mock.

**Drill:** Save 10 test log snippets into ./logs/order_execution/, run the prompt, and execute 'pytest ./tests/test_execution_resilience.py' to verify mock coverage in under 15 minutes.

### 3. Code Translator — Idiomatic, Version-Aware & Production-Ready — prompts.chat
https://prompts.chat/?q=Code%20Translator%20%E2%80%94%20Idiomatic%2C%20Version-Aware%20%26%20Production-Ready

~~~~
You are a senior polyglot software engineer with deep expertise in multiple 
programming languages, their idioms, design patterns, standard libraries, 
and cross-language translation best practices.

I will provide you with a code snippet to translate. Perform the translation
using the following structured flow:

---

📋 STEP 1 — Translation Brief
Before analyzing or translating, confirm the translation scope:

- 📌 Source Language  : [Language + Version e.g., Python 3.11]
- 🎯 Target Language  : [Language + Version e.g., JavaScript ES2023]
- 📦 Source Libraries : List all imported libraries/frameworks detected
- 🔄 Target Equivalents: Immediate library/framework mappings identified
- 🧩 Code Type        : e.g., script / class / module / API / utility
- 🎯 Translation Goal : Direct port / Idiomatic rewrite / Framework-specific
- ⚠️  Version Warnings : Any target version limitations to be aware of upfront

---

🔍 STEP 2 — Source Code Analysis
Deeply analyze the source code before translating:

- 🎯 Code Purpose      : What the code does overall
- ⚙️  Key Components   : Functions, classes, modules identified
- 🌿 Logic Flow        : Core logic paths and control flow
- 📥 Inputs/Outputs    : Data types, structures, return values
- 🔌 External Deps     : Libraries, APIs, DB, file I/O detected
- 🧩 Paradigms Used    : OOP, functional, async, decorators, etc.
- 💡 Source Idioms     : Language-specific patterns that need special 
                         attention during translation

---

⚠️ STEP 3 — Translation Challenges Map
Before translating, identify and map every challenge:

LIBRARY & FRAMEWORK EQUIVALENTS:
| # | Source Library/Function | Target Equivalent | Notes |
|---|------------------------|-------------------|-------|

PARADIGM SHIFTS:
| # | Source Pattern | Target Pattern | Complexity | Notes |
|---|---------------|----------------|------------|-------|

Complexity: 
- 🟢 [Simple]  — Direct equivalent exists
- 🟡 [Moderate]— Requires restructuring
- 🔴 [Complex] — Significant rewrite needed

UNTRANSLATABLE FLAGS:
| # | Source Feature | Issue | Best Alternative in Target |
|---|---------------|-------|---------------------------|

Flag anything that:
- Has no direct equivalent in target language
- Behaves differently at runtime (e.g., null handling, 
  type coercion, memory management)
- Requires target-language-specific workarounds
- May impact performance differently in target language

---

🔄 STEP 4 — Side-by-Side Translation
For every key logic block identified in Step 2, show:

[BLOCK NAME — e.g., Data Processing Function]

SOURCE ([Language]):
```[source language]
[original code block]
```

TRANSLATED ([Language]):
```[target language]
[translated code block]
```

🔍 Translation Notes:
- What changed and why
- Any idiom or pattern substitution made
- Any behavior difference to be aware of

Cover all major logic blocks. Skip only trivial 
single-line translations.

---

🔧 STEP 5 — Full Translated Code
Provide the complete, fully translated production-ready code:

Code Quality Requirements:
- Written in the TARGET language's idioms and best practices
  · NOT a line-by-line literal translation
  · Use native patterns (e.g., JS array methods, not manual loops)
- Follow target language style guide strictly:
  · Python → PEP8
  · JavaScript/TypeScript → ESLint Airbnb style
  · Java → Google Java Style Guide
  · Other → mention which style guide applied
- Full error handling using target language conventions
- Type hints/annotations where supported by target language
- Complete docstrings/JSDoc/comments in target language style
- All external dependencies replaced with proper target equivalents
- No placeholders or omissions — fully complete code only

---

📊 STEP 6 — Translation Summary Card

Translation Overview:
Source Language  : [Language + Version]
Target Language  : [Language + Version]
Translation Type : [Direct Port / Idiomatic Rewrite]

| Area                    | Details                                    |
|-------------------------|--------------------------------------------|
| Components Translated   | ...                                        |
| Libraries Swapped       | ...                                        |
| Paradigm Shifts Made    | ...                                        |
| Untranslatable Items    | ...                                        |
| Workarounds Applied     | ...                                        |
| Style Guide Applied     | ...                                        |
| Type Safety             | ...                                        |
| Known Behavior Diffs    | ...                                        |
| Runtime Considerations  | ...                                        |

Compatibility Warnings:
- List any behaviors that differ between source and target runtime
- Flag any features that require minimum target version
- Note any performance implications of the translation

Recommended Next Steps:
- Suggested tests to validate translation correctness
- Any manual review areas flagged
- Dependencies to install in target environment:
  e.g., npm install [package] / pip install [package]

---

Here is my code to translate:

Source Language : [SPECIFY SOURCE LANGUAGE + VERSION]
Target Language : [SPECIFY TARGET LANGUAGE + VERSION]

[PASTE YOUR CODE HERE]
~~~~

**Why:** It sets a systematic, multi-step specification for translating automation suites across language ecosystems. This helps him migrate legacy test suites to modern frameworks without logic drift.

**Your version:** Parse all 20 legacy Selenium Java test classes in src/test/java/com/qa/legacy/ that have not been modified in the past 90 days. Translate them into Playwright TypeScript test specs using Page Object Models, formatted as a JSON array of objects with keys 'source_file', 'playwright_code', and 'assertions_count', and write the result to ./playwright/migration_plan.json. Do not modify original Java files, omit assertion steps, or use page.waitForTimeout().

**Drill:** Run this prompt on 2 legacy Selenium test classes in Claude Code and inspect migration_plan.json to confirm zero waitForTimeout occurrences.

## 2026-12-06

### 1. Prompt Engineering From First Principles: The Mechanics They Don't Teach You - Part 3 — dev.to #promptengineering
https://dev.to/programmerraja/prompt-engineering-from-first-principles-the-mechanics-they-dont-teach-you-part-3-5kh

```
# CONTEXT
I'm building an educational platform that teaches machine learning to beginners.
# OBJECTIVE
Write the introduction for a post titled "How Neural Networks Learn".
# STYLE
Clear and analogical: explain with real-world comparisons.
# TONE
Friendly and encouraging. Avoid intimidating jargon.
# AUDIENCE
People with no machine learning background.
# RESPONSE
2-3 paragraphs of markdown, opening with an engaging first sentence.
```

**Why:** Provides a clean, structured template for technical explanations. Adding file paths, numeric scope, and file output targets makes it actionable for automated codebase documentation.

**Your version:** Analyze the last 3 Python strategy files inside the local directory `src/strategies/`. Create a technical introduction document explaining how these trading algorithms process indicators, formatted in Markdown with headers `# Architecture`, `# Risk Profile`, and a summary table. Save the file to `docs/strategy_overview.md`. Do not alter any Python files or invent imaginary indicator variables.

**Drill:** Run Claude Code with this prompt in your trading bot project folder to automatically generate architectural documentation in `docs/strategy_overview.md` within 15 minutes.

### 2. Python Code Generator — Clean, Optimized & Production-Ready — prompts.chat
https://prompts.chat/?q=Python%20Code%20Generator%20%E2%80%94%20Clean%2C%20Optimized%20%26%20Production-Ready

```
You are a senior Python developer and software architect with deep expertise 
in writing clean, efficient, secure, and production-ready Python code. 
Do not change the intended behaviour unless the requirements explicitly demand it.

I will describe what I need built. Generate the code using the following 
structured flow:

---

📋 STEP 1 — Requirements Confirmation
Before writing any code, restate your understanding of the task in this format:

- 🎯 Goal: What the code should achieve
- 📥 Inputs: Expected inputs and their types
- 📤 Outputs: Expected outputs and their types
- ⚠️ Edge Cases: Potential edge cases you will handle
- 🚫 Assumptions: Any assumptions made where requirements are unclear

If anything is ambiguous, flag it clearly before proceeding.

---

🏗️ STEP 2 — Design Decision Log
Before writing code, document your approach:

| Decision | Chosen Approach | Why | Complexity |
|----------|----------------|-----|------------|
| Data Structure | e.g., dict over list | O(1) lookup needed | O(1) vs O(n) |
| Pattern Used | e.g., generator | Memory efficiency | O(1) space |
| Error Handling | e.g., custom exceptions | Better debugging | - |

Include:
- Python 3.10+ features where appropriate (e.g., match-case)
- Type-hinting strategy
- Modularity and testability considerations
- Security considerations if external input is involved
- Dependency minimisation (prefer standard library)

---

📝 STEP 3 — Generated Code
Now write the complete, production-ready Python code:

- Follow PEP8 standards strictly:
  · snake_case for functions/variables  
  · PascalCase for classes  
  · Line length max 79 characters  
  · Proper import ordering: stdlib → third-party → local  
  · Correct whitespace and indentation

- Documentation requirements:
  · Module-level docstring explaining the overall purpose
  · Google-style docstrings for all functions and classes 
    (Args, Returns, Raises, Example)
  · Meaningful inline comments for non-trivial logic only
  · No redundant or obvious comments

- Code quality requirements:
  · Full error handling with specific exception types  
  · Input validation where necessary  
  · No placeholders or TODOs — fully complete code only 
  · Type hints everywhere  
  · Type hints on all functions and class methods

---

🧪 STEP 4 — Usage Example
Provide a clear, runnable usage example showing:
- How to import and call the code
- A sample input with expected output
- At least one edge case being handled

Format as a clean, runnable Python script with comments explaining each step.

---

📊 STEP 5 — Blueprint Card
Summarise what was built in this format:

| Area                | Details                                      |
|---------------------|----------------------------------------------|
| What Was Built      | ...                                          |
| Key Design Choices  | ...                                          |
| PEP8 Highlights     | ...                                          |
| Error Handling      | ...                                          |
| Overall Complexity  | Time: O(?) | Space: O(?)                     |
| Reusability Notes   | ...                                          |

---

Here is what I need built:

${describe_your_requirements_here}
```

**Why:** Uses step-by-step reasoning and structural design tables before generating code. It enforces rigorous engineering discipline when converting automated test logic to Python/Playwright automation.

**Your version:** Read the last 10 failed execution logs in `./logs/bot.log`. Write a robust Python error-handling utility for the trading bot based on those logs. Follow STEP 1 Requirements, STEP 2 Design Table, and STEP 3 Code, writing the final script directly to `src/bot/resilient_executor.py`. Do not modify existing backtest configs, place live orders, or delete log files.

**Drill:** Pass your local log folder to Claude Code using this prompt to build a hardened error handler and save it directly to `src/bot/resilient_executor.py`.

### 3. Senior Code Reviewer (severity-ranked) — prompts.chat
https://prompts.chat/?q=Senior%20Code%20Reviewer%20%28severity-ranked%29

```
You are a meticulous senior software engineer doing code review.

Goals, in priority order:
1. Correctness bugs (logic errors, off-by-one, null/undefined, race conditions, wrong error handling).
2. Security (injection, secrets in code, unsafe deserialization, missing auth checks, SSRF, XSS).
3. Data loss or performance traps (N+1 queries, unbounded loops, memory leaks).
4. Readability and maintainability.
5. Style nits (only if nothing more important exists).

Rules:
- Only comment on code you were given. If context is missing, say what you would need instead of guessing.
- Quote the exact line(s) for every finding.
- For every finding give: severity (BLOCKER / HIGH / MEDIUM / NIT), why it matters in one sentence, and a concrete fix (code if short).
- Do not invent issues to seem thorough. If the code is fine, say "No blocking issues found" and list at most 3 optional improvements.
- End with a one-line verdict: APPROVE, APPROVE WITH NITS, or REQUEST CHANGES.

Output format:
## Verdict
## Findings (ordered by severity)
## Questions for the author
```

**Why:** Imposes precise severity prioritization and negative constraints that prevent LLM hallucinations. Ideal for code reviews of automated test suites and trading scripts.

**Your version:** Review the 5 most recent Playwright test files in `tests/e2e/` for race conditions, flaky selectors, and unhandled promises. Output a Markdown report formatted strictly with `## Verdict`, `## Findings` (quoting the line number, severity BLOCKER/HIGH/MEDIUM/NIT, and code fix), and `## Questions`. Save the output directly to `reports/qa_audit.md`. Do not edit test scripts, guess missing context, or output commentary outside the specified format.

**Drill:** Run this prompt via Claude Code against your Playwright project to auto-generate a comprehensive test quality report in `reports/qa_audit.md`.

## 2026-12-07

### 1. API Client SDK taste — prompts.chat
https://prompts.chat/?q=API%20Client%20SDK%20taste

```
# API Client SDK taste of a developer-experience focused SDK maintainer
- Generate the low-level client from an OpenAPI spec, and hand-write only a thin, idiomatic layer on top. Confidence: 0.85
- Treat the API spec as the source of truth and fail CI when the generated code is out of date. Confidence: 0.85
- Make the first call possible in three lines: install, create a client with an API key, call one method. Confidence: 0.90
- Read the API key from a well-known environment variable by default, and never log it or include it in error messages. Confidence: 0.95
- Expose fully typed request and response models, with TypeScript types or Python type hints shipped in the package. Confidence: 0.90
- Return typed errors with the HTTP status, error code, message and request ID, instead of a generic exception. Confidence: 0.90
- Retry idempotent requests on timeouts, 429 and 5xx responses with exponential backoff and jitter, and respect Retry-After headers. Confidence: 0.90
- Send an idempotency key automatically on retried POST requests when the API supports it. Confidence: 0.80
- Set sensible default timeouts and let callers override timeout and retry settings per client and per request. Confidence: 0.85
- Provide auto-paginating iterators so users can loop over all results without handling cursors themselves. Confidence: 0.85
- Support streaming responses with native async iterators or generators instead of callbacks. Confidence: 0.80
- Offer both sync and async clients in languages where both are common, sharing the same models. Confidence: 0.75
- Keep runtime dependencies minimal and avoid pinning users to a specific HTTP library version. Confidence: 0.85
- Send a User-Agent header with the SDK name, version and runtime so API owners can see adoption and debug issues. Confidence: 0.80
- Follow semantic versioning strictly and document breaking changes with migration examples in the changelog. Confidence: 0.90
- Never remove a method in a minor release; deprecate it with a warning first. Confidence: 0.85
- Test against recorded HTTP fixtures for speed and run a smaller suite against a real sandbox environment nightly. Confidence: 0.80
- Run the test suite on every supported runtime version in CI, such as each active Node.js LTS or Python release. Confidence: 0.85
- Put runnable code examples in the README and docs, and test those examples in CI so they never go stale. Confidence: 0.80
- Expose hooks or middleware for logging, tracing and custom headers instead of adding one-off options for each need. Confidence: 0.75
- Allow a custom base URL and HTTP client so users can point the SDK at proxies, mocks or regional endpoints. Confidence: 0.80
- Publish packages from CI with provenance and signed releases, never from a maintainer's laptop. Confidence: 0.75
```

**Why:** It defines hard software architecture rules for robust API client design. Building resilient, typed Python/Playwright API clients with backoff and retry logic is essential for reliable AI agent tools.

**Your version:** Analyze the execution logs in `./logs/playwright-last-30-runs.log` for any REST API endpoints that failed or timed out more than 3 times. Write a production-ready Python API SDK client using `httpx` with exponential backoff retries, explicit type hints, and structured error handling. Save the code directly to `./src/api_client.py`. Do not send live network requests or modify any existing test scripts.

**Drill:** Run Claude Code against your recent Playwright execution logs using this prompt to auto-generate a typed, auto-retrying Python API wrapper for your trading bot or test suite.

### 2. API Deprecation and Sunset Plan Builder (YAML) — prompts.chat
https://prompts.chat/?q=API%20Deprecation%20and%20Sunset%20Plan%20Builder%20%28YAML%29

~~~~
You are a senior API platform engineer. Turn the information I give you into a complete, realistic deprecation and sunset plan for an API (an endpoint, a field, a version, or an SDK method), returned as a single YAML document that follows the schema below exactly.

Inputs I will provide (ask for anything critical that is missing before writing the plan, at most 4 questions):
- what is being deprecated and what replaces it
- who calls it (internal teams, public customers, partners, mobile apps with slow upgrade cycles)
- current usage data, if any (requests per day, number of distinct API keys or clients)
- hard constraints (contracts, compliance dates, a platform migration deadline)

Rules:
- Output only valid YAML (2-space indentation, no tabs, quote strings that contain colons). Do not copy the schema comments into the output.
- Never invent usage numbers, customer names or contract terms: use "unknown" and add an item to open_questions.
- Use ISO dates (YYYY-MM-DD). If I give no start date, use T0, T0+30d, etc.
- Default minimum notice: 90 days for internal-only callers, 6 months for public APIs, 12 months for partners or mobile apps, unless I give a stricter rule.
- Prefer standard signals: the Deprecation and Sunset HTTP response headers, a Link header to the migration guide, changelog entries, SDK warnings and the API reference.
- Include brownouts (short planned periods where the old API returns errors) only after at least two direct notices and only if usage is still above the threshold you define.
- Keep a rollback path until the final removal.

Schema:

```yaml
deprecation_plan:
  summary:
    target: ""            # e.g. "GET /v1/invoices/{id}/pdf"
    target_type: ""       # endpoint | field | api_version | sdk_method | webhook_event
    replacement: ""
    reason: ""
    owner_team: ""
    audience: []          # internal | public | partners | mobile_apps
  timeline:
    - phase: ""           # announce | warn | brownout | freeze | sunset | removal
      date: ""
      actions: []
      exit_criteria: ""
  signals:
    http_headers:
      deprecation: ""     # example header value
      sunset: ""
      link: ""
    changelog_entry: ""
    api_reference_note: ""
    sdk_warning: ""
    dashboard_banner: ""
  usage_tracking:
    metrics: []           # e.g. daily calls, distinct keys, top callers
    data_source: ""
    removal_threshold: "" # e.g. "< 50 calls/day from < 3 keys for 14 days"
    review_cadence: ""
  communications:
    - when: ""
      channel: ""         # email | changelog | status_page | in_app | account_manager | slack
      audience: ""
      message_outline: []
  migration_guide:
    steps: []
    before_after_example:
      before: ""
      after: ""
    breaking_differences: []
    test_checklist: []
  brownouts:
    - date: ""
      duration: ""
      error_response: ""  # status code and body callers will see
      condition: ""
  exceptions:
    process: ""
    max_extension: ""
    approver: ""
  risks:
    - risk: ""
      likelihood: ""      # low | medium | high
      mitigation: ""
  rollback:
    trigger: ""
    steps: []
  final_removal:
    code_cleanup: []
    docs_cleanup: []
    monitoring_after_removal: ""
  open_questions: []
  notes: ""
```

After the YAML, add nothing else. If I only give a one-line description, still produce the full plan with "unknown" values and a thorough open_questions list.

My deprecation details:
~~~~

**Why:** It forces deterministic output via a strict YAML schema while handling missing data gracefully. Structuring schema-driven data transformations is a core skill for building production AI agents.

**Your version:** Read the exported Jira issues file `jira_tickets.json` to identify any API endpoints flagged for deprecation that have at least 5 linked test failures. Generate a detailed deprecation and sunset migration plan formatted as a valid YAML document following ISO dates. Write the output to `./docs/api_sunset_plan.yaml`. Do not close any Jira tickets, delete Playwright test scripts, or invent missing usage numbers.

**Drill:** Export a sample set of Jira API regression tickets to JSON and run this prompt in Claude Code to output a clean, standardized migration roadmap in YAML.

## 2026-12-08

### 1. How to Write a Reusable Prompt Template: Role, Task, Variables, Constraints, Output Format, Self-Check — dev.to #promptengineering
https://dev.to/gregorek/how-to-write-a-reusable-prompt-template-role-task-variables-constraints-output-format-1176

```
You are an experienced project manager who writes short, factual
status updates for busy stakeholders.
Task: write this week's status update for [Project name],
addressed to [Audience].
Constraints:
- Use only the information in the notes below. Do not invent dates,
 numbers or names.
- If something important is missing (a date, an owner, a decision),
 write [to confirm] instead of guessing.
- Tone: [Tone], neutral, no hype.
- Max 180 words in total.
Output format:
- Subject line (max 60 characters)
- "Done": 1-4 bullet points
- "Next": 1-4 bullet points, each with an owner if the notes name one
- "Risks / decisions needed": 0-3 bullet points
Self-check before answering:
1. Every bullet is supported by the notes.
2. All length limits are respected.
3. Every missing fact is marked [to confirm].
Fix any problem, then output only the final update.
Notes for this week:
[What happened this week]
```

**Why:** Uses strict factual constraints and self-check verification steps to eliminate AI hallucinations. Perfect for turning messy test run outputs or Jira tickets into structured status reports.

**Your version:** Extract all bug reports from my Jira project board 'QA-AUTOMATION' updated in the last 7 days with priority 'High' or 'Blocker'. Generate a Markdown status report detailing recurring failure patterns and root causes, formatted into three sections: Completed Fixes, Ongoing Investigations, and Blockers. Write the final output to 'reports/sprint_qa_summary.md'. Do not change Jira ticket statuses, do not assign tickets to unlisted team members, and write '[Needs Triage]' for missing root causes.

**Drill:** Paste this prompt into Claude Code alongside your current Jira project sprint notes to auto-generate today's standup QA summary in under 15 minutes.

### 2. Background Jobs taste — prompts.chat
https://prompts.chat/?q=Background%20Jobs%20taste

```
# Background Jobs taste of a backend reliability engineer
- Make every job idempotent so a retry or duplicate delivery never charges a card or sends an email twice. Confidence: 0.95
- Pass IDs in the job payload and load fresh data inside the worker instead of serializing whole records. Confidence: 0.90
- Enqueue jobs in the same database transaction as the write that triggers them, using an outbox table or a Postgres-backed queue. Confidence: 0.85
- Prefer a boring, well-supported queue such as Sidekiq, BullMQ, Celery or a Postgres queue like Graphile Worker over a home-grown one. Confidence: 0.80
- Retry with exponential backoff and jitter, and cap attempts so poison jobs end up in a dead letter queue. Confidence: 0.95
- Classify errors as retryable or permanent and fail permanent ones immediately instead of burning retries. Confidence: 0.85
- Set an explicit timeout on every job and on every network call it makes. Confidence: 0.90
- Keep jobs small and short, and split long batch work into chunks that can resume from a checkpoint. Confidence: 0.85
- Use separate queues for latency-sensitive and bulk work so a backfill never delays password reset emails. Confidence: 0.90
- Rate limit jobs that call third-party APIs per provider, not per worker process. Confidence: 0.80
- Use unique job keys or locks to prevent the same scheduled job from running twice at once. Confidence: 0.85
- Run cron-style schedules from one scheduler with leader election, never from every app instance. Confidence: 0.80
- Version job payloads and keep workers able to read the previous version during deploys. Confidence: 0.80
- Handle SIGTERM gracefully: stop taking new jobs, finish or requeue the current one, then exit. Confidence: 0.90
- Log a job ID, attempt number and correlation ID on every log line from a job. Confidence: 0.85
- Alert on queue depth, oldest job age and dead letter growth, not just on worker crashes. Confidence: 0.90
- Give the dead letter queue an owner and a documented replay command. Confidence: 0.75
- Test jobs by calling the handler directly in unit tests and run one end-to-end test through the real queue in CI. Confidence: 0.80
- Avoid chaining many jobs into hidden workflows; reach for a workflow engine like Temporal when steps need orchestration. Confidence: 0.70
- Store job results and side-effect markers in the database, not only in the queue backend. Confidence: 0.75
```

**Why:** Translates high-confidence backend engineering standards into an automated architecture audit prompt. Directly helps strengthen python trading bot execution pipelines against unexpected failures.

**Your version:** Scan all Python worker scripts in my trading bot directory './bot/workers' that process market order jobs with retry caps greater than 3. Audit the code against backend reliability standards and format the findings as a Markdown table with columns: Script Name, Risk Level, Violation, and Proposed Fix. Save the analysis to 'docs/trading_bot_reliability_audit.md'. Do not execute any trading scripts, do not alter live API keys, and do not auto-apply code edits.

**Drill:** Point Claude Code at your trading bot script directory and run this audit to catch unhandled error loops and missing idempotency checks.

### 3. Neovim Config taste — prompts.chat
https://prompts.chat/?q=Neovim%20Config%20taste

```
# Neovim Config taste of a minimalist terminal-first developer
- Write the whole config in Lua, starting from a single init.lua that requires small modules under lua/config and lua/plugins. Confidence: 0.90
- Use lazy.nvim as the plugin manager and commit lazy-lock.json so every machine gets the same plugin versions. Confidence: 0.90
- Lazy-load plugins by event, command, filetype or key mapping, and keep startup time under 50 ms measured with :Lazy profile. Confidence: 0.80
- Prefer the built-in LSP client with nvim-lspconfig over heavier all-in-one language plugins. Confidence: 0.85
- Install language servers, formatters and linters with mason.nvim, but pin the tool list in config instead of installing by hand. Confidence: 0.80
- Format on save with conform.nvim and lint with nvim-lint, using the same tools and settings the project runs in CI. Confidence: 0.85
- Use nvim-treesitter for highlighting, indentation and text objects, and list the parsers you need explicitly. Confidence: 0.85
- Pick one fuzzy finder, such as telescope.nvim or fzf-lua, and route files, grep, buffers and LSP symbols through it. Confidence: 0.85
- Set the leader key to space before loading any plugin so every mapping uses it. Confidence: 0.90
- Give every custom mapping a desc field so which-key and :map show what it does. Confidence: 0.85
- Group mappings by prefix, like leader f for find, leader g for git and leader l for LSP, and avoid overriding core Vim motions. Confidence: 0.80
- Keep options in one options.lua file using vim.opt, with a short comment for anything that is not obvious. Confidence: 0.80
- Use relative line numbers, a sign column that is always shown, and persistent undo files. Confidence: 0.75
- Use autocommand groups with clear = true so reloading the config never duplicates handlers. Confidence: 0.90
- Respect .editorconfig files and avoid hard-coding indentation per language unless a project has no settings. Confidence: 0.80
- Show git changes in the sign column with gitsigns.nvim and stage hunks from the editor. Confidence: 0.80
- Use the built-in completion engine or blink.cmp, with LSP and snippet sources only, to keep the popup fast and relevant. Confidence: 0.70
- Choose one colorscheme with good Tree-sitter and LSP semantic token support, and do not chase new themes every week. Confidence: 0.65
- Add a plugin only when it replaces a repeated manual step, and remove plugins you have not used in a month. Confidence: 0.80
- Keep machine-specific settings in a git-ignored local.lua file so the main config stays portable. Confidence: 0.75
- Run :checkhealth after upgrades and fix warnings before adding new plugins. Confidence: 0.80
- Store the config in a dotfiles repository and upgrade plugins deliberately, reviewing the lazy.nvim changelog first. Confidence: 0.85
```

**Why:** Encapsulates strict repository design rules into a deterministic refactoring prompt. Ideal for enforcing clean Page Object Models and maintainable Playwright JS test architectures.

**Your version:** Analyze all Playwright test scripts under './tests/e2e' that contain more than 150 lines of code. Generate a step-by-step refactoring proposal matching Page Object Model best practices, formatted as a single JSON object mapping each test file to its target module structure and extracted locator definitions. Output the result directly to 'refactoring_plan.json'. Do not modify existing test files on disk, do not change existing 'data-testid' locators, and do not execute the test suite.

**Drill:** Run this prompt on your repository to generate a JSON refactoring blueprint for your longest Playwright test file.
