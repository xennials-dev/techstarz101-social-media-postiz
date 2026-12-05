# Techstarz 101 — Sovereign Social Media & Postiz Automation Stack

An AI-driven, multi-channel social media publishing, vertical-video rendering, and campaign orchestration pipeline for **Techstarz 101** (`techstarz101.com`), powered by **Postiz**, **n8n**, **Hermes Agent**, and **MoviePy**.

---

## Core Architecture

- **Postiz Public API CLI ([`postiz_cli.py`](postiz_cli.py))**: Python CLI supporting `channels` discovery and `post` (`now`, `schedule`, `draft`, and `--dry-run`). Automatically splits long copy into platform-compliant threads (`x`, `bluesky`, `threads`, `pinterest`) and applies provider-specific settings (`tiktok`, `reddit`, `youtube`, `discord`, `instagram`, `linkedin-page`).
- **Multi-Channel Broadcast & Accounts ([`n8n_postiz_multi_channel_broadcast.json`](n8n_postiz_multi_channel_broadcast.json), [`social_accounts.json`](social_accounts.json))**: n8n webhook bridge and channel roster mapping across 10 connected networks.
- **Autonomous Agent Definitions ([`SKILL.md`](SKILL.md), [`social_media_agent.md`](social_media_agent.md))**: 6-stage execution instructions covering source ingestion, platform-native copy synthesis, asset prep, channel audit, dispatch, and verification.
- **Self-Hosted Stack ([`docker-compose.yml`](docker-compose.yml), [`.env.example`](.env.example))**: Docker Compose setup for `postiz-app` (`ghcr.io/gitroomhq/postiz-app:latest`), `postgres:17-alpine`, and `redis:7.2-alpine`.
- **Campaign Sprint Tooling ([`techstarz101_sprint/`](techstarz101_sprint/))**:
  - [`render_vertical_video.py`](techstarz101_sprint/render_vertical_video.py): Crops landscape/square clips to `1080×1920` (9:16 vertical) and overlays caption banners via MoviePy / Pillow.
  - [`obs_web_preview.py`](techstarz101_sprint/obs_web_preview.py): Local web approval monitor (`http://localhost:7875`) with 1-click multi-channel launch.
  - [`run_lead_swarm_demo.py`](techstarz101_sprint/run_lead_swarm_demo.py): End-to-end OBS Studio scene staging, Postiz draft creation, and Telegram/Odoo approval gate dispatcher.
  - [`TechStarz101-Complete-14-Day-Campaign.docx`](techstarz101_sprint/TechStarz101-Complete-14-Day-Campaign.docx): 14-day campaign playbook and copy deck.

---

## Media & Campaign Previews

### Visual Assets (`media/images/`)

| Hero Light Infographic | Hero Dark Concept | Hero Concept 2 |
| --- | --- | --- |
| ![Techstarz101 Hero Light Infographic](media/images/image_20261126_060401-change-the-techstarz101-hero-infographic-to-a-ligh.jpg) | ![Hero Pic](media/images/hero_pic.webp) | ![Hero Pic 2](media/images/hero_pic2.webp) |

| Lookaway Thumbnail | Story Visual | Brand Graphic |
| --- | --- | --- |
| ![Lookaway Thumbnail](media/images/lookaway_thumbnail.webp) | ![Story Image](media/images/story_image.webp) | ![Brand Graphic](media/images/2ee559f8-9b3d-46f9-9280-a01adf2a07e0.webp) |

<details>
<summary>Additional Campaign Reference Images (5)</summary>

| Asset | Preview |
| --- | --- |
| `watermarked_img_384123789060579023.jpg` | ![Reference 1](media/images/watermarked_img_384123789060579023.jpg) |
| `watermarked_img_6942875094876759853.jpg` | ![Reference 2](media/images/watermarked_img_6942875094876759853.jpg) |
| `watermarked_img_8518617421038300200.jpg` | ![Reference 3](media/images/watermarked_img_8518617421038300200.jpg) |
| `watermarked_img_10649059324287383215.jpg` | ![Reference 4](media/images/watermarked_img_10649059324287383215.jpg) |
| `watermarked_img_11732902441695312469.jpg` | ![Reference 5](media/images/watermarked_img_11732902441695312469.jpg) |

</details>

### Video Reels & Avatar Clips (`media/videos/`)

#### Vertical Social Render (`9:16` — `output_vertical.mp4`)

<video src="https://github.com/xennials-dev/techstarz101-social-media-postiz/raw/main/media/videos/output_vertical.mp4" controls width="360"></video>

#### Summary of Services (`summary_of_services.mp4`)

<video src="https://github.com/xennials-dev/techstarz101-social-media-postiz/raw/main/media/videos/summary_of_services.mp4" controls width="540"></video>

#### Social Media Automation (`social_media_automation.mp4`)

<video src="https://github.com/xennials-dev/techstarz101-social-media-postiz/raw/main/media/videos/social_media_automation.mp4" controls width="540"></video>

#### AI Employees (`AI_employees.mp4`)

<video src="https://github.com/xennials-dev/techstarz101-social-media-postiz/raw/main/media/videos/AI_employees.mp4" controls width="540"></video>

<details>
<summary>Full Video Library Index (26 MP4 Files)</summary>

| Category | File | Direct Video Link |
| --- | --- | --- |
| Vertical Social | `output_vertical.mp4` | [Play / Download](media/videos/output_vertical.mp4) |
| Service Reel | `summary_of_services.mp4` | [Play / Download](media/videos/summary_of_services.mp4) |
| Service Reel | `AI_employees.mp4` | [Play / Download](media/videos/AI_employees.mp4) |
| Service Reel | `Auto_Agents.mp4` | [Play / Download](media/videos/Auto_Agents.mp4) |
| Service Reel | `branding.mp4` | [Play / Download](media/videos/branding.mp4) |
| Service Reel | `business_consulting.mp4` | [Play / Download](media/videos/business_consulting.mp4) |
| Service Reel | `consulting.mp4` | [Play / Download](media/videos/consulting.mp4) |
| Service Reel | `discovery_call.mp4` | [Play / Download](media/videos/discovery_call.mp4) |
| Service Reel | `email_automation.mp4` | [Play / Download](media/videos/email_automation.mp4) |
| Service Reel | `local_server.mp4` | [Play / Download](media/videos/local_server.mp4) |
| Service Reel | `private_ai.mp4` | [Play / Download](media/videos/private_ai.mp4) |
| Service Reel | `real_estate.mp4` | [Play / Download](media/videos/real_estate.mp4) |
| Service Reel | `social_media_automation.mp4` | [Play / Download](media/videos/social_media_automation.mp4) |
| Generated Clip | `image_20261107_085522.mp4` | [Play / Download](media/videos/image_20261107_085522.mp4) |
| Generated Clip | `image_20261110_163251.mp4` | [Play / Download](media/videos/image_20261110_163251.mp4) |
| Generated Clip | `image_20261114_222125.mp4` | [Play / Download](media/videos/image_20261114_222125.mp4) |
| Avatar Reference | `true-face-and-outfit-reference---use-exactly-black.mp4` | [Play / Download](media/videos/true-face-and-outfit-reference---use-exactly-black.mp4) |
| Avatar Reference | `true-face-and-outfit-reference---use-exactly-black (1).mp4` | [Play / Download](media/videos/true-face-and-outfit-reference---use-exactly-black%20(1).mp4) |
| Avatar Reference | `true-face-and-outfit-reference---use-exactly-black (2).mp4` | [Play / Download](media/videos/true-face-and-outfit-reference---use-exactly-black%20(2).mp4) |
| Avatar Reference | `true-face-reference---black-man-early-40s-bald-sid.mp4` | [Play / Download](media/videos/true-face-reference---black-man-early-40s-bald-sid.mp4) |
| Avatar Reference | `true-face-reference---black-man-hustle-cap-forward.mp4` | [Play / Download](media/videos/true-face-reference---black-man-hustle-cap-forward.mp4) |
| Avatar Reference | `true-face-reference---black-man-hustle-cap-forward (1).mp4` | [Play / Download](media/videos/true-face-reference---black-man-hustle-cap-forward%20(1).mp4) |
| Avatar Reference | `true-face-reference---black-man-hustle-cap-forward (2).mp4` | [Play / Download](media/videos/true-face-reference---black-man-hustle-cap-forward%20(2).mp4) |
| Avatar Reference | `true-face-reference---black-man-hustle-cap-forward (3).mp4` | [Play / Download](media/videos/true-face-reference---black-man-hustle-cap-forward%20(3).mp4) |
| Avatar Reference | `true-face-reference---black-man-hustle-cap-forward (4).mp4` | [Play / Download](media/videos/true-face-reference---black-man-hustle-cap-forward%20(4).mp4) |
| Avatar Reference | `true-face-reference---use-face-exactly-black-man-b.mp4` | [Play / Download](media/videos/true-face-reference---use-face-exactly-black-man-b.mp4) |

</details>

---

## Setup & Quick Start

### 1. Python Environment (CLI & Vertical Video Renderer)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Verify the Postiz CLI in dry-run mode (no API key required):

```powershell
python postiz_cli.py channels --dry-run
python postiz_cli.py post --dry-run --type now --content "Techstarz 101 multi-channel sync check"
```

Render a 9:16 vertical social video from any source MP4:

```powershell
python techstarz101_sprint/render_vertical_video.py --input media/videos/summary_of_services.mp4 --output media/videos/output_vertical.mp4
```

Launch the local OBS Web Approval Preview (`http://localhost:7875`):

```powershell
python techstarz101_sprint/obs_web_preview.py
```

### 2. Environment Configuration

Copy `.env.example` to `.env`:

```powershell
Copy-Item .env.example .env
```

For live Postiz publishing (`postiz_cli.py`), set `POSTIZ_API_KEY` and `POSTIZ_BASE_URL` in `.env` (or `~/.hermes/.env`):
- Self-hosted local Docker: `http://127.0.0.1:5000/api/public/v1`
- Self-hosted VPS: `https://postiz.techstarz101.com/api/public/v1`
- Postiz Cloud: `https://api.postiz.com/public/v1`

### 3. Self-Hosted Postiz Stack (Requires Docker Desktop)

```powershell
docker compose up -d
```

Then open `http://localhost:5000` to connect your social channels and generate your `POSTIZ_API_KEY`.
