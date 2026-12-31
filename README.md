# Kryptos

> ⚠️ Kryptos is an educational and experimental project.
> It is **not intended for production use**.

Kryptos is a personal project exploring cryptography, computer security and software engineering through the design of a cryptographic file container, an identity protocol and a flexible key management architecture.

The project emphasizes learning, modular design, documented specifications and critical security analysis.

---

## Philosophy

A secret between two is a secret of God, a secret among three is everybody's secret.

---

## Objectives

- Design an extensible cryptographic file container.
- Explore established cryptographic primitives.
- Design an independent cryptographic identity protocol.
- Explore identity authority, trust and recovery mechanisms.
- Support flexible cryptographic key access and management.
- Evaluate security properties through research and testing.
- Develop a maintainable and well-documented architecture.

---

## Architecture

Kryptos is organized around three main specifications.

| RFC | Description |
|-----|-------------|
| [RFC-KPT-0001](docs/RFC-KPT-0001.md) | Kryptos File Format |
| [RFC-KPT-0002](docs/RFC-KPT-0002.md) | Kryptos Identity Protocol |
| [RFC-KPT-0003](docs/RFC-KPT-0003.md) | Kryptos Cryptographic Key Management |

These specifications are under active development and remain subject to review and revision.

---

## Features

### Implemented

- Binary KPT container.
- Parser and serialization.
- Metadata fields.
- Modular algorithm interface.
- High-level Python API.
- Educational XOR algorithm.
- Unit and integration tests.

### Under Research or Development

- ChaCha20-Poly1305 authenticated encryption.
- Cryptographic identity journal.
- Identity authority and recovery governance.
- Identity conflict detection and resolution.
- Cryptographic key management.
- KeyAccessEntry architecture.

### Potential Future Extensions

- Additional cryptographic algorithms.
- Post-quantum cryptographic support.
- Command-line interface (CLI).
- Graphical user interface (GUI).

---

## Project Structure

```text
Kryptos/
├── docs/
│   ├── RFC-KPT-0001.md
│   ├── RFC-KPT-0002.md
│   ├── RFC-KPT-0003.md
│   ├── PROJECT-STATUS.md
│   ├── research/
│   ├── testing/
│   └── archive/
├── kryptos/
├── samples/
├── tests/
├── main.py
└── requirements.txt
```

| Directory | Purpose |
|-----------|---------|
| `docs/` | Project documentation and specifications |
| `docs/research/` | Research proposals and security analysis |
| `docs/testing/` | Validation requirements and scenarios |
| `kryptos/` | Python library |
| `samples/` | Development samples |
| `tests/` | Automated unit and integration tests |

---

## Development

Kryptos is currently developed in Python.

The project is at an experimental stage and does not yet provide a complete end-user application.

### Running Tests

From the repository root:

```sh
python3 -m unittest discover -s tests -v
```

---

## Security

Kryptos is an experimental learning and research project.

Its architecture and security properties have not been formally validated or independently audited.

The XOR implementation is provided for educational purposes only and MUST NOT be used to protect sensitive data.

Successful tests do not establish cryptographic security or complete specification conformance.

---

## Project Status

See [PROJECT-STATUS.md](docs/PROJECT-STATUS.md) for the current development phase, ongoing research, open questions, validation status and next steps.

---