<img src="assets/banner-header.svg" width="100%" alt="Vladyslav Krutii: cybersecurity, AppSec, DevSecOps"/>

<p align="center">
  <img src="assets/typing.svg" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vladyslav-krutii-598b64356/"><img src="assets/badge-linkedin.svg" height="34" alt="LinkedIn"/></a>
  <img src="assets/badge-kse.svg" height="34" alt="Kyiv School of Economics"/>
  <img src="assets/badge-ctf.svg" height="34" alt="CTF team KSE_CS1"/>
  <img src="assets/badge-open-to-work.svg" height="34" alt="Open to internships and jobs"/>
</p>

---

### `> cat about.txt`

```yaml
name:      Vladyslav Krutii
location:  Ukraine 🇺🇦
study:     BSc Cybersecurity @ Kyiv School of Economics · 2nd year
role:      Frontend engineer (dev & security) @ KSE Institutional Development Lab
prev:      Frontend developer @ KSE Political Studies Club (polithurtok.com.ua)
ctf_team:  KSE_CS1 · web, attack & defense · previously Gepard
highlight: Haruul Zangi CTF 2026 Grand Final · A&D · 10th place · Mongolia 🇲🇳
finals:    Ukrainian CTF Championship
interests: [web security, DevSecOps, Kubernetes security, AI agents]
languages: Ukrainian (native), English (working)
now:       DevSecOps: supply-chain security & Kubernetes hardening
```

### `> ls ~/projects --featured`

<p align="center">
  <a href="https://github.com/vladyslav-krutii/secscan">
    <img src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/pin-secscan.svg" alt="secscan"/>
  </a>
  <a href="https://github.com/vladyslav-krutii/secscan-operator">
    <img src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/pin-secscan-operator.svg" alt="secscan-operator"/>
  </a>
  <a href="https://github.com/vladyslav-krutii/k8s-attack-defense-lab">
    <img src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/pin-k8s-attack-defense-lab.svg" alt="k8s-attack-defense-lab"/>
  </a>
</p>

<p align="center"><b>secscan · secscan-operator · k8s-attack-defense-lab are one system:</b><br/>
the scanner API, the Kubernetes operator that runs it as a custom resource, and the hardened cluster both live in
(<a href="https://github.com/vladyslav-krutii/secscan-operator#the-system">diagram</a>).</p>

<p align="center">
  <a href="https://github.com/vladyslav-krutii/kse-air-alerts">
    <img src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/pin-kse-air-alerts.svg" alt="kse-air-alerts"/>
  </a>
</p>

| Project | What it is | Stack |
|---|---|---|
| 🛡️ [**secscan**](https://github.com/vladyslav-krutii/secscan) | Security-headers scanner API, secured end to end:<br/>• SSRF found & fixed in my own scanner (resolve-then-allowlist, every redirect re-validated)<br/>• Abuse protection: rate limit, concurrency cap, scan deadline<br/>• Value-based header grading, A to F<br/>• Supply chain: SHA-pinned actions, Gitleaks, Semgrep, pip-audit, Trivy, SBOM, Cosign keyless signing<br/>• Kyverno admits only images signed by my CI<br/>• Default-deny NetworkPolicy egress as a second SSRF layer<br/>• STRIDE threat model | FastAPI · Docker · Kubernetes · GitHub Actions · Cosign · Kyverno |
| ⚙️ [**secscan-operator**](https://github.com/vladyslav-krutii/secscan-operator)<br/><img src="assets/tool-go.svg" height="22" alt="Go"/> <img src="assets/tool-operator.svg" height="22" alt="Kubernetes Operator"/> <img src="assets/tool-cosign.svg" height="22" alt="Cosign"/> | Kubernetes operator in Go that brings SecScan into the cluster:<br/>• `HeaderScan` CRD (CEL validation): status shows the grade, score and missing headers; Ready / Degraded / BlockedByPolicy conditions<br/>• Ingress auto-discovery: one owned HeaderScan per host, cleaned up by garbage collection<br/>• Never an SSRF proxy: calls SecScan only through its API, egress limited to DNS + SecScan + API server<br/>• Prometheus metrics, promtool-tested alerts, Grafana dashboard<br/>• Least-privilege RBAC (every verb documented), distroless read-only pod, PSA `restricted`<br/>• GoReleaser + Syft SBOMs + Cosign keyless; Kyverno admits only images signed by its release workflow<br/>• CI: gosec, govulncheck, Trivy, Gitleaks, e2e on kind + Calico + Kyverno | Go · controller-runtime · kubebuilder · Prometheus · Grafana · GoReleaser · Cosign · Kyverno |
| ☸️ [**k8s-attack-defense-lab**](https://github.com/vladyslav-krutii/k8s-attack-defense-lab) | Kubernetes security lab: one app deployed twice, vulnerable vs hardened:<br/>• 6 misconfigurations exploited, then blocked: privileged pod + hostPath, over-permissive SA token, no NetworkPolicy, secrets in env/ConfigMap, root + writable FS + no limits, mutable image tags<br/>• Every scenario has a `verify.sh`; CI rebuilds the lab on kind and requires 6/6 exploitable vs 6/6 blocked<br/>• Hardening: Pod Security `restricted`, per-workload RBAC, default-deny NetworkPolicy, secrets as files, read-only FS, images pinned by digest<br/>• Kyverno 1.20: 9 CEL `ValidatingPolicy`, 105 offline `kyverno test` cases<br/>• Falco 0.45 (modern eBPF, not privileged) with 6 custom detection rules | kind · Calico · Kyverno · Falco · Kustomize · GitHub Actions |
| 🤖 **pentest-kit** *(private)* | My CLI pentest tool with AI agents:<br/>• Risky actions are confirmed by a human<br/>• On the OWASP Juice Shop test target it found 10 of 25 vulnerabilities with no false positives | Claude Code · MCP · Burp Suite · Docker |
| 🚨 [**kse-air-alerts**](https://github.com/vladyslav-krutii/kse-air-alerts) | Hourly per-oblast forecast of new air-raid alerts in Ukraine, evaluated walk-forward so no forecast ever sees the future | Python · pandas · scikit-learn |

### `> stack --list`

<p align="center">
  <img src="assets/icons-row1.svg" alt="HTML, CSS, JavaScript, TypeScript, React, Next.js, Tailwind CSS, Node.js, Python, FastAPI"/><br/>
  <img src="assets/icons-row2.svg" alt="Django, Go, Git, Vercel, Linux, Kali Linux, Bash, PowerShell"/><br/>
  <img src="assets/icons-row3.svg" alt="Docker, Kubernetes, GitHub Actions, nginx, PostgreSQL, Prometheus, Grafana"/>
</p>

<p align="center">
  <img src="assets/tool-owasp.svg" height="28" alt="OWASP Top 10"/>
  <img src="assets/tool-burp.svg" height="28" alt="Burp Suite"/>
  <img src="assets/tool-wireshark.svg" height="28" alt="Wireshark"/>
  <img src="assets/tool-ida.svg" height="28" alt="IDA Pro"/>
  <img src="assets/tool-pwntools.svg" height="28" alt="pwntools"/>
  <img src="assets/tool-semgrep.svg" height="28" alt="Semgrep"/>
  <img src="assets/tool-trivy.svg" height="28" alt="Trivy"/>
<br/>
  <img src="assets/tool-kyverno.svg" height="28" alt="Kyverno"/>
  <img src="assets/tool-falco.svg" height="28" alt="Falco"/>
  <img src="assets/tool-cosign.svg" height="28" alt="Cosign"/>
  <img src="assets/tool-claude-code.svg" height="28" alt="Claude Code"/>
  <img src="assets/tool-mcp.svg" height="28" alt="MCP"/>
  <img src="assets/tool-ai-agents.svg" height="28" alt="AI agents"/>
</p>

### `> git log --stats`

<p align="center">
  <img src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/stats.svg" alt="GitHub stats"/>
  <img src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/top-langs.svg" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/streak.svg" alt="Streak"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/snake-dark.svg?v=3" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/vladyslav-krutii/vladyslav-krutii/output/snake.svg?v=3" />
  </picture>
</p>

<img src="assets/banner-footer.svg" width="100%" alt=""/>
