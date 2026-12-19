# KonturAudit

KonturAudit is a self-hosted security review tool. Scanners run locally. A local model may explain findings. It is not a certification.

## Install

```bash
git clone git@github.com:MaxLuxs/konturaudit.git
cd konturaudit
chmod +x konturaudit
```

Python 3 is required. Optional scanners, used when present on `PATH`:

- secrets: `gitleaks`, `trufflehog`, `detect-secrets`
- dependencies: `osv-scanner`, `trivy`, `grype` (falls back to `npm audit` when a lockfile exists)

If a scanner is missing, the report records that instead of skipping it silently.

A local model is used only when a loopback endpoint is already configured (`KONTURAUDIT_LLM_URL`, `OLLAMA_HOST`, or Ollama on `127.0.0.1:11434`). Pass/fail comes from the scanners, not from the model.

## Scan a repository

```bash
./konturaudit scan /path/to/repo --json /tmp/konturaudit-report.json --md /tmp/konturaudit-report.md
```

The command writes a JSON report and a Markdown report. Secret values are not included.

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
