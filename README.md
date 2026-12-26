# BkmzCh

**Full-Stack, DevOps & Applied AI Automation Engineer**

Building pragmatic, security-first automation around legacy ERP systems, self-hosted Linux infrastructure, and applied LLM / computer vision pipelines.

- **Live Portfolio & AI Sandbox:** [bkmzc.com](https://bkmzc.com)
- **Interactive AI Brief Canvas:** [bkmzc.com/brief](https://bkmzc.com/brief)
- **Availability:** Remote / Contract / Project-based (Armenia, CIS, Global)
- **Collaboration:** Async & text-first (Russian: Native; English: Basic / Technical with AI-assisted written communication)
- **Contact:** [bkmzch@gmail.com](mailto:bkmzch@gmail.com) | Telegram: [@fell1x](https://t.me/fell1x)

---

## Tech Stack

- **Backend & Data:** Python 3.11/3.12 (`FastAPI`, `Uvicorn`, `Pydantic v2`, `SQLAlchemy 2 Async`, `asyncpg`, `Alembic`, `uv`), PostgreSQL 15/16 (`pg_trgm`, `WAL-G` to S3/Cloudflare R2), SQLite (WAL), SQLCipher, Argon2id (RBAC), 1C:Enterprise HTTP Services & Extensions (`BSL`), IMAP (`imap-tools`), PDF/Office/Media (`pypdf`, `pdfplumber`, `PyMuPDF`, `pikepdf`, `fpdf2`, `ReportLab`, `python-docx`, `openpyxl`, `xlrd`, `pandas`, `Pillow`, `pillow-heif`, `exiftool`, headless LibreOffice), Telegram Bots (`python-telegram-bot v20+`, `pyTelegramBotAPI`, WebApp SDK).
- **Frontend:** React 18/19, TypeScript 5, JavaScript (ES6+), Vite, Tailwind CSS v3/v4, React Router v7, Axios, PWA (Service Workers, Web Push VAPID), `MediaRecorder`, Markdown/Mermaid rendering, Nginx SPA.
- **Infrastructure & DevOps:** Linux (Ubuntu 24.04, Debian, Alpine, LUKS USB-key encryption), Bash, `systemd`, Docker & Compose (multi-stage, BuildKit, non-root `read_only`, VPN sidecars), Proxmox VE (2-node Corosync cluster, LXC, Intel iGPU `/dev/dri`, ZFS Mirror & RAIDZ1, NFSv3), Ansible & Vault (40+ playbooks), Traefik v3 (Wildcard TLS), CrowdSec (centralized LAPI), `nftables`, `iptables`, OpenVPN (`Easy-RSA`, CCD, `tls-crypt`), WireGuard, Xray, Postfix/OpenDKIM, CUPS/Avahi/ZPL, eSCL, Cloudflare R2/DNS, `rclone`.
- **AI & Automation:** Google Gemini API (`google-genai`, `gemini-2.5-flash` / `3.1-pro`), Agentic Tool Use / Function Calling over PostgreSQL, Agentic CLI/IDE Workflows (`Antigravity CLI`, `VS Code Remote-SSH`), Structured JSON Outputs, Prompt-Injection Defense, custom Model Context Protocol (MCP) servers, Multimodal Vision, self-hosted Faster-Whisper STT (`speaches`, `large-v3-turbo` int8), Computer Vision (`YOLO11n` + Intel OpenVINO iGPU), Audio DSP (`Silero VAD` ONNX, `SciPy STFT`, `ffmpeg` RTSP), Playwright.

---

## Hybrid Ecosystem Overview (Anonymized)

```mermaid
flowchart LR
    subgraph Users["Clients & Operations"]
        Web["Web / Mobile Users"]
        TG["Telegram Bots & WebApps"]
    end

    subgraph Edge["Cloud Edge & Security"]
        Traefik["Traefik v3 + CrowdSec LAPI"]
        VPN["OpenVPN / WireGuard Gateway"]
        VPS["Cloud VPS Fleet (Ansible IaC)"]
        R2["Offsite Backups (WAL-G / R2 / Drive)"]
    end

    subgraph OnPrem["On-Premises Proxmox VE Cluster"]
        DMZ["Zero-Trust DMZ (AI Sandbox / Brief)"]
        Apps["Self-Hosted Apps & InfraOps PWA"]
        EdgeAI["Edge CV / Audio (YOLO11n + Whisper)"]
        Print["PrintTunnel on Bare Linux / Orange Pi Zero"]
        Storage["ZFS Mirror + RAIDZ1 Archive"]
    end

    Web --> Traefik
    TG --> VPS
    Traefik --> VPN
    VPN --> DMZ
    VPN --> Apps
    VPN --> Print
    Apps --> Storage
    EdgeAI --> Storage
    VPS --> R2
```

---

## Featured Open-Source Repositories

| Repository | Category | Summary |
| :--- | :--- | :--- |
| [**proxy-ovpn**](https://github.com/BkmzCh/proxy-ovpn) | DevOps / NetOps | Zero-trust NAT-traversal & reverse-proxy gateway (`OpenVPN + Traefik v3 + CrowdSec bouncer + nftables` + Bash CLI) solving CGNAT/gray-IP constraints, bundling the [`clients/printtunnel`](https://github.com/BkmzCh/printtunnel) submodule for centralized legacy printing on bare Linux hosts (e.g., Orange Pi Zero). |
| [**cable-vision-bot**](https://github.com/BkmzCh/cable-vision-bot) | Applied AI / Telegram | Multimodal Gemini 2.5 Flash Vision Telegram bot validating industrial cable tags and invoices with batch SQLite queuing and XLSX/PDF/DOCX reporting. |
| [**exif-stripper**](https://github.com/BkmzCh/exif-stripper) | Security / FastAPI | Self-hosted metadata removal service and REST API for JPEG/PNG/WebP/HEIC with Pillow rebuild and `exiftool` verification in a non-root Docker container. |
| [**vpn-lan-dropbox**](https://github.com/BkmzCh/vpn-lan-dropbox) | Security / Zero-Trust | Zero-dependency chunked HTTPS uploader restricted strictly to OpenVPN `tun0` via netns `iptables`, feeding a quota-ready LAN-only SMB2/3 share. |

---

## Private Production Systems (Architecture Walkthroughs Available)

- **Warehouse Operations & ERP Companion Platform (`v2.5.3`):** FastAPI, React 19, PostgreSQL 15, `WAL-G` to R2 (~10,250 LOC, 20 tables) handling 1,580+ orders, 2,800+ IMAP emails, binary 1C MOXCEL parsing, LibreOffice PDF merging, and CUPS/ZPL label printing.
- **InfraOps Dashboard & Edge Telemetry Collector:** Mobile-first React PWA + FastAPI (~10,500 LOC) monitoring Proxmox VE, LXC lifecycle, VPS billing/traffic APIs, Traefik, CCTV/ISAPI, RDAP, and predictive SMART metrics with Web Push (VAPID) and Telegram alerting.
- **1C ERP Migration CI/CD & MCP Pipeline:** Custom MCP server + SQLite metadata/BSL index (`1.11 GB → 16.7 MB`, ~13.5s re-indexing) with PowerShell/SSH runner reaching a ~73s Git-to-test-API smoke cycle.
- **Edge CV & Audio Analytics:** Autonomous `YOLO11n` (Intel OpenVINO iGPU) + `ffmpeg` RTSP ring buffer + `Silero VAD` / `SciPy STFT` + local `Faster-Whisper` transcription pipeline (269 recorded events).
