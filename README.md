# JASP Plugin for MCP Agent Platforms

[English](README.md) | [中文](README.zh-CN.md)

An MCP plugin that uses **WorkBuddy as the chat front end** and **JASP as the statistics engine** (repository and package name: `jasp-bridge`). You describe what you need in natural language inside WorkBuddy; the plugin turns that into a confirmable analysis plan, runs it with local JASP/R, and returns the results as Markdown tables plus APA-style reporting hints.

> Current status (0.3.6, 2026-12-09): **26** runnable analysis types and **16** MCP tools. This release is not a new methods pack. Even when you only have a dataset and the experimental design is still unclear, the plugin first provides descriptives and lists a few plausible candidate methods that run only after you confirm them. This release also fixes an illegal regular-expression issue for correlation and regression on Windows, a bug that misclassified one-row-per-person wide tables as long format, and `[object Object]` values in descriptives tables. You can use design language such as “within-subjects” (组内), and colloquial names such as “reaction time” (反应时) can be matched to columns like `rt`. When you do not name a method, the plugin still offers confirmable suggestions based on the loaded table. Scale totals are suggestions only; the plugin does not compute them or reverse-score items automatically. Multifactor within-subjects designs still cannot be run. Generated `.jasp` files restore encoded column names (`jaspColumnN`) in result tables to the original variable names, and they write variable titles and SPSS value labels. Descriptives turn Shapiro-Wilk and the matrix scatter plot off by default; you can still turn them on when you ask. Excel (`.xlsx` / `.xls`) and SPSS (`.sav`) files can be loaded directly. Statistics, tables, plots, and `.jasp` files are produced only by the local JASP engine; the host only forwards and displays them. `RegressionLinear`, paired *t*, ANCOVA, and ANOVA are still marked beta. If local R/jaspTools is unavailable, the plugin falls back to **dry-run**: it writes reproducible artifacts but does not produce statistics.
>
> Source and releases: https://github.com/nanple/jasp-bridge
> The bundled user guide is [GUIDE.md](GUIDE.md). A visual walkthrough is in `docs/visual-guide.pdf`. Sample data files are in `examples/demo.csv`, `examples/factor-demo.csv`, and `examples/mixed-demo.csv`.
> WorkBuddy actually loads `~/.workbuddy/jasp-bridge`, not a delivery folder on the desktop.
> For non-WorkBuddy hosts (DeepSeek, Doubao, Qwen), see [SUPPORT-DEEPSEEK-DOUBAO.md](SUPPORT-DEEPSEEK-DOUBAO.md) and `configs/`.

---

## About JASP

[JASP](https://jasp-stats.org/) is an open-source statistics program supported by the University of Amsterdam. It is aimed at research and teaching, with a friendly point-and-click interface and results that update as you change options. This plugin is a bridge between WorkBuddy and a local JASP installation: you request an analysis in natural language, the plugin turns it into a confirmable plan, and JASP produces tables, plots, and `.jasp` files. The numbers always come from JASP, not from the host AI.

### Interface and results

The screenshots below are from the [JASP website](https://jasp-stats.org/).

**Main window.** Analysis modules are at the top, options are on the left, and results appear on the right as you select options.

![JASP main window: analysis options and results on the same screen](docs/images/jasp-main-interface.png)

**Analysis results.** Hypothesis tests, effect sizes, and plots can be shown together, and the output updates immediately when you change options.

![JASP analysis results: tables and plots update as options change](docs/images/jasp-results.png)

**Example `.jasp` files.** The official data library ships both datasets and ready-made analyses; opening a `.jasp` file shows the data, options, and results. This plugin also writes `.jasp` files that you can open in JASP.

![Example .jasp files in the JASP data library](docs/images/jasp-file-examples.png)

### Comparison with SPSS

JASP is free and open source, updates results as options change, reports hypothesis tests and effect sizes together, usually does not require syntax (point-and-click is enough), and is maintained by a community. SPSS requires a commercial license, follows a more fixed analysis workflow, and often writes results once into a separate output window. This plugin targets JASP so you can get analyses that open and can be checked on your own machine, while remaining free and open source.

---

## 1. What it solves

- **Drive JASP from chat:** you do not have to memorize menu paths or learn R syntax.
- **Plan first, then run:** variable mappings, method choices, and assumption checks are shown for confirmation first, so the AI does not silently analyze the wrong variables.
- **Numbers come only from JASP:** the plugin plans, calls, and formats; it does not invent statistics. WorkBuddy handles explanation and writing.
- **Data stays on the machine:** CSV snapshots, analysis requests, and results are stored in a local session directory.
- **Reproducible:** each run saves `request.json` + `data.csv` + `run_analysis.R` + `result.json`.

---

## 2. Architecture

```
You ⇄ WorkBuddy (chat / MCP host)
          │  stdio (command / args / env)
          ▼
   jasp-bridge MCP server (this repository)
   ├─ server.js        16 tools and session orchestration
   ├─ plan/            natural language → analysis plan → JASP options
   ├─ data/            CSV/TSV/JSON/Excel/SPSS → data dictionary + snapshot
   ├─ jasp/detect.js   detect JASP / Rscript / jaspTools capabilities
   ├─ jasp/rRunner.js  run Rscript in the background (headless)
   ├─ jasp/cliRunner.js replay a .jasp template with the JASP CLI
   └─ jasp/parse.js    result tables → Markdown
          │
          ▼
   JASP (bundled R engine) or Rscript + jaspTools
```

### Communication and data flow

1. **WorkBuddy → plugin:** MCP over stdio, with tool arguments validated against JSON Schema.
2. **Plugin → JASP:**
   - **Headless R (default):** a persistent `scripts/worker.R` loads `jaspTools` once, then runs analyses over a JSON-lines protocol. `scripts/run_analysis.R` remains as a one-shot fallback.
   - **JASP CLI template replay:** for an existing `.jasp` template, the plugin calls `JASP <template.jasp> --inputDataDir ... --outputDir ...` to rerun and export HTML/PDF.
   - **dry-run:** if R is not ready, the plugin writes the request and scripts but does not produce numbers.
3. **Plugin → WorkBuddy:** Markdown results plus artifact paths; every numeric value comes from JASP/R.

---

## 3. Installation

### 3.1 One-click install (recommended, option B)

Download the official portable package [jasp-bridge-0.3.6-portable.zip](https://github.com/nanple/jasp-bridge/releases/download/v0.3.6/jasp-bridge-0.3.6-portable.zip) from the GitHub Release, unzip it, and run the following in that directory:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The script will:

1. Copy the plugin to `~/.workbuddy/jasp-bridge`;
2. Locate a local JASP install (Store or desktop);
3. Build an offline runtime from that local JASP (about 1.7 GB; the first run is slower);
4. Write `~/.workbuddy/mcp.json`;
5. Run a `jasp_status` self-check.

Common parameters:

```powershell
.\install.ps1 -SkipRuntime    # keep an existing runtime; skip the copy
.\install.ps1 -Force          # rebuild the flattened library and module layout
.\install.ps1 -NoMcp          # install only; do not write mcp.json
.\install.ps1 -JaspPath "<your JASP install directory>\JASPDesktop.exe"   # non-standard location
.\install.ps1 -NodePath "C:\Program Files\nodejs\node.exe"
```

### 3.2 Headless execution (offline runtime)

The recommended command is:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup_runtime.ps1
```

It copies `R` and `Modules` from local JASP into `~/.workbuddy/jasp-bridge/runtime`, builds a deduplicated flattened library, and fills in `jaspTools` plus module entry points. **No GitHub access and no separate R install are required.**

If you already have R and `jaspTools`, you can also prepare them yourself:

```r
install.packages("remotes")
remotes::install_github("jasp-stats/jaspTools")
jaspTools::setupJaspTools()
```

Then set `RSCRIPT` and `JASP_RUNTIME`, or specify them explicitly in `mcp.json`.

> The persistent worker needs to load `jaspTools` on first start, usually 5–10 seconds; later analyses take about 0.1–6 seconds. A cold start can be slower. Descriptives turn Shapiro-Wilk and the matrix scatter plot off by default; with many items, those two options can take several minutes, so turn them on only when you need them.

### 3.3 JASP (CLI report mode)

The plugin automatically detects two install types:

- **Traditional install:** `C:\Program Files\JASP\JASP.exe`
- **Microsoft Store install:** `WindowsApps\...\JASPDesktop.exe`, found via `Get-AppxPackage`

You can also set the path yourself:

```bat
set JASP_PATH=C:\Program Files\JASP\JASP.exe
:: or the Store build
set JASP_PATH=C:\Program Files\WindowsApps\45842JASP.JASP_0.99.10.0_x64__wz6q9dg667qsj\JASPDesktop.exe
```

`jasp_run_template` uses the JASP 0.99.x `--report` mode:

```bat
JASPDesktop.exe <template.jasp> --report <output directory> --logToFile --timeOut=5
```

This produces `report.pdf`, `dashboard/index.html`, and `dashboard/results.json`. Note that:

- In 0.99.10, `--help` **does not** list `--inputDataDir` / `--outputPdf`, so the CLI cannot swap in new data directly; the template uses its own embedded data.
- Combining `--hide` with `--noSandbox` in that version can crash JASP, so `--hide` is not passed by default. Do not use `--hide` on Windows.

### 3.4 Connect to WorkBuddy

Copy `mcp.json.example` to:

- User-level: `~/.workbuddy/mcp.json`
- Project-level: `<project directory>/.workbuddy/mcp.json`

Then edit it to use real paths:

```json
{
  "mcpServers": {
    "jasp-bridge": {
      "command": "node",
      "args": ["C:/path/to/jasp-bridge/src/server.js"],
      "env": {
        "JASP_BRIDGE_HOME": "C:/Users/<you>/.workbuddy/jasp-bridge",
        "JASP_RUNTIME": "C:/Users/<you>/.workbuddy/jasp-bridge/runtime",
        "JASP_BRIDGE_TIMEOUT_MS": "300000"
      }
    }
  }
}
```

If you omit `JASP_PATH`, the plugin automatically detects traditional and Store installs. Save the file, restart WorkBuddy, and wait until the MCP server list shows a green status. After that, saying “show me descriptives for this dataset” is enough to start.

---

## 4. Tool list

| Tool | Purpose |
| --- | --- |
| `jasp_status` | Environment self-check; returns available backends |
| `jasp_load_data` | Load CSV/TSV/JSON/Excel (`.xlsx`/`.xls`)/SPSS (`.sav`) and create a session |
| `jasp_ingest_data` | Build a dataset from content pasted in the chat |
| `jasp_describe_data` | Variable dictionary, missing values, levels, and descriptives |
| `jasp_list_methods` | List packaged methods and variable roles |
| `jasp_plan_analysis` | Build a confirmable analysis plan from the loaded data (may include method suggestions, items, and factor structure; does not run) |
| `jasp_confirm_plan` | Confirm a plan |
| `jasp_update_plan` | Incrementally change variables, methods, or options |
| `jasp_run` | Submit the run and return a `run_id` |
| `jasp_run_status` | Poll status and the log tail |
| `jasp_get_results` | Fetch Markdown/JSON results and JASP-generated plots |
| `jasp_export` | Export the request, template, R script, Markdown, result CSVs, or a JASP reproduction bundle |
| `jasp_progress` | Read the current project progress snapshot (stage, completed work, next steps, todos, analysis inventory) |
| `jasp_check_update` | Read the update manifest and compare versions; does not download |
| `jasp_download_update` | Download the update zip, verify SHA256, extract it, and return an install command |
| `jasp_run_template` | Run a `.jasp` template with JASP `--report` to produce PDF/HTML |

### Currently supported: 22 analysis types

| Method | JASP analysis | Status |
| --- | --- | --- |
| `descriptives` | `Descriptives` | stable |
| `reliability` | `reliabilityUnidimensionalFrequentist` | stable |
| `correlation` | `Correlation` | stable |
| `ttest_independent` | `TTestIndependentSamples` | stable |
| `paired_ttest` | `TTestPairedSamples` | beta (newly packaged) |
| `ancova` | `Ancova` | beta (newly packaged) |
| `anova` | `Anova` | beta (includes post hoc tests, simple effects, and preset/custom contrasts) |
| `rm_anova` | `AnovaRepeatedMeasures` | empirically verified (wide format; a single within-subjects factor plus optional between-subjects factors) |
| `process` | `ClassicProcess` | empirically verified (Model 1 / 4 / 6 / 7 / 8 / 14 / 15; FIML available) |
| `efa` | `exploratoryFactorAnalysis` | empirically verified (at least 3 observed variables; KMO/Bartlett, loadings, scree plot) |
| `pca` | `principalComponentAnalysis` | empirically verified (at least 3 variables; eigenvalues, scree plot, component loadings) |
| `cfa` | `confirmatoryFactorAnalysis` | empirically verified (if no factor structure is given, a suggestion is offered first and the analysis runs only after confirmation) |
| `sem` | `SEM` | empirically verified (if no syntax is given, a suggested measurement model can be offered first and the analysis runs only after confirmation) |
| `plssem` | `PLSSEM` | empirically verified (requires PLS composite-measurement syntax + bootstrap CIs) |
| `mimic` | `MIMIC` | empirically verified (at least 3 indicators; predictors must be continuous or dichotomous) |
| `measurement_invariance` | `confirmatoryFactorAnalysis` | empirically verified (multi-group CFA) |
| `meta_analysis` | `ClassicalMetaAnalysis` | empirically verified |
| `funnel_plot` | `FunnelPlot` | empirically verified |
| `power` | `Power` | empirically verified (jaspPower; data optional) |
| `latent_growth` | `LatentGrowthCurve` | empirically verified (at least 3 continuous repeated-measures variables) |
| `mixed_lmm` | `MixedModelsLMM` | empirically verified (random intercept; optional random slopes) |
| `mixed_glmm` | `MixedModelsGLMM` | empirically verified (binomial / Poisson / Gaussian families) |
| `mixed_blmm` | `MixedModelsBLMM` | empirically verified (rstanarm; say “Bayesian linear mixed model”) |
| `mixed_bglmm` | `MixedModelsBGLMM` | empirically verified (Bernoulli / Poisson / Gaussian and similar families) |
| `process_bayesian` | `BayesianProcess` | empirically verified (the same Hayes models; say “Bayesian mediation/moderation”) |
| `regression` | `RegressionLinear` | beta (complex model terms may need to be fixed in the GUI) |

---

## 5. Typical conversation flow

```text
You: I have a performance dataset. Please look at how satisfaction, age, and tenure affect performance, and compare gender differences.

WorkBuddy → jasp_load_data(path)
Plugin: Loaded 8 rows × 7 columns; session_id = s_xxx
          ↓
WorkBuddy → jasp_plan_analysis("descriptives + regression + gender differences")
Plugin: Plan p_xxx: descriptives → correlation → regression → independent-samples t-test
      Variable mapping: dependent=perf, covariates=[age,sat1], group=gender
      Needs confirmation: should reliability be run first on satisfaction items sat1–sat3?
          ↓
You: Run reliability first, then continue.
          ↓
WorkBuddy → jasp_update_plan(patch) → jasp_confirm_plan
WorkBuddy → jasp_run → jasp_run_status → jasp_get_results
Plugin: Markdown tables + APA-style hints + artifact paths
          ↓
You: How should I write up the collinearity in the discussion?
WorkBuddy: Explains from the same session results; does not rerun the analysis.
```

---

## 6. Progress API (so another assistant can take over)

The project exposes a read-only HTTP port with the current progress, so another bot (Grok Bot or another IDE session) can pick up the work from a single fetch:

```powershell
npm run progress                      # default 127.0.0.1:8787
npm run progress -- --host 0.0.0.0    # allow LAN access
npm run progress -- --port 9000
```

| Endpoint | Contents |
| --- | --- |
| `GET /progress.json` | Machine-readable snapshot: stage, completed work, next steps, known issues, todos, the 22-analysis inventory, recently changed files, session records, and install-copy drift |
| `GET /progress.md` | The same content as a Markdown brief (including a prompt for continuing in another bot) |
| `GET /handoff.md` `/readme.md` `/guide.md` `/changelog.md` | The raw documents |
| `GET /analyses.json` | Keywords, JASP analysis names, and variable roles for each analysis |
| `GET /files?days=7` | Recently changed files and timestamps |
| `GET /tests?run=1` | Run `npm run smoke` on the spot and return pass/fail counts |
| `GET /sessions` | Sessions and runs recorded by the plugin |
| `POST /todos` | Write a todo item (`{"content":"...","status":"pending"}`) |

The MCP side also exposes a matching tool, `jasp_progress` (`format=markdown|json`). Both paths read the same `PROGRESS.json` plus the current repository state.

---

## 7. About `.jasp` files

A `.jasp` file is **not ordinary JSON; it is a ZIP archive**. Inside it you will find:

- `internal.sqlite`: data and column metadata
- `analyses.json`: the analysis registry
- `resources/N/jaspResults.json`: results for each analysis

`jasp_export(format=jasp)` writes a real `.jasp` file: it stores the analysis options, and when a matching successful run exists it also writes viewer results (`status=complete`) and the official internal `jaspResults`. You can open the file in JASP and Refresh. If there is no matching run result, only the data and options are written.

The plugin still also writes reproducible artifacts (`request.json`, `run_analysis.R`, result CSVs) and a JASP reproduction bundle (a zip). For an existing `.jasp` template, `jasp_run_template` uses `--report` to export PDF/HTML. Note that `--report` in 0.99.x **exports the analyses already stored in the template**; it does not recompute them on new data. With the current CLI, `--inputDataDir` is not available. To recompute with new data, use headless R + `jaspTools`, or swap the data in the JASP GUI and save a new file.

---

## 8. Known limitations

- Supported data files are `.csv`, `.tsv`, `.json`, Excel (`.xlsx` / `.xls` / `.xlsm`), and SPSS (`.sav`). Multi-sheet Excel workbooks default to the first sheet; you can pass a sheet name or a 1-based index with the `sheet` argument of `jasp_load_data`. `.sav` files keep variable labels, value labels, and measure types (`types` can still override them manually). Password-protected or encrypted workbooks cannot be read; remove the password first. Macros (`.xlsm`) are read as cell data only and are not executed. Very old or object-heavy legacy `.xls` workbooks may be incompatible. Internally, the plugin still writes a CSV snapshot before handing the data to JASP.
- Type inference no longer relies only on the number of unique values: means/totals with decimals are treated as `scale`, 1–5 / 1–7 items remain `ordinal`, and integer columns whose range is clearly not a scale item (such as age) are treated as `scale`. If a type still needs correction, override it with the `types` argument.
- P0 parses result tables only, not plots; plots can be exported as HTML/PDF with `jasp_run_template`.
- Repeated-measures ANOVA currently packages **a single within-subjects factor** (multiple levels as multiple columns) and can add 1–2 between-subjects factors. Multifactor within-subjects designs (for example 2×3) require exporting the request and extending the factor definition by hand.
- `rm_anova` does not yet support custom contrasts or marginal means; do those in the JASP GUI when needed.
- Process supports Model 1 / 4 / 6 / 7 / 8 / 14 / 15. Dual moderation and parallel multiple mediation are not packaged yet. FIML is available when the conversation mentions missing data or FIML; otherwise the default is listwise. Mediation defaults to 1,000 bootstrap samples and usually takes about 30–90 seconds.
- Simple effects support one moderator, and a second moderator can be added (three-factor designs). The data must be balanced; JASP cannot estimate empty cells. Contrasts support preset types (Helmert / polynomial / repeated / difference / deviation / simple) and arbitrary coefficient matrices passed through `options.contrasts` + `options.customContrasts`.
- EFA/PCA need at least 3 observed variables. If you only say “run EFA / CFA / SEM” without specifying items or factors, the plugin suggests a plan from column names, prefixes, and types (clearly marked as a suggestion; it runs only after confirmation). You can still pass `options.factors` / `options.models` explicitly. Suggestions are not treated as confirmed fact, and nothing starts before confirmation.
- Mixed models support LMM, GLMM (binomial / Poisson / Gaussian and similar families), Bayesian versions (MixedModelsBLMM / MixedModelsBGLMM), and Bayesian Process. The grouping factor must be an ID column with multiple observations per group. Bayesian analyses default to MCMC with 3 chains, 500 burn-in iterations, and 1,000 samples, which may take several minutes.
- Complex options for `anova` / `rm_anova` / `regression` (`modelTerms`, `postHoc`) can differ in structure across JASP versions. If a run reports that an option does not exist, check the keys in the JASP GUI as prompted and lock down a template.
- `jaspTools` is a development/testing toolchain; internal functions such as `resultsTables` may change across versions. The scripts include a fallback walker.
- Descriptives turn `shapiroWilkTest` and `matrixPlot` off by default, matching official JASP. They still run if a user or plan turns them on explicitly, or if the conversation clearly asks for a normality test or a matrix scatter plot. If there are 15 or more analysis variables and these options remain on, the plan warns that the run may be slow, but it will not cancel an explicit request. With many variables, run subscales separately.
- Each `jasp_run` executes one analysis. For multiple analyses, create multiple plans and run them in sequence (WorkBuddy can orchestrate this).
- **The R bundled with Store JASP lives under `WindowsApps` and is restricted by ACLs, so it cannot be used directly as `Rscript`.** `setup_runtime.ps1` copies it to `~/.workbuddy/jasp-bridge/runtime` first. If the copy fails, you can use a standalone R instead.
- `--report` in Store 0.99.10 does not support replacing the data directory; the `data_dir` argument of `jasp_run_template` is kept only for compatibility.

---

## 9. Troubleshooting

| Symptom | What to do |
| --- | --- |
| `JASP: 未找到` (JASP not found) | Set `JASP_PATH`, or put an absolute path in WorkBuddy’s MCP environment variables |
| Store JASP is installed but not detected | Run `npm run status`. The plugin looks for `JASPDesktop.exe` via `Get-AppxPackage`; you can also set `JASP_PATH` manually |
| `jaspTools: 未安装` (not installed) | Follow section 3.2 to install a **standalone R**. The R bundled with Store JASP cannot be called from outside |
| `jasp_run` returns dry-run | This is the normal fallback when R is not ready. Install the runtime and rerun |
| Descriptives are very slow | Shapiro-Wilk and the matrix scatter plot are off by default. If you turned them on and there are 15 or more variables, the plan warns that the run may be slow; turn them off or run subscales separately |
| “Option does not exist” | Use `jasp_export(format=request)` to inspect the actual request and check the key names in the JASP GUI; or list default keys with `jaspTools::analysisOptions("analysis name")` |
| Unusual Chinese variable names | Make sure the CSV is UTF-8; JASP column names are case-sensitive |
| Template report has no output | Check `report.complete`/`report.pdf`. Do not pass `--hide` and `--noSandbox` together, and do not use `--hide` on Windows. You can also run `JASPDesktop.exe --help` once by hand |

---

## 10. Roadmap

- **Current (0.3.6):** Even when you only have a dataset and the experimental design is still unclear, the plugin first provides descriptives and confirmable candidate methods. This release also fixes an illegal regular-expression issue for correlation and regression on Windows, a bug that misclassified one-row-per-person wide tables as long format, and `[object Object]` values in descriptives tables. There are still 22 analysis types and 16 MCP tools; this is not a new methods pack. 0.3.4 already improved recognition of experimental descriptions and data columns (design language such as within- / between-subjects, colloquial aliases for column names, and confirmable suggestions when no method is named). Scale totals are suggestions only and are not computed automatically; multifactor within-subjects designs still cannot be run. 0.3.3 already restores encoded column names in generated `.jasp` result tables to the original variable names, and writes variable titles and value labels. 0.3.2 already turned Shapiro-Wilk and the matrix scatter plot off by default in descriptives. 0.3.1 already added direct Excel and SPSS loading. The host should display the tables, plots, and `.jasp` files returned by the plugin, and should not compute the statistics itself.
- **Next (still not done):** more APA-like tables, and more reliable opening of `.jasp` files. If a plot already rendered as a PNG still shows encoded names, Refresh it in JASP. Also a more complete missing-data strategy (FIML).

---

## 11. Development

```bash
npm run status   # environment probe
npm run smoke    # unit + MCP protocol + end-to-end (dry-run)
npm start        # start the MCP server over stdio (usually launched by WorkBuddy)
```

---

## 12. Open-source distribution and access from mainland China

### 12.1 Release formats

**A. Portable zip (recommended for most users, option B)**

```powershell
.\build-release.ps1 -Version 0.3.6 -IncludeNode
```

This produces:

```text
dist/jasp-bridge-0.3.6-portable.zip
```

The official 0.3.6 portable package is about 41 MB and includes `node_modules`, `src`, `scripts`, documentation, examples, and Windows `node.exe`. It does **not** include the roughly 1.7 GB JASP runtime. The runtime is copied from the user’s local JASP at install time. Without `-IncludeNode`, the zip is about 5.5 MB, and installation then depends on Node already present on the system or in WorkBuddy.

**B. npm package (for developers; not published yet)**

If an npm package is published later, installation would look like `npm install -g @yourscope/jasp-bridge`. For now, use the portable zip or a development directory.

**C. Public download URLs**

- Repository: https://github.com/nanple/jasp-bridge
- Portable package: https://github.com/nanple/jasp-bridge/releases/download/v0.3.6/jasp-bridge-0.3.6-portable.zip
- Update manifest `latest.json`: https://github.com/nanple/jasp-bridge/releases/latest/download/latest.json

### 12.2 Options for slower GitHub access from mainland China

| Dependency | Approach |
| --- | --- |
| Source / Releases | The official repository and Releases are on GitHub: https://github.com/nanple/jasp-bridge . If access is slow, you can use a mirror or object storage of your own |
| npm dependencies | `registry.npmmirror.com`; the portable zip already vendors `node_modules` |
| R packages | Tsinghua CRAN: `https://mirrors.tuna.tsinghua.edu.cn/CRAN/` |
| `jaspTools` | Prefer `setup_runtime.ps1`, which builds from local JASP and needs no GitHub access. A fallback is a Gitee mirror plus `remotes::install_git()` |
| JASP installer | Microsoft Store, or an object-storage mirror |
| Single-file acceleration | jsDelivr or ghproxy-style proxies are fallbacks only; do not hard-code a single address |

The core rule: **everyday analyses do not contact GitHub after installation.** `setup_runtime.ps1` only copies local files, and `worker.R` only reads the local runtime.

### 12.3 Release checklist

- `npm run smoke` is all green;
- `setup_runtime.ps1` can be rerun in a clean user directory;
- `install.ps1` correctly merges an existing `mcp.json` (it makes a backup first);
- `build-release.ps1` produces a zip and a SHA256;
- README / `latest.json` contain the real GitHub download URL and SHA256;
- Do not put `runtime/`, `sessions/`, `.test-home/`, or `tmp_*` into the repository or the zip.

---

## 13. Plugin updates

The current flow is **check + download + SHA256 verification + manual confirmation before install**. Running code is never replaced silently.

### 13.1 Configure the update source

Add the manifest URL to the `env` block in `mcp.json`. The official URL is:

```json
{
  "JASP_BRIDGE_UPDATE_URL": "https://github.com/nanple/jasp-bridge/releases/latest/download/latest.json"
}
```

The `latest.json` format is documented in `latest.json.example`:

```json
{
  "version": "0.3.6",
  "url": "https://.../jasp-bridge-0.3.6-portable.zip",
  "sha256": "<64-digit hex>",
  "notes": "release notes",
  "runtime_required": false,
  "min_plugin_version": "0.2.0"
}
```

### 13.2 Check from WorkBuddy

```text
Check for plugin updates
```

The corresponding tool, `jasp_check_update`, only reads the manifest and compares versions; it does not download.

After you confirm that a new version is available:

```text
Download the update
```

The corresponding tool, `jasp_download_update`, will:

1. Download the zip into `updates/<version>/`;
2. Verify the SHA256;
3. Extract it and confirm that `src/server.js` is present;
4. Return an `update.ps1` install command.

### 13.3 Install the update

Close WorkBuddy first, then run the returned command, for example:

```powershell
powershell -ExecutionPolicy Bypass -File "$HOME\.workbuddy\jasp-bridge\update.ps1" `
  -PackageDir "$HOME\.workbuddy\jasp-bridge\updates\0.3.6\package" `
  -InstallDir "$HOME\.workbuddy\jasp-bridge"
```

`update.ps1` will:

- Back up the current `src`, `scripts`, `package.json`, and related files;
- Replace the plugin code;
- **Keep** `runtime/`, `sessions/`, `updates/`, and `mcp.json`;
- Roll back automatically on failure;
- Prompt you to restart WorkBuddy after success.

Common parameters:

```powershell
-SkipNode     # skip replacing node.exe if it is in use
-SkipStatus   # skip the post-install self-check (not recommended)
-Force        # run even if WorkBuddy is still open (may fail because of file locks)
```

If `latest.json` has `runtime_required: true`, also run this after installation:

```powershell
.\scripts\setup_runtime.ps1 -Force
```

### 13.4 Publishing a new version

1. Change the `version` in `package.json` (`PLUGIN_VERSION` follows automatically);
2. Update `CHANGELOG.md`;
3. Run `build-release.ps1`;
4. Compute the zip SHA256;
5. Upload the zip and update the `version`, `url`, and `sha256` in `latest.json`;
6. Ask the user to call `jasp_check_update`.
