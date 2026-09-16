# Nicholas Quist

**Machine learning applied to security problems** — and evaluating the models other people build.

M.S. Data Science & Artificial Intelligence at UNC Wilmington, following a B.S. in Cybersecurity there.

I came into ML through security, and the overlap is the part I care about: getting messy real-world security data into a shape a model can actually learn from, and being honest about what the results do and don't prove.

[LinkedIn](https://www.linkedin.com/in/nicholasquist/) · [LetsDefend](https://app.letsdefend.io/user/quist) · [Hack The Box](https://profile.hackthebox.com/profile/019c498b-e549-7061-b8cd-6586b4980ed0)

---

## Projects

| Project | What it is |
|---|---|
| [**SOC Analyst Console**](https://github.com/nicky-quist/soc-analyst-simulator) | A Tier-1 SOC console with four tabs. **Alert queue:** a simulated shift where you investigate by typing your own searches against 24 data sources, pull indicators out of the evidence, and take response actions (94 of them, 38 mistakes a CISO, IR lead and employment lawyer react to). **Triage:** paste any alert or log line and a deterministic, offline rule engine detects the format, scores severity, maps ATT&CK, extracts IOCs and recommends a next step; its tests caught a Zeek parser reading the Unix timestamp as the flow's duration. **Your progress:** your record across shifts, with the next shift weighted toward the calls you keep missing. **226 tests.** [Live demo](https://nicky-quist.github.io/soc-analyst-simulator/) |
| [**attack-path-modeler**](https://github.com/nicky-quist/attack-path-modeler) | Builds a segmentation-aware attack graph from Nessus or bare CVE IDs, weighted by **EPSS + CISA KEV** rather than CVSS, so Dijkstra returns the *most probable* attack chain, and trains a GNN to predict which edges lie on an optimal route to a crown jewel. Audited twice. First, a label-leakage bug: a one-line threshold matched the old 100% score. Second, **an ablation study over 30 networks**: against a control identical except for message passing, most of the GCN's +0.116 F1 over logistic regression turned out to be the nonlinear head (+0.094), message passing adds +0.022, and **on unseen networks the graph stops helping** (~0.73 F1 for every model). Bootstrap CIs, paired sign tests, calibration; 58 tests in CI. |
| [**llm-cybersecurity-benchmark**](https://github.com/nicky-quist/llm-cybersecurity-benchmark) | Head-to-head evaluation of **11 models from Google, OpenAI and Anthropic** across **28 blind pairwise comparisons** (27 of 28 cross-vendor) — threat reasoning, detection engineering, hallucination traps. Bradley-Terry strengths with bootstrap CIs and per-model Wilson intervals: GPT-4o (0-for-6) is the only model that separates from parity, and the vendor-level split is not significant (χ² p=0.47). [Live dashboard](https://nicky-quist.github.io/llm-cybersecurity-benchmark/dashboard/index.html) with per-category filtering and matchup-level results. Submitted to the Codex Creator Challenge 2026. |
| [**detection-engineering**](https://github.com/nicky-quist/splunk-detections) | Detections built as a full chain: **a lab that generates the telemetry → SPL validated against it → a triage playbook** for the alert, per technique (password spray, suspicious PowerShell, local-admin creation). Reviewing the validated SPL turned up two logic defects: fixed 10-minute buckets that let a paced spray slip under the threshold, and a severity score that *drops* the longer an attacker uses a new admin account. Fixes are written with an HEC scenario generator and positive controls, and marked pending validation until run in Splunk. Also includes Windows/Sysmon labs, an end-to-end Nmap recon lab, and a PCAP investigation method. |
| [**rmf-security-assessment-sample**](https://github.com/nicky-quist/rmf-security-assessment-sample) | A full NIST RMF assessment lifecycle for a fictional case-management system — categorization through ATO recommendation. |

---

## What I'm good at

**Graph ML on messy data** — modeling networks as graphs and learning over their structure. Edge classification, centrality analysis, and feature design that starts from what a scanner actually outputs rather than what would be convenient.

**Evaluating models properly** — benchmarks that separate models instead of flattering them: stratified prompt sets, head-to-head scoring, results you can drill into by category. Also what I do professionally.

**Domain grounding** — detection engineering, log analysis, risk assessment. A summer triaging 10–30 alerts a day and writing Suricata rules from live PCAP is why I know what this data looks like before it's been cleaned up for a paper.

**Auditing my own results** — the attack-path GNN used to report 100% precision and recall. I went back and found why: the training label was `target.max_cvss > 8.5` while `max_cvss` was also an input feature, so a one-line threshold scored 100% too and the model had learned nothing. I rewrote the target as a graph-structural one, added the baselines that would have caught it, and and the GCN then beat logistic regression by 14 points. I audited that too: against a control identical except for message passing, most of the gain was the nonlinear head, and on networks the model hadn't seen, the graph didn't help at all. A result nobody can reproduce a baseline for isn't a result, and a baseline that changes two things at once isn't one.

---

## Skills

**ML & AI** — PyTorch · PyTorch Geometric · Graph Neural Networks · LLM evaluation & benchmark design · feature engineering · Claude API · Jupyter

**Programming & Data** — Python · PowerShell · JavaScript/React · NetworkX · graph algorithms · D3.js · matplotlib · Git

**Detection & SIEM** — Splunk SPL · detection engineering · Suricata · Sigma · Sysmon · Windows Event Logs · threat hunting

**Security Tooling & Frameworks** — Nessus · Nmap · Wireshark · VirusTotal · Microsoft Defender · MITRE ATT&CK · NIST RMF / 800-53 / CSF · Linux (Ubuntu/Kali)

---

## Credentials

CompTIA Security+ (SY0-701), valid through May 2028 · CISA ICS Cybersecurity (ICS-300) · Linear Algebra for Machine Learning & Data Science (DeepLearning.AI)

U.S. Citizen · eligible for security clearance
