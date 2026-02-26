# Phishing Email Analyzer

A Python CLI tool that parses `.eml` email files, checks **SPF / DKIM / DMARC** authentication,
extracts and scores URLs for suspicious characteristics, integrates with **VirusTotal**, and
produces a professional **PDF report** — all from the command line.

Built as a practical defensive security project to understand email-based threats from first principles.

---

## Demo

### Terminal output — phishing email detected as CRITICAL
![Terminal output showing CRITICAL risk score on a phishing email](docs/screenshots/terminal_output.png)

### PDF Report — cover page with risk badge
![PDF report cover page with metadata and CRITICAL risk badge](docs/screenshots/pdf_cover.png)

### PDF Report — URL analysis
![PDF report URL analysis section flagging shorteners and IP-based URLs](docs/screenshots/pdf_urls.png)

### PDF Report — suspicious indicators
![PDF report indicators table with weighted scores](docs/screenshots/pdf_indicators.png)

### PDF Report — recommendations
![PDF report recommendations section with footer](docs/screenshots/pdf_recommendations.png)

---

## Why this matters

Phishing is responsible for over **90% of data breaches**. Most phishing emails can be
detected by inspecting three things:

| Check | What it proves |
|-------|---------------|
| **SPF** | Is the sending server authorised to send for this domain? |
| **DKIM** | Was this message cryptographically signed by the domain owner? |
| **DMARC** | What policy does the domain enforce when SPF/DKIM fail? |

This tool automates that inspection, adds URL heuristics, and produces a shareable report.

---

## Features

- Parse `.eml` files — headers, body (plain + HTML), attachments
- SPF / DKIM / DMARC checks via header parsing + live DNS lookups
- URL extraction from plain text and HTML (including hidden `<form action>`)
- Heuristic URL analysis: IP-based URLs, shorteners, suspicious TLDs, homograph domains, anchor text mismatch
- **VirusTotal v3 API** integration with free-tier rate limiting
- **Weighted risk scoring** engine (14+ indicators with documented weights)
- **PDF report** generation with colour-coded results
- JSON output for integration with other tools / SIEM pipelines
- Rich coloured terminal output

---

## Architecture

```
phishing.eml
     │
     ▼
┌─────────────┐
│  parser.py  │  ← Python built-in email library
│             │  Extracts headers, bodies, attachments
└──────┬──────┘
       │ EmailData
       ├─────────────────────┬───────────────────────┐
       ▼                     ▼                       ▼
┌──────────────┐   ┌──────────────────┐   ┌──────────────────┐
│auth_checks.py│   │url_extractor.py  │   │  indicators.py   │
│  SPF / DKIM  │   │  regex + BS4     │   │  Weighted scorer │
│  DMARC + DNS │   │  heuristics      │   │  Risk level      │
└──────┬───────┘   └───────┬──────────┘   └────────┬─────────┘
       │                   │ (optional)             │
       │                   ▼                        │
       │          ┌──────────────────┐              │
       │          │ threat_intel.py  │              │
       │          │ VirusTotal v3    │              │
       │          └───────┬──────────┘              │
       └───────────────── ┼ ────────────────────────┘
                          ▼
                  ┌──────────────┐
                  │  reporter.py │  ← ReportLab PDF
                  └──────┬───────┘
                         ▼
                  analysis_report.pdf
```

---

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/phishing-email-analyzer.git
cd phishing-email-analyzer

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

**Optional:** Create a `.env` file for your VirusTotal API key:
```bash
cp .env.example .env
# Edit .env and add your VT_API_KEY
```

Get a free VirusTotal API key at [virustotal.com](https://www.virustotal.com/gui/join-us)

---

## Usage

### Basic analysis (no API key needed)
```bash
python main.py tests/samples/phishing.eml
```

### With PDF output
```bash
python main.py suspicious.eml --output report.pdf
```

### Full analysis with VirusTotal
```bash
python main.py suspicious.eml --output report.pdf --vt-key YOUR_API_KEY
```

### Verbose terminal + JSON output
```bash
python main.py suspicious.eml --verbose --json
```

### All options
```
usage: phishing-analyzer [-h] [--output FILE] [--vt-key KEY] [--no-vt] [--verbose] [--json]
                         email_file

positional arguments:
  email_file       Path to the .eml file to analyze

options:
  --output FILE    PDF output path (default: report_<timestamp>.pdf)
  --vt-key KEY     VirusTotal API key (or set VT_API_KEY env var)
  --no-vt          Skip VirusTotal URL checks
  --verbose, -v    Show detailed analysis output
  --json           Also write a JSON summary alongside the PDF
```

---

## Risk Scoring

Each indicator carries a weight (1–10) reflecting its severity:

| Indicator | Weight | Why |
|-----------|--------|-----|
| SPF Fail | 8 | Server not authorised — strong spoofing signal |
| DKIM Fail / Mismatch | 7 | Signature broken or from wrong domain |
| DMARC Fail | 6 | Policy explicitly violated |
| Display Name Spoofing | 8 | Impersonating a trusted brand |
| Reply-To Mismatch | 7 | Replies diverted to attacker mailbox |
| IP-Based URL | 7 | Domains expected in legitimate mail |
| Homograph Domain | 9 | Punycode lookalike attack |
| VirusTotal Hit | 10 | Known malicious URL |
| URL Shortener | 5 | Hides real destination |
| Suspicious TLD | 6 | .tk/.ml/.ga commonly abused |
| Urgency Keywords | 4 | Social engineering |
| Credential Keywords | 5 | Password / bank account requests |
| Suspicious Attachment | 8 | .exe/.docm/.ps1 etc. |

Total score maps to: **Low** (0–9) · **Medium** (10–19) · **High** (20–34) · **Critical** (35+)

---

## Running tests

```bash
pytest tests/ -v
pytest tests/ --cov=analyzer --cov-report=term-missing
```

---

## Project structure

```
phishing-email-analyzer/
├── main.py                    CLI entry point
├── analyzer/
│   ├── parser.py              Email parsing (built-in email library)
│   ├── auth_checks.py         SPF / DKIM / DMARC (dnspython)
│   ├── url_extractor.py       URL extraction + heuristics (re, BeautifulSoup)
│   ├── threat_intel.py        VirusTotal v3 API integration
│   ├── indicators.py          Weighted risk scoring engine
│   └── reporter.py            PDF report generation (ReportLab)
├── tests/
│   ├── samples/
│   │   ├── clean_email.eml    Legitimate email sample
│   │   └── phishing.eml       Crafted phishing sample
│   ├── test_parser.py
│   ├── test_auth_checks.py
│   ├── test_url_extractor.py
│   └── test_indicators.py
├── requirements.txt
└── .env.example
```

---

## What I learned

Building this project required understanding:

- **Email RFCs** (RFC 5321, 5322) — how SMTP headers are structured and what each means
- **SPF** (RFC 7208) — TXT record syntax, include/redirect mechanisms, result codes
- **DKIM** (RFC 6376) — RSA/Ed25519 signing, the d=/s= tags, selector DNS lookups
- **DMARC** (RFC 7489) — alignment modes, policy enforcement, aggregate reporting
- **Phishing TTPs** — display name spoofing, homograph attacks, URL obfuscation, social engineering
- **ReportLab** — programmatic PDF generation, table styling, colour management
- **VirusTotal API v3** — URL analysis workflow, rate limiting, base64 URL encoding

---

## Contributing

Pull requests welcome. Please add tests for any new indicator or analysis module.

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

*Built by HollyMolly · [GitHub](https://github.com/simoamine) · [LinkedIn](https://www.linkedin.com/in/mohamed-amine-abid-9b861517a/)*
