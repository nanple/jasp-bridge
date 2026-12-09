# JASP Plugin based on the MCP Protocol: User Guide

[English](GUIDE.md) | [中文](GUIDE.zh-CN.md)

Version: 0.3.6 (2026-11-28)  
For: an MCP host + local JASP (64-bit Windows 10/11). WorkBuddy is one supported host.

> Visual walkthrough: open `docs/visual-guide.html` in a browser, or read `docs/visual-guide.pdf` directly.
>
> **If you use WorkBuddy, it actually loads the local install directory** `%USERPROFILE%\.workbuddy\jasp-bridge`, not the `JASP-Bridge` folder on the desktop. The desktop copy is documentation and the portable installer; updating only the desktop files does not automatically update the running plugin.

---

## 1. What this is

The JASP plugin based on the MCP protocol (repository and package name: `jasp-bridge`) is a local MCP plugin that connects agent platforms to local JASP. It turns natural-language requests into a statistical plan, runs the analysis with the **R engine bundled in local JASP**, and returns the result tables to the conversation. Any MCP host that can start this local stdio server on a machine with the data and JASP can use it. It is not WorkBuddy-only, and it is not a remote HTTPS MCP service.

It does not embed the JASP GUI in the chat host, and it does not reimplement statistics in Python. Ordinary analyses do not open a JASP window; the JASP desktop app is launched only when you “export a report from an existing `.jasp` template.” The plugin is in charge of the analysis: it reads the data, offers a confirmable plan, and only after you confirm does JASP produce tables, plots, and `.jasp` files. The host only forwards and displays results. It should not compute the statistics itself or fall back to a side analysis in Python.

In one sentence:

> You describe the research question, the plugin plans and calls, and JASP produces the numbers.

---

## 2. Who it is for

- Researchers in psychology, education, sociology, management, and related fields who need quantitative analyses;
- People who do not want to learn R, and do not want to click through JASP menus every time;
- People who want a traceable, reproducible analysis process;
- People whose data cannot be uploaded to the cloud.

It is not a good fit if you:

- Need interactive exploration in the JASP GUI;
- Need an analysis that JASP has not packaged here (for example, a custom Stan model beyond the Bayesian generalized mixed models), or you only want to point and click in the GUI;
- Need a password-protected Excel workbook, or must preserve macro logic rather than just cell values.

---

## 3. A 30-second compatibility check

| Requirement | Needed |
| --- | --- |
| Operating system | 64-bit Windows 10/11 |
| MCP host | An MCP-capable chat app that can start this local stdio server (WorkBuddy is one example) |
| JASP | Installed (Microsoft Store or the official desktop build) |
| Data formats | CSV / TSV / JSON / Excel (`.xlsx` `.xls`) / SPSS (`.sav`) |
| Separate R install? | No; the install script copies R from local JASP |
| GitHub account? | No; install and analysis both run locally |
| Network? | Needed to download the installer; not needed to run analyses |

---

## 4. Installation

### 4.1 Easiest path if you use WorkBuddy: send the installer to the chat

If your WorkBuddy build can run local commands or file operations, drag `jasp-bridge-0.3.6-portable.zip` into the chat and send:

```text
This is the jasp-bridge installer I downloaded. Please:
1. Unzip it to a suitable location;
2. Check whether JASP is installed on this computer;
3. If it is installed, run install.ps1 from the package to finish setup;
4. After installation, tell me how to verify it.
Do not overwrite an existing runtime or sessions folder.
```

WorkBuddy may ask where to save files or for permission to run PowerShell; allow those prompts.

After installation, say:

```text
Check JASP status
```

If the current WorkBuddy build cannot run local commands, it will fall back to the manual three-step path below.

### 4.2 Manual three steps (no need to memorize paths)

1. Unzip the zip file;
2. Shift-right-click a blank area in the unzipped folder and choose “Open in Terminal” or “Open PowerShell window here”;
3. Run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

You do not need to `cd` to a fixed directory, and you do not need to edit paths inside the script.

If the system says scripts are disabled, use the same command above with `-ExecutionPolicy Bypass`.

After installation, restart the MCP host (for example WorkBuddy) and ask:

```text
Check JASP status
```

### 4.3 How to fill in paths (do not copy the examples literally)

Placeholders such as `<...>` in this guide must be replaced with your own paths. For example:

```text
Load <your-data-file.csv> and first show me the variables
```

Three ways to get a path:

1. In File Explorer, Shift-right-click the file and choose “Copy as path”;
2. In PowerShell, type `cd ` and then drag the folder into the window;
3. Drag the file into the host chat (for example WorkBuddy) and let it read the file.

If the path contains spaces, wrap it in straight quotes.

### 4.4 If JASP is not in a default location

Most users can skip this: the install script automatically looks for the Microsoft Store build and common desktop-install paths.

Only if automatic detection fails do you need to replace the placeholder below with your own JASP path:

```powershell
.\install.ps1 -JaspPath "<your JASP install directory>\JASPDesktop.exe"
```

Do not copy the drive letter from an example unless JASP is actually installed there.

### 4.5 Already installed, updating only the plugin

```powershell
.\install.ps1 -SkipRuntime
```

After installation, if you use WorkBuddy, it loads `%USERPROFILE%\.workbuddy\jasp-bridge`. Other MCP hosts can use the same directory, or point their MCP config at the actual install path. From then on, update that directory (or use `update.ps1`). Do not treat the desktop folder as the running copy.

### 4.6 What is and is not in the portable package

The official `jasp-bridge-0.3.6-portable.zip` is about 41 MB and includes the plugin code, `node_modules`, documentation, examples, and Windows `node.exe`. It does **not** include the roughly 1.7 GB JASP runtime (copied from local JASP by `install.ps1` at install time).

- Repository: https://github.com/nanple/jasp-bridge
- Portable package: https://github.com/nanple/jasp-bridge/releases/download/v0.3.6/jasp-bridge-0.3.6-portable.zip
- Update manifest: https://github.com/nanple/jasp-bridge/releases/latest/download/latest.json

---

## 5. Preparing your data

### 5.1 Basic requirements

- Save CSVs as UTF-8;
- Put variable names in the first row;
- Use one row per participant;
- Leave missing values blank or write `NA`;
- Prefer variable names made of English letters, digits, and underscores, and avoid spaces;
- Categorical variables may be text or numeric codes, but explain the meaning in the conversation.

Example:

```csv
id,gender,edu,age,sat1,sat2,sat3,sat4,sat5,sat_mean,perf
1,男,本科,30,4,5,4,4,5,4.4,90
2,女,硕士,28,5,4,5,4,5,4.6,88
```

The package includes three samples: `examples/demo.csv` (descriptives, regression, t-tests, ANOVA, Process, and similar analyses), `examples/factor-demo.csv` (two-factor items, suitable for EFA/PCA/CFA), and `examples/mixed-demo.csv` (12 participants × 4 time points, suitable for mixed models).

### 5.2 Scale items and totals

P0 **does not compute scale totals automatically**. If you want a regression, compute `sat_mean` or `sat_total` first in Excel, SPSS, or JASP, then put that column in the CSV.

Reliability can use the raw items `sat1`–`sat5` directly.

### 5.3 Reverse-scored items

If the scale has reverse-scored items, say so clearly in the plan, for example:

```text
sat3 is reverse-scored; please reverse it for the reliability analysis
```

The plugin will use `reverseScaledItems` in the reliability analysis. If it is not recognized automatically, patch the plan.

### 5.4 Grouping variables

A t-test accepts a grouping variable with **exactly 2 levels**. Use ANOVA for 3 or more groups.

If `gender` is coded as 1/2, explain that in the conversation:

```text
For gender, 1 means male and 2 means female
```

---

## 6. What you can do now

| Analysis | What you get | Notes |
| --- | --- | --- |
| Descriptives | N, missing, mean, SD, median, quartiles, skewness, kurtosis; Shapiro-Wilk and the matrix scatter plot are off by default | Grouped descriptives are supported. When you need them, say “check normality” or “draw a matrix scatter plot,” or turn the options on. If there are 15 or more variables and these two options remain on, the plan warns that the run may be slow, but it will not cancel an explicit request |
| Reliability | Cronbach's α, McDonald's ω, α if item deleted, item-total correlations, item means/SDs | Reverse-scored items are supported |
| Correlation | Pearson / Spearman / Kendall, r, p, N | Pearson is the default |
| Independent-samples t-test | Student t, Welch t, Levene, mean difference, 95% CI, Cohen's d | Two groups only |
| Paired-samples t-test | Mean difference, t, p, Cohen's dz, normality of differences | Two paired variables are required |
| ANCOVA | Adjusted means, F, p, partial eta², Levene, independence of the factor and covariates | Newly packaged; marked beta |
| One-way ANOVA | Main-effect F, df, p, effect size, Levene, post hoc tests | Tukey is added automatically when there are more than 2 levels; you can ask for Holm/Bonferroni/Scheffé/Šidák |
| Two-way ANOVA + simple effects | Interaction F, plus simple-effect F and partial eta² (with CI) at each level of the moderator | Variable roles: `simpleEffectFactor` + `simpleEffectModerator` |
| Contrasts | Helmert / polynomial / repeated / difference / deviation / simple contrast tables; a custom coefficient matrix can be passed | See the custom syntax below |
| Repeated-measures ANOVA | Mauchly's test of sphericity, GG correction, within- and between-subjects effects, partial eta², post hoc tests | Wide format; a single within-subjects factor plus optional between-subjects factors; Holm is the default |
| Process mediation/moderation | a/b/c′ paths, indirect effect + bootstrap CI, total effect, R², simple slopes, index of moderated mediation, path diagram | Model 1 / 4 / 6 / 7 / 8 / 14 / 15; mention “missing/FIML” in the chat to use FIML |
| Bayesian Process | Posterior estimates, credible intervals, R̂, effective sample size | The same Hayes models; say “Bayesian mediation” or “Bayesian moderation.” MCMC can be slow |
| Exploratory factor analysis | KMO, Bartlett, eigenvalues, scree plot, loadings, factor correlations, goodness of fit | At least 3 observed variables; if items are not specified, a suggestion is offered first and the analysis runs only after confirmation |
| Principal component analysis | Eigenvalues, scree plot, component loadings, cumulative variance explained | At least 3 variables; you can specify how many components to keep |
| Confirmatory factor analysis | χ², CFI/TLI/RMSEA/SRMR, loadings, composite reliability, path diagram | If no factor structure is given, a suggestion is offered from item prefixes and the analysis runs only after confirmation; you can also pass `options.factors` explicitly |
| Structural equation modeling | Fit indices, path coefficients, R², path diagram | If no syntax is given, a suggested measurement model can be offered first and the analysis runs only after confirmation; you can also pass `options.models` explicitly |
| PLS-SEM | Path coefficients + bootstrap CI, composite reliability, AVE, HTMT | `->` composite-measurement syntax is required |
| MIMIC models | Fit indices, path coefficients | At least 3 indicators; predictors must be continuous or dichotomous |
| Latent growth curve | Intercept/slope (optional quadratic/cubic) and fit indices | At least 3 continuous repeated-measures variables |
| Linear mixed models | Fixed effects, random-effect variances, fit statistics, sample size | Random intercept; random slopes can be added |
| Generalized linear mixed models | Fixed and random effects for binomial / Poisson / Gaussian and similar families | Code the dependent variable as 0/1 or counts first |
| Bayesian linear mixed models | Posterior estimates, credible intervals, R̂ | Say “Bayesian linear mixed model”; MCMC can be slow |
| Bayesian generalized linear mixed models | Posterior estimates, credible intervals, R̂ | Say “Bayesian generalized/binomial mixed”; Bernoulli, Poisson, Gaussian, and similar families are supported |
| Linear regression | R², F, coefficients, β, 95% CI, VIF | Enter method by default; marked beta |
| Plots | PNG/SVG generated by JASP; the descriptives matrix plot must be turned on explicitly | Complex interactive plots may need to be exported as PDF/HTML |
| Template reports | An existing `.jasp` file → `report.pdf` + an HTML dashboard | Does not replace the data inside the template |
| `.jasp` export | An archive you can open in JASP, with analysis options and any results already produced | `jasp_export(format=jasp)`; you can Refresh after opening |
| Artifact export | `request.json`, `data.csv`, `run_analysis.R`, `result.json`, Markdown, result CSVs, `plots/` | Reproducible |

---

## 7. What it cannot do yet, and usage notes

- Multi-sheet Excel workbooks default to the first sheet; to use another sheet, specify `sheet` at load time (a sheet name or a 1-based index). Password-protected workbooks must have the password removed first. `.xlsm` files are read as cell data only; macros are not executed;
- Scale totals are not computed automatically, and automatic detection of reverse-scored items is not guaranteed to be 100%. Items with similar prefixes may prompt “these look like they belong to the same scale; should a total or mean be computed first?” That is only a suggestion; nothing is computed or reverse-scored automatically before confirmation;
- Multifactor within-subjects designs (for example a fully within-subjects 2×3) cannot be run. Repeated measures currently support a single within-subjects factor, with 1–2 between-subjects factors stacked on top;
- The method advisor checks the dependent variable, experimental design (“within-subjects,” “within-participants,” and “repeated measures” are treated as the same family), and demographic variables against the loaded table. Colloquial names such as “reaction time,” “accuracy,” and “education” can be matched to columns like `rt`, `acc`, and `education`; if the match is unclear, the plugin asks rather than silently choosing. If you only describe the experimental situation and do not name a method, it still offers confirmable suggestions, with reasons, alternatives, and warnings when the description does not match the table. If you only say “please analyze this,” or that you do not yet know the experimental design, then as long as a dataset is already loaded the plugin first provides descriptives from the table and lists a few plausible candidate methods (for example, repeated measures for a wide within-subjects table, a t-test or ANOVA for a between-subjects table, and mixed models as a possibility for long format). The wording stays conservative (“the table looks like…”). Everything still needs confirmation before it runs; the plugin will not automatically reshape the data or start a run. This is not a new methods pack; it is still the existing 22 analysis types;
- Factor analysis / SEM: EFA/PCA need at least 3 observed variables. If you only say “run EFA / CFA / SEM” and do not specify items or factors, the plugin suggests a plan from column names, prefixes, and types, marks it as a suggestion, and runs it only after confirmation. You can also keep providing `options.factors` or `options.models` explicitly. Suggestions are not treated as confirmed fact, and nothing starts automatically;
- Simple effects support one moderator, and a second moderator can be added (three-factor designs). The data must be balanced; JASP cannot estimate empty cells;
- Process supports Model 1 / 4 / 6 / 7 / 8 / 14 / 15 (including mediated moderation / moderated mediation). Dual moderation, parallel multiple mediation, and similar models are not packaged yet. FIML is available when the conversation mentions missing data or FIML; otherwise the default is listwise;
- Bayesian Process and Bayesian linear/generalized mixed models are packaged, but MCMC defaults to 3 chains, 500 burn-in iterations, and 1,000 samples, which may take several minutes. Custom Stan models still cannot be run;
- Complex interactive plots (for example some SEM path diagrams) cannot be returned directly as images; export them as PDF/HTML, or export them from the JASP GUI when needed;
- `jasp_export(format=jasp)` can write a real `.jasp` file (results are written when a successful run exists). If there is no matching run result, only the data and options are written;
- Unmet assumptions are not fixed automatically; the plugin only warns or asks follow-up questions;
- Paired t, ANCOVA, ANOVA, and linear regression are currently marked beta. For a high-stakes paper, compare the output with the JASP GUI;
- If descriptives treat items as ordinal, JASP will not output means and standard deviations. Since 0.3.0, scale means with decimals are inferred as continuous (`scale`). If the type is still wrong, override it with `types` and rerun.
- Descriptives turn Shapiro-Wilk and the matrix scatter plot off by default (matching official JASP). With many items, those two options become noticeably slower. When you need them, say “check normality” or “draw a matrix scatter plot,” or turn on `shapiroWilkTest` / `matrixPlot` in the options. If there are 15 or more variables and these options remain on, the plan warns that the run may be slow, but it will not cancel an explicit request; with many variables, run subscales separately.

---

## 8. Twelve practical scenarios

### Scenario 1: Start with a data check

You can say:

```text
Load <your-data-file.csv> and first tell me each column’s type, missingness, and range.
```

You will get: sample size, variable types, missing counts, unique values, means/SDs, and categorical levels.

---

### Scenario 2: Scale reliability

```text
Run a reliability analysis on sat1 through sat5, and report Cronbach's α, McDonald's ω, and α if item deleted.
```

You will get: α, ω, item statistics, and how α changes if an item is deleted.

---

### Scenario 3: Gender differences

```text
Compare men and women on perf, first check variance homogeneity, and report Cohen's d.
```

You will get: group descriptives, Levene, Student/Welch t, the mean difference, 95% CI, and d.

---

### Scenario 4: Multi-group differences and repeated measures

Between-subjects design:

```text
Compare perf across education levels (edu) with a one-way ANOVA, and use Tukey for post hoc tests.
```

You will get: the ANOVA main table, Levene, descriptives, and pairwise post hoc tests (mean difference, 95% CI, t, adjusted p, Cohen's d).

After a significant interaction, request simple effects or special contrasts:

```text
Compare the simple effects of education on perf at each level of gender, using Helmert contrasts
```

You will get: the interaction, simple-effect F and partial eta² (with CI) within each gender level, and a Helmert contrast table. The variable roles are `simpleEffectFactor` (the factor being tested) and `simpleEffectModerator` (the grouping factor).

Custom coefficient contrasts (advanced; `options` of `jasp_plan_analysis`):

```json
{
  "contrasts": [{ "variable": "edu", "contrast": "custom" }],
  "customContrasts": [
    { "value": ["edu"], "values": [{ "isContrast": true, "values": [2, -1, -1] }] }
  ]
}
```

Coefficient order follows the level order of the variable in the data (in this example: undergraduate, doctorate, master’s). `[2, -1, -1]` means “undergraduate versus the average of master’s and doctorate.”

Repeated-measures design (wide format, one column per time point):

```text
Run a repeated-measures ANOVA on sat1 through sat5, and use Holm for post hoc tests.
```

You will get: Mauchly's test of sphericity, the Greenhouse-Geisser correction, within-subjects effects, partial eta², and pairwise comparisons across time points. If the data also contain a grouping variable, add “group by gender” for a mixed design.

---

### Scenario 5: Mediation and moderation (Process)

Simple mediation (Model 4):

```text
Test whether age affects perf through sat1, using 1,000 bootstrap samples.
```

You will get: a, b, and c′ paths, the indirect-effect point estimate and 95% bootstrap CI, the total effect, R², and a conceptual path diagram.

Moderation (Model 1):

```text
Test whether sat1 moderates the effect of age on perf, and report simple slopes.
```

You will get: the interaction, conditional effects at the 16th/50th/84th percentiles, R², and a path diagram. For chain mediation (Model 6), say “Model 6, with mediators sat1 and sat2.” For moderated mediation, say “Model 7/8/14/15.” For the Bayesian version, add “run Bayesian mediation” or “run Bayesian moderation.”

---

### Scenario 6: Correlation matrix

```text
Run a Pearson correlation matrix for age, sat_mean, mot_mean, and perf.
```

You will get: r, p, and N. To use Spearman, say “use Spearman.”

---

### Scenario 7: Multiple regression and collinearity

```text
Using perf as the dependent variable and age, sat_mean, and mot_mean as predictors, run a linear regression and report VIF.
```

You will get: the model summary, ANOVA, coefficient table, and VIF. The plugin warns when VIF > 10.

---

### Scenario 8: A complete mini-paper analysis chain

First prepare the `sat_mean` and `mot_mean` columns, then say:

```text
First run reliability on sat1-sat5; then predict perf from sat_mean, mot_mean, and age with a regression.
```

The plugin will create a reliability plan and a regression plan and run them in sequence. Each plan still covers one analysis. If you only describe the experimental situation and do not name a method, the plugin may also offer several related plans at once (for example, descriptives first, then repeated measures); confirm each one before it runs. You can also request several analyses in one message.

---

### Scenario 9: Export reproducible artifacts

```text
Export the regression plan we just used as request.json and an R script, and export the result tables as CSV.
```

You will get: `request.json`, `run_analysis.R`, a `data.csv` snapshot, and the execution command.

---

### Scenario 10: Produce a report from an existing `.jasp` template

```text
Use <your-template.jasp> to generate a PDF report, and write it to <your-output-directory>.
```

This is useful when the analysis workflow is fixed and you only need a new report. Note: `--report` in JASP 0.99.x uses the data embedded in the template and does not replace it with new data.

---

### Scenario 11: Follow up on results without rerunning

```text
What does this VIF mean? Is collinearity serious? How should I write it in the paper?
```

The plugin explains from the same session results and does not rerun the analysis.

---

### Scenario 12: Factor analysis, SEM, and mixed models

Exploring a factor structure. You can simply say “run an exploratory factor analysis.” If items have prefixes such as `sat1` / `anx1`, the plugin first suggests items and a number of factors, marks them as a suggestion, and waits for confirmation before running. You can also specify this yourself:

```text
Run an exploratory factor analysis on x1 through x8, extracting 2 factors
```

After confirmation and the run, you will get: KMO, Bartlett's test of sphericity, eigenvalues and a scree plot, the loading matrix, and factor correlations.

Confirmatory factor analysis: if no factor structure is given, the plugin also suggests one from item prefixes. To specify it yourself, write `options.factors` like this:

```json
{
  "factors": [
    { "name": "F1", "title": "Factor 1", "indicators": ["x1", "x2", "x3", "x4"] },
    { "name": "F2", "title": "Factor 2", "indicators": ["x5", "x6", "x7", "x8"] }
  ]
}
```

Structural equation modeling: if no syntax is given, the plugin can first offer a suggested measurement model. To specify lavaan syntax yourself, write `options.models` like this:

```json
{
  "models": [
    { "name": "Model 1", "syntax": "F1 =~ x1 + x2 + x3 + x4\nF2 =~ x5 + x6 + x7 + x8\nperf ~ F1 + F2" }
  ]
}
```

Multilevel data (multiple measurements per participant, with a participant ID column):

```text
Use score as the dependent variable, wave and condition as fixed effects, and a random intercept by subject
```

You will get: fixed-effect estimates, random effects (participant intercepts), AIC/BIC, and sample size. For a Bayesian or generalized model, say “Bayesian” or “generalized/binomial” clearly.

---

## 9. Let another assistant take over (progress API)

If you continue this project in another bot, you do not have to paste the whole repository. Start a read-only port and let the other assistant read it:

```powershell
npm run progress -- --host 0.0.0.0 --port 8787
```

Then ask the other side to fetch `http://<your LAN IP>:8787/progress.md` (human-readable brief) or `/progress.json` (machine-readable). That payload already includes:

- The current stage and version;
- The completed feature list and next steps;
- Known issues and pitfalls (so they are not repeated);
- The todo list, including in-progress items;
- The inventory of 22 analysis types and their variable roles (see the visual guide);
- Recently changed files;
- A ready-to-paste “takeover prompt.”

The port is read-only and cannot write analyses. To run tests, use `GET /tests?run=1`.

---

## 10. How to ask for the best results

| Practice | Example |
| --- | --- |
| Name the variables | “Use sat1-sat5,” not just “satisfaction” |
| Name the dependent variable | “perf is the dependent variable” |
| Explain group levels | “For gender, 1 = male, 2 = female” |
| Name the method | “Use Welch t,” “use Pearson,” “use enter-method regression” |
| Mention reverse-scored items | “sat3 is reverse-scored” |
| Mention missing-data handling | “Handle missing data listwise” |
| Confirm the plan first | If a variable mapping is wrong, say “change group to edu” |

---

## 11. Common pitfalls

| Symptom | Cause | What to do |
| --- | --- | --- |
| A variable cannot be found | Inconsistent spelling of the variable name | Run `jasp_describe_data` first and use the exact column names |
| The t-test requires 2 groups | The grouping variable has 3 or more levels | Switch to ANOVA |
| The regression has no `sat_mean` | P0 does not compute totals automatically | Prepare the column in the CSV first |
| α is very low | Reverse-scored items were not handled | Specify `reverseScaledItems` |
| VIF is very large | Predictors are highly correlated | Drop or combine variables, or switch to PCA/ridge (not packaged in P0) |
| Result tables are empty | Variable types or options do not match | Check the error from `jasp_run_status`, or export the request and inspect it |
| The first run is slow | The runtime is being copied or loaded | The first worker load is usually 5–10 seconds; a cold start takes longer |
| Descriptives are very slow | Shapiro-Wilk or the matrix scatter plot was turned on, and many variables were included at once | These two options are now off by default. If you turned them on explicitly and there are 15 or more variables, the plan warns that the run may be slow, but it will not cancel automatically. Turn them off, or run subscales separately |
| You want the second sheet of an Excel workbook | The first sheet is read by default | Specify `sheet` at load time as a sheet name or a 1-based index |
| Excel reports that the file is encrypted | The workbook has a password | Remove the password in Excel, then load the file |

---

## 12. Where results and files live

Default install directory:

```text
$HOME\.workbuddy\jasp-bridge
```

In PowerShell, `$HOME` automatically becomes the current user directory; you do not need to replace the username by hand.

Each analysis is saved under `sessions/<session_id>/runs/<run_id>/`:

```text
request.json      JASP engine request
data.csv          snapshot of the data for this run
run_analysis.R    one-shot execution script
result.json       raw results
status.json       run status
plots/            plots generated by JASP
```

### 12.1 Export result CSVs

In the conversation, say:

```text
Export the results we just got as CSV
```

The plugin writes each result table to its own CSV under:

```text
sessions/<session_id>/exports/<run_id>-csv/
```

The files have a UTF-8 BOM, so Chinese characters open correctly in Excel.  
Note: `data.csv` is a data snapshot, not the analysis results; result CSVs are under `exports/`.

MCP configuration (WorkBuddy example):

```text
$HOME\.workbuddy\mcp.json
```

---

## 13. Privacy and boundaries

- Data files and statistical results stay on this machine;
- The plugin does not upload data files;
- The host model will see the result tables returned by the tools (not the original data files); that part follows the host’s privacy policy (for WorkBuddy, WorkBuddy’s policy);
- All analyses run in the local JASP/R runtime;
- Tables pasted into the chat enter the session context; please de-identify sensitive data first.

---

## 14. Troubleshooting

| Symptom | What to do |
| --- | --- |
| `JASP: 未找到` (JASP not found) | Install JASP, or specify the path with `-JaspPath` |
| `JASP 运行时：❌` (runtime missing) | Rerun `install.ps1` (do not add `-SkipRuntime`) |
| `jaspTools：❌` | Build the runtime with the install script; do not assemble a system R by hand |
| `无头 R：❌` (headless R missing) | Check the runtime path from `jasp_status`, then rerun `setup_runtime.ps1` |
| The host cannot see the plugin | Check the host’s MCP config (for WorkBuddy, `~/.workbuddy/mcp.json`) and restart the host |
| PowerShell blocks scripts | Use `powershell -ExecutionPolicy Bypass -File .\install.ps1` |
| Copying the runtime is slow | 1.7 GB is normal the first time; antivirus software can slow it down |

---

## 15. Version and roadmap

- **Current (0.3.6):** Even when you only have a dataset and the experimental design is still unclear, the plugin first provides descriptives and confirmable candidate methods. This release also fixes an illegal regular-expression issue for correlation and regression on Windows, a bug that misclassified one-row-per-person wide tables as long format, and `[object Object]` values in descriptives tables. There are still 22 analysis types and 16 MCP tools; this is not a new methods pack. 0.3.4 already improved recognition of experimental descriptions and data columns (design language such as within- / between-subjects, colloquial aliases for column names, and confirmable suggestions when no method is named). Scale totals are suggestions only and are not computed automatically; multifactor within-subjects designs still cannot be run. 0.3.3 already restores encoded column names in generated `.jasp` result tables to the original variable names, and writes variable titles and value labels. If a plot already rendered as a PNG still shows encoded names (`jaspColumnN`), Refresh it in JASP. 0.3.2 already turned Shapiro-Wilk and the matrix scatter plot off by default in descriptives. 0.3.1 already added direct Excel and SPSS loading. Tables, plots, and `.jasp` files are produced by the JASP engine; the host only displays them. Regression, paired t, ANCOVA, and ANOVA are still marked beta.
- 
### New in 0.3.6

- Measurement invariance: multi-group CFA with `group` + `invarianceTesting` (configural/metric/scalar/strict/structural)
- Meta-analysis: `ClassicalMetaAnalysis` with effect size + SE columns; funnel plot via `FunnelPlot`
- Power analysis: `jaspPower::Power` (sample size / power / effect size; data columns optional)

**Next (still not done):** more APA-like tables, and more reliable opening of `.jasp` files. If a plot already rendered as a PNG still shows encoded names, Refresh it in JASP. Also extend missing-data strategies (FIML / multiple imputation) to more analyses.

---

## 16. One-page cheat sheet

```text
Check JASP status

Load <your-data-file.csv> and show me the variables

Run reliability on sat1-sat5

Compare men and women on perf, and report Cohen's d

Compare perf across edu with ANOVA, and use Tukey for post hoc tests

Compare the simple effects of edu on perf at each level of gender, using Helmert contrasts

Run an exploratory factor analysis on x1 through x8, extracting 2 factors

Use score as the dependent variable, wave and condition as fixed effects, and a random intercept by subject

Run a repeated-measures ANOVA on sat1 through sat5, and use Holm for post hoc tests

Test whether age affects perf through sat1 (mediation, Model 4)

Test whether sat1 moderates the effect of age on perf (moderation, Model 1)

Export the results we just got as a .jasp file

Run a Pearson correlation for age, sat_mean, and perf

Predict perf from age, sat_mean, and mot_mean with a regression, and look at VIF

Export the regression we just ran as request.json and an R script

Use <your-template.jasp> to generate a PDF report
```

---

## 17. Updating the plugin

If your host says a new version is available, or you say in the chat:

```text
Check for plugin updates
```

the plugin reads `latest.json` and only reports the version and release notes. It does not replace the code automatically.

After you confirm, say:

```text
Download the update
```

The plugin downloads the zip, verifies the SHA256, extracts it to `updates\<version>\`, and gives you an `update.ps1` command.

**Install steps** (WorkBuddy example):

1. Close WorkBuddy;
2. Run the `update.ps1` command returned by the plugin;
3. Restart WorkBuddy;
4. Ask “Check JASP status.”

`update.ps1` keeps:

- `runtime/`: no need to recopy 1.7 GB;
- `sessions/`: historical sessions;
- `mcp.json`: the host MCP configuration (for WorkBuddy, the WorkBuddy config).

If the release notes say “the runtime needs to be rebuilt,” also run this after installation:

```powershell
.\scripts\setup_runtime.ps1 -Force
```

Do not unzip a new zip directly over the entire install directory, or you may overwrite `runtime/` and `sessions/`. Use `install.ps1 -SkipRuntime` or `update.ps1`.

---

## 18. Can I use DeepSeek or Doubao without WorkBuddy?

This plugin is not limited to WorkBuddy. The short answer for DeepSeek or Doubao:

1. **The official DeepSeek and Doubao desktop apps usually have no “install a plugin” entry point**, so you cannot install this plugin into them directly;
2. To use those models, you need a **chat app that can load plugins**, such as Cherry Studio;
3. You are only changing the chat app. The model is still DeepSeek or Doubao, and JASP still runs on your computer.

You can think of it this way:

- The DeepSeek/Doubao model = the brain;
- JASP = the calculator;
- This plugin (`jasp-bridge`) = the cable between the brain and the calculator;
- The official desktop app = a phone with no port for that cable;
- Cherry Studio = a phone that has the port.

If you are willing to install a free chat app, follow “Option 1” in `SUPPORT-DEEPSEEK-DOUBAO.md`. Every step there says what you will see and what to click.

If you only want the official desktop app, you can still use it, but only to:

- Let the model help you plan the analysis steps;
- Click through the analysis yourself in JASP;
- Paste the results back into the chat for the model to explain.

That is still useful, but it is not automatic execution.

Configuration templates are in `configs/`. The full beginner walkthrough plus a technical appendix is in `SUPPORT-DEEPSEEK-DOUBAO.md`.
