<h2 align="center">Khizar · Security Engineer · AI Agent Security</h2>

<p align="center"><b>I build the systems AI agents run on, then I attack them until they hold.</b></p>

<p align="center">
10+ years in design → full-stack engineering (Python/Flask, JavaScript, Firebase) → AI security and systems engineering.<br>
I build tools that defend AI agents from what they read and prove what they did.
</p>

<p align="center">
<a href="https://www.linkedin.com/in/khizar226/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<img src="https://img.shields.io/badge/Open_to-AppSec_·_AI_Security_·_Security_Tooling-2ea44f?style=flat-square" alt="Open to roles">
</p>

---

## 🚀 Featured Security Projects

Both projects cover the same threat from two sides. An agent can be hijacked through the data it reads, and a hijacked agent can rewrite its own history. **slop-scanner** checks the input before the agent reads it. **aegis-audit** keeps a record of what the agent did that can't be quietly changed afterwards.

### 🛡️ [slop-scanner](https://github.com/Khizar226/slop-scanner): stop prompt injections before your agent reads them

[![CI](https://github.com/Khizar226/slop-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/Khizar226/slop-scanner/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.9%E2%80%933.13-blue?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)

A zero-config CLI that detects and sanitizes **Agent Data Injection**: instructions planted in repos, docs and files so that an AI coding agent treats them as commands, often written to be invisible to human reviewers.

- **Hidden characters:** Unicode Tag smuggling (hidden ASCII is decoded and shown), zero-width and bidi controls (Trojan Source, CVE-2021-42574), variation-selector smuggling, homoglyphs
- **Evasive phrasing:** injection phrases split across lines and comments, letter-spaced, or snake_cased
- **Encoded payloads:** base64, hex, URL encoding, HTML entities, escape sequences and ROT13, decoded recursively up to 4 layers
- **Binary carriers:** PNG text chunks, Office documents, PDF streams, nested and compressed archives
- **Sanitizer** writes a cleaned copy, then re-scans it to confirm the output is clean

| Red Team Results | |
|---|---|
| Attack vectors (AI-assisted, 2 rounds) | **36** |
| Round 1 vs. initial engine | **26 of 27 bypassed** |
| After hardening | **0 of 36 bypass** |
| False positives on 2,000+ real files (CPython stdlib + site-packages) | **0** at medium severity or above |
| Throughput | **~10 s/MB → 1–3 s/MB** (offset map, ASCII fast paths, regex prefilter) |
| Regression suite | **144 tests**, CI on Linux / macOS / Windows × Python 3.9–3.13 |

**Stack:** Python · Typer · Rich · pytest · GitHub Actions

```bash
pip install git+https://github.com/Khizar226/slop-scanner.git
slop-scanner scan ./repo --fail-on high
```

### 🔏 [aegis-audit](https://github.com/Khizar226/aegis-audit): a cryptographic flight recorder for AI agents

[![CI](https://github.com/Khizar226/aegis-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Khizar226/aegis-audit/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.9%E2%80%933.13-blue?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)

A tamper-evident, append-only audit log of what an AI agent did. If anyone edits, deletes, reorders, truncates or re-signs the log, `verify` names the exact line that was changed.

- **RFC 6962 Merkle tree** over SHA-256 leaf hashes, plus a `prev_hash` chain and sequence numbers
- **Ed25519 signature on every line's tree head.** Only the key holder can extend the log
- **Key pinning outside the log directory** catches a swapped public key
- **High-water mark + signed, exportable checkpoints** catch truncation and rollback
- **Refuses to sign on top of a tampered log**, which blocks "signature laundering"
- Canonical JSON, fsync on every write, an inter-process lock for concurrent writers, optional encrypted key at rest

| Red Team Results | |
|---|---|
| Attacker model | write access to the audit directory (a prompt-injected agent or an intruder on the box) |
| Round 1: v1 | **13 of 18 attacks bypassed** verification |
| Round 1: v2 | **0 of 18**, with the default trust store and with off-box anchors |
| Notable catches | odd-leaf duplication giving the same root (CVE-2012-2459 class), history rewrite with the stolen real key, duplicate-JSON-key spoofing |
| Round 2: attacking v2's own defenses | forged checkpoints and malleated signatures rejected; terminal verdict spoofing fixed; **2 crash bugs found and fixed** |
| Residual risk | documented, with mitigations (same model as Certificate Transparency) |

**Stack:** Python · `cryptography` (Ed25519) · SHA-256 · Typer · Rich · pytest · GitHub Actions

```bash
aegis-audit init
aegis-audit log "agent ran: pytest -q (41 passed)"
aegis-audit verify --require-pin
```

---

## 💻 Tech Stack

**Shipped in public projects**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Also working with**

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

**Security & crypto:** Ed25519 · SHA-256 · Merkle trees (RFC 6962) · Unicode security (UTS #39) · CSRF · signed webhooks · Firestore security rules · TOTP 2FA

---

## 🛠️ Full-Stack & AI Portfolio

| Project | What it is | Engineering highlight | Stack |
|---|---|---|---|
| [**flask-ecommerce-store**](https://github.com/Khizar226/flask-ecommerce-store) | Online store with accounts, cart, order history and Stripe Checkout | Payments verified server-to-server, signature-checked webhooks, server-side pricing, CSRF protection | Python, Flask, SQLAlchemy, Stripe |
| [**khb-finance**](https://github.com/Khizar226/khb-finance) | Personal finance tracker: ledger, assets, loans, budgeting | Per-user isolation with owner-only Firestore rules; TOTP 2FA with recovery codes | JavaScript (ES modules), Firebase Auth, Firestore |
| [**productivity-os**](https://github.com/Khizar226/productivity-os) | Task and focus system with shared projects | Google sign-in and cloud sync across users | JavaScript, Firebase, Tailwind |
| [**UltraPDFConvert**](https://github.com/Khizar226/UltraPDFConvert) | PDF ⇄ image converter and merger | Fully client-side: files never leave the browser | JavaScript, pdf.js, pdf-lib, jsPDF |
| [**100DCTKHB**](https://github.com/Khizar226/100DCTKHB) | 100-day trading journal with compounding projections | Discipline scoring, XP tiers, data export | Modular vanilla JS, localStorage |

---

## 🧠 Current Focus

- **AI supply-chain security:** defenses against prompt injection and data poisoning in what agents consume (repos, dependencies, docs, RAG corpora); extending slop-scanner toward model-assisted detection of paraphrased injections
- **Applied cryptography:** transparency-log designs, external witnesses and consistency proofs for aegis-audit, and key management that keeps the signing key off the agent's host
- **System design (HLD/LLD):** threat modeling, trust boundaries, failure modes, and observability for services that run autonomous agents
- **Offensive security:** web application testing and exploit analysis, fed back into how I build

## How I work

- **Verify on the server.** Never trust the client.
- **Treat every input as hostile,** including the input your AI reads.
- **Ship the red-team report with the code.** If I haven't tried to break it, it isn't done.

**Background:** 10+ years in visual design (branding, layout, typography, color), photography and filmmaking. It shows in my tools: clear terminal output, sensible defaults, and documentation people actually read.

**Open to:** Security Engineering (AppSec / AI Security), security tooling, and security-focused full-stack roles · [LinkedIn](https://www.linkedin.com/in/khizar226/)
