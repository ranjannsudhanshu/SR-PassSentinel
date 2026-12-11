<p align="center">
  <img src="https://img.shields.io/badge/SR%20CYBERLABS-PASSWORD%20SECURITY-0f172a?style=for-the-badge&logo=shield&logoColor=22d3ee" alt="SR CyberLabs — Password Security" />
</p>
<p align="center"><strong>Password Risk Analysis · Secure Generation · Breach Awareness</strong></p>

[![CI](https://github.com/ranjannsudhanshu/SR-PassSentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/ranjannsudhanshu/SR-PassSentinel/actions/workflows/ci.yml)

# 🔐 SR PassSentinel

**Password Risk Analyzer | SR CyberLabs**

SR PassSentinel is an educational Python and Streamlit application that helps users understand password strength, generate passwords, and check known breach exposure through a partial SHA-1 hash-prefix lookup.

## Preview

![SR PassSentinel dashboard](./Screenshot%202026-10-24%20012546.png)

## Features

- **Password strength analysis** — evaluates password characteristics and provides improvement guidance.
- **Password generator** — generates random passwords with a configurable length.
- **Breach awareness** — uses a partial SHA-1 hash-prefix lookup with an external breach-check service.
- **Security dashboard** — Streamlit interface with a dark cybersecurity theme.
- **Privacy-conscious design** — the application is not intended to store submitted passwords in a password database.

## Technology stack

- Python
- Streamlit
- SHA-1 hash-prefix lookup
- Custom CSS

## Project structure

```text
SR-PassSentinel/
├── app.py
├── password_checker.py
├── password_generator.py
├── breach_checker.py
├── requirements.txt
├── SECURITY.md
└── README.md
```

## Local Application URL\n\nAfter starting Streamlit with the command below, open **http://localhost:8501** in your browser. This address is available only on the computer running the app.\n\n## Installation

### 1. Clone the repository

```bash
git clone https://github.com/ranjannsudhanshu/SR-PassSentinel.git
cd SR-PassSentinel
```

### 2. Create and activate a virtual environment

**Windows Command Prompt:**

```cmd
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install and run

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Important security notes

- This is an educational tool; strength estimates are heuristic and do not guarantee password security.
- A negative breach lookup does not prove that a password has never been exposed.
- The optional breach check sends only a partial SHA-1 hash prefix to the external service; review that service's privacy documentation.
- Do not reuse an important personal password for testing.
- Never commit passwords, API keys, or user data.

## Quality checks

GitHub Actions runs a Python syntax check on pushes and pull requests. Dependabot is configured to check Python dependencies weekly.

## Roadmap

- Add automated tests for strength scoring and password generation.
- Document generator options and password policy assumptions.
- Add more detailed accessibility and usability guidance.

## Author

**Sudhanshu Ranjan** · **SR CyberLabs**

- GitHub: [@ranjannsudhanshu](https://github.com/ranjannsudhanshu)
- Repository: [SR-PassSentinel](https://github.com/ranjannsudhanshu/SR-PassSentinel)

---
*Built for password-security learning and awareness.*
