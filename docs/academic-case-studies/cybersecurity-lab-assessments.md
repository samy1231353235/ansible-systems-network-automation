# Defensive Network Traffic and File Integrity Analysis

Academic security lab · December 2, 2026

## Scope
An isolated Kali Linux 2026.2 / Docker 28.5.2 lab used three synthetic files and loopback-only transfers. No actual credentials or private data were collected. No external target or enterprise firewall was tested.

## Reported findings
| Transport | Observed confidentiality | Integrity check |
|---|---|---|
| HTTP POST with Base64 | Payload readable | SHA-256 matched |
| SCP over SSH | Encrypted payload; metadata observable | SHA-256 matched |
| Raw TCP | Payload readable | SHA-256 matched |

The report documents a 77-packet combined capture, Docker inspection, file comparison, and successful AES-256-CBC encryption/decryption using PBKDF2. CBC alone is not authenticated encryption; hashes must be compared against a trusted value.

| Representation | Size |
|---|---:|
| Original | 184 bytes |
| Base64 | 252 bytes |
| Gzip | 167 bytes |
| Gzip + Base64 | 227 bytes |

Encoding and compression are not confidentiality controls. Encryption does not hide all traffic metadata.

## Defensive takeaways
The report proposed (not deployed) alerts on unapproved HTTP transfers, anomalous SSH destinations/volumes and unexpected plaintext TCP traffic. Context, baselines, destination allowlists and false-positive review matter more than a port number alone.

No exploit scripts, raw captures, receiver code, credentials or real datasets are included. This is a public case study; a separate repository is planned.

Source: completed TP3 report, December 2, 2026, sections A–F. AI-assisted summary. No new lab execution was performed.