techstarz101-social-media-postiz is a private automation repository designed to run an AI-driven, multi-channel social media workflow using Postiz (an open-source social media scheduling tool) and n8n.

It automates the creation, formatting, and cross-posting of content across multiple social platforms for Techstarz 101.

Core Functions & Architecture
Multi-Channel Broadcasting (n8n_postiz_multi_channel_broadcast.json, social_accounts.json): Connects to an n8n workflow to distribute content across different social platforms (such as Facebook, Bluesky, and X) using mapped account configurations.

Custom CLI & Platform Formatting (postiz_cli.py, fix_all_postiz_links.sh): Includes a Python command-line interface (making up 85.3% of the repo) that handles platform-specific formatting—such as automatically chunking long posts into threads for Bluesky and X, updating share links, and attaching default 9:16 vertical media.

AI Agent Instructions (SKILL.md, social_media_agent.md): Contains system prompts and skill definitions so an autonomous AI agent can operate the social media pipeline and execute posting tasks.

Self-Hosted Deployment (docker-compose.yml, .env.example): Provides the container configuration and environment templates required to spin up and run the stack locally or on a server.

Campaign Execution (techstarz101_sprint/): Houses specific content sprint assets or scripts tied to active Techstarz 101 marketing runs.
