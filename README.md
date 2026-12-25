### Hi, I'm Khizar — designer turned security engineer.

**I build systems end to end, then I try to break them.**

I spent 10+ years as a designer and marketer for clients in the US, UK, UAE and Australia before moving into full-stack engineering. Today I work where application security meets AI: I build software that has to hold up against an adversary, including the new kind of attacker who targets the AI agents reading your code.

---

## Featured project: [slop-scanner](https://github.com/Khizar226/slop-scanner)

[![CI](https://github.com/Khizar226/slop-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/Khizar226/slop-scanner/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.9%E2%80%933.13-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

An open-source CLI that detects and neutralizes **Agent Data Injection**: prompt injections hidden in repositories, docs and files that AI coding agents read, written to be invisible to human reviewers.

**What it catches:**
- **Hidden characters:** Unicode Tag smuggling (with the hidden ASCII decoded), zero-width and bidi characters (Trojan Source), variation-selector smuggling, and homoglyphs.
- **Injection phrases**, even when split across lines or comments, letter-spaced, or snake_cased.
- **Encoded payloads:** base64, hex, URL encoding, HTML entities, escape sequences and ROT13, decoded recursively up to 4 layers deep.
- **Payloads in file contents:** PNG text chunks, Office documents, PDF streams, and compressed or nested archives.

**Adversarial testing.** I ran an AI-assisted red-team campaign against my own tool: 36 attack vectors across two rounds.

| | Result |
|---|---|
| Round 1 vs. initial engine | **26 of 27** vectors bypassed it |
| After fixes, both rounds | **0 of 36** bypass |
| Bypasses found while cutting false positives | 2 more, both fixed and regression-tested |

Every bypass is now a permanent regression test (144 tests), and CI runs on Python 3.9–3.13 across Linux, macOS and Windows.

**Precision and performance.**
- **False positives:** I validated against 2,000+ real-world files (the CPython stdlib plus site-packages). There were zero false positives at medium severity or above; the only findings were genuine invisible characters.
- **Speed:** about 5× faster, from about 10 s/MB to 1–3 s/MB. This came from a segment-based offset map, ASCII fast paths, and a regex prefilter checked against every Unicode format code point.

**Architecture:** discovery → encoding detection (UTF-8/16/32) → binary extractors → normalizer (NFKD, confusable folding) → detection engine → recursive decoder → Rich/JSON report → sanitizer with re-scan verification.

```bash
pip install git+https://github.com/Khizar226/slop-scanner.git
slop-scanner scan ./repo --fail-on high
```

---

## What I work on

- **AI security:** detection of prompt injection and hidden payloads in data that agents consume; adversarial testing of my own tools
- **Application security:** server-side payment verification, signed webhooks, CSRF, session hardening, Firestore security rules
- **Full-stack web apps:** Python (Flask), JavaScript, Node.js, Firebase/Firestore, PHP/MySQL, SQL databases
- **AI engineering:** Python agents for market data, signal generation and performance auditing; LLM-assisted workflows for real businesses
- **Quality:** automated tests and CI from the first commit, not as an afterthought

## Selected work

| Project | What it is | Security / engineering highlight | Stack |
|---|---|---|---|
| [**slop-scanner**](https://github.com/Khizar226/slop-scanner) | CLI that detects and strips hidden prompt injections before AI agents read them | 36-vector red team (0 bypasses), recursive payload decoding, 144 tests, cross-OS CI | Python, Typer, Rich, pytest |
| [**khb-softpro**](https://github.com/Khizar226/khb-softpro) ([demo](https://khizar226.github.io/khb-softpro/)) | Store management for a fragrance business: gram-based pricing, stock, PDF invoices, client balances | Approved accounts only and locked invoices, enforced by Firestore rules; concurrent sales tested with several users | JavaScript, Firebase Auth, Firestore, jsPDF |
| [**flask-ecommerce-store**](https://github.com/Khizar226/flask-ecommerce-store) | Online store with accounts, cart, order history and Stripe Checkout | Payments verified server-to-server, signature-checked webhooks, server-side pricing, CSRF | Python, Flask, SQLAlchemy, Stripe |
| [**khb-finance**](https://github.com/Khizar226/khb-finance) | Personal finance tracker: ledger, assets, loans, budgeting | Per-user isolation via owner-only Firestore rules, TOTP 2FA with recovery codes | JavaScript (ES modules), Firebase Auth, Firestore |
| [**UltraPDFConvert**](https://github.com/Khizar226/UltraPDFConvert) | PDF ⇄ image converter and merger | Fully client-side: files never leave the browser | JavaScript, pdf.js, pdf-lib, jsPDF |
| [**100DCTKHB**](https://github.com/Khizar226/100DCTKHB) | 100-day trading journal with compounding projections | Discipline scoring, XP tiers, data export | Modular vanilla JS, localStorage |
| [**productivity-os**](https://github.com/Khizar226/productivity-os) | Task and focus system with shared projects | Google sign-in and cloud sync across users | JavaScript, Firebase, Tailwind |

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Also working with:**
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

## Currently working on

- **AI security:** prompt-injection and data-poisoning defenses for agentic systems; extending slop-scanner toward model-assisted detection of paraphrased injections
- **System design:** high-level and low-level design for secure, observable services, including threat modeling, trust boundaries and failure modes
- **Offensive security:** web application testing and exploit analysis, applied back to how I build

## How I work

Design taught me to think about the person on the other side of the screen. Security taught me to think about the adversary. I build for both:
- Verify on the server, never trust the client.
- Treat every input as hostile, including the input your AI reads.
- If I didn't try to break it, it isn't done.

**Background:** 10+ years in visual design (layout, branding, logo design, color), plus product, fashion and macro photography and filmmaking. That's why my tools ship with clear output, sensible defaults and documentation people actually read.

**Open to:** security engineering (AppSec / AI security), security tooling, and full-stack roles with a security focus.

**Contact:** [LinkedIn](https://www.linkedin.com/in/khizar226/)
