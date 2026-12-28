# Nicholas Quist

**Machine learning applied to security problems** — and evaluating the models other people build.

M.S. Data Science & Artificial Intelligence at UNC Wilmington, following a B.S. in Cybersecurity there.

I came into ML through security, and the overlap is the part I care about: getting messy real-world security data into a shape a model can actually learn from, and being honest about what the results do and don't prove.

[LinkedIn](https://www.linkedin.com/in/nicholasquist/) · [LetsDefend](https://app.letsdefend.io/user/quist) · [Hack The Box](https://profile.hackthebox.com/profile/019c498b-e549-7061-b8cd-6586b4980ed0)

---

## Projects

| Project | What it is |
|---|---|
| [**cve-exploit-prediction**](https://github.com/nicky-quist/cve-exploit-prediction) | Predicts at the moment a CVE is published whether CISA will add it to KEV within 90 days, and tests whether an LLM reading the description beats EPSS. Built on NVD, KEV and EPSS data, split by publication date, with vendor history computed only from earlier dates (a unit test enforces it). On **80,822 held-out 2025 CVEs (152 exploited)** the best LightGBM models' top 100 caught **7-8 exploited CVEs against 1 for day-0 EPSS or CVSS** (average precision 0.024 vs 0.007, paired bootstrap interval excludes zero). The honest part: absolute performance is low, EPSS catches up within a week so the model's value is lead time, a local `llama3.1:8b` gave no gain on test (its validation gain vanished), and removing descriptions that already mention exploitation cut about half of the first text model's score. Python, LightGBM, scikit-learn, DuckDB, Ollama; tests and CI. |
| [**SOC Analyst Console**](https://github.com/nicky-quist/soc-analyst-simulator) | A working replica of a Tier-1 analyst's shift, built to practice the job rather than a quiz about it. Alerts arrive with SLA clocks running; you type your own searches across **38 data sources**, pull indicators out of the evidence, take response actions that can help or make things worse (**80 of 189 are mistakes** a CISO, IR lead and employment lawyer react to), and write the incident report. **19 Tier 1 scenarios and 6 Tier 2 incidents** (scope the escalation, rebuild the timeline) graded on a deterministic rubric with no LLM in the loop (a test requires a textbook report to score exactly 100 on every case). After each case you write the detection that would have caught it, graded on hits and false positives over a day of normal traffic. Set at a fictional bank with a staff directory, asset inventory, network map and runbooks. Also: timed Fast Triage, an offline ATT&CK Triage tab, a printable shift report and leaderboards. **410 tests** run in CI before each deploy. [Live demo](https://nicky-quist.github.io/soc-analyst-simulator/) |
| [**attack-path-modeler**](https://github.com/nicky-quist/attack-path-modeler) | Builds a segmentation-aware attack graph from Nessus or bare CVE IDs, weighted by **EPSS + CISA KEV** rather than CVSS, so Dijkstra returns the *most probable* attack chain, and trains a GNN to predict which edges lie on an optimal route to a crown jewel. Audited twice. First, a label-leakage bug: a one-line threshold matched the old 100% score. Second, **an ablation study over 30 networks**: against a control identical except for message passing, most of the GCN's +0.116 F1 over logistic regression turned out to be the nonlinear head (+0.094), message passing adds +0.022, and **on unseen networks the graph stops helping** (~0.73 F1 for every model). Bootstrap CIs, paired sign tests, calibration; 63 tests in CI. |
| [**llm-cybersecurity-benchmark**](https://github.com/nicky-quist/llm-cybersecurity-benchmark) | Which models are actually good at SOC work? **16 models from 6 vendors** across **48 blind pairwise comparisons** (46 of 48 cross-vendor), covering threat reasoning, detection engineering and hallucination traps. Bradley-Terry strengths with bootstrap CIs and per-model Wilson intervals: Claude Opus 5 separates above parity, GPT-4o, DeepHat 7B and Qwen 3.5 4B separate below it, and the vendor-level split is not significant (χ² p=0.078). Six of the models, five of them running on my laptop, also took a **500-question security quiz and a 608-question malware-report quiz**. Opus 5 scored highest on both, and neither security-tuned model made the top three on either. [Live leaderboard](https://nicky-quist.github.io/llm-cybersecurity-benchmark/) with a blind pick-the-winner game, and a [stats page](https://nicky-quist.github.io/llm-cybersecurity-benchmark/dashboard/index.html) with every matchup. Submitted to the Codex Creator Challenge 2026. |
| [**detection-engineering**](https://github.com/nicky-quist/detection-engineering) | Detections built as a full chain: **a lab that generates the telemetry → SPL validated against it → a triage playbook** for the alert, per technique (password spray, suspicious PowerShell, local-admin creation). Reviewing the validated SPL turned up a gap in each one: fixed 10-minute buckets that let a paced spray slip under the threshold, a severity score that *drops* the longer an attacker uses a new admin account, and a PowerShell rule that shortened flags like `-e` and `-w 1` walked straight past. All three are fixed. For each fix the old and new queries ran in Splunk over the same simulated events, with positive controls, and **all ten scenarios matched** the results written down beforehand. Also includes Windows/Sysmon labs, an end-to-end Nmap recon lab, and a PCAP investigation method. |
| [**rmf-security-assessment-sample**](https://github.com/nicky-quist/rmf-security-assessment-sample) | A full NIST RMF assessment lifecycle for a fictional case-management system — categorization through ATO recommendation. Plus a hands-on **Windows 11 STIG lab**: scanned with DISA SCC (38.4% baseline), fixed findings through Group Policy, rescanned to prove each fix (45.7%, open CAT I down from 13 to 4), mapped every fix to 800-53, and put what's still open into a POA&M. |

---

## What I'm good at

**Graph ML on messy data** — modeling networks as graphs and learning over their structure. Edge classification, centrality analysis, and feature design that starts from what a scanner actually outputs rather than what would be convenient.

**Evaluating models properly** — benchmarks that separate models instead of flattering them: stratified prompt sets, head-to-head scoring, results you can drill into by category. Also what I do professionally.

**Domain grounding** — detection engineering, log analysis, risk assessment. A summer triaging 10–30 alerts a day and writing Suricata rules from live PCAP is why I know what this data looks like before it's been cleaned up for a paper.

**Auditing my own results** — the attack-path GNN used to report 100% precision and recall. I went back and found why: the training label was `target.max_cvss > 8.5` while `max_cvss` was also an input feature, so a one-line threshold scored 100% too and the model had learned nothing. I rewrote the target as a graph-structural one, added the baselines that would have caught it, and the GCN then beat logistic regression by about 14 points on a five-estate benchmark. I audited that too: against a control identical except for message passing, most of the gain was the nonlinear head, and on networks the model hadn't seen, the graph didn't help at all. A result nobody can reproduce a baseline for isn't a result, and a baseline that changes two things at once isn't one.

---

## Skills

**ML & AI** — PyTorch · scikit-learn · LightGBM · PyTorch Geometric · Graph Neural Networks · LLM evaluation & benchmark design · feature engineering · Claude API · Jupyter

**Programming & Data** — Python · PowerShell · JavaScript/React · DuckDB · NetworkX · graph algorithms · matplotlib · Git

**Detection & SIEM** — Splunk SPL · detection engineering · Suricata · Sigma · Sysmon · Windows Event Logs · threat hunting

**Security Tooling & Frameworks** — Nessus · Nmap · Wireshark · VirusTotal · Microsoft Defender · MITRE ATT&CK · NIST RMF / 800-53 / CSF · Linux (Ubuntu/Kali)

---

## Credentials

CompTIA Security+ (SY0-701), valid through May 2028 · CISA ICS Cybersecurity (ICS-300) · Linear Algebra for Machine Learning & Data Science (DeepLearning.AI)

U.S. Citizen · eligible for security clearance
