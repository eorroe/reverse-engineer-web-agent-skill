# Reverse Engineer Any Website

A structured skill definition that provides a systematic workflow for reverse engineering any website URL. It covers HTML/CSS extraction, JavaScript deobfuscation, browser automation, API traffic interception, web scraping, and archive handling using curated open-source tools.

## What This Skill Provides

This skill is a guide for intermediate developers who need to analyze websites in depth. It does not implement a custom tool itself; instead, it synthesizes 80+ open-source repositories into a repeatable methodology. You can use it to:

- Extract complete HTML/CSS structure from static or dynamic sites
- Analyze and deobfuscate JavaScript from live pages
- Discover undocumented APIs from network traffic
- Automate browser interactions for dynamic SPAs
- Archive sites for offline analysis
- Scrape data from anti-bot protected sites

## How the Skill Works

The workflow is organized into four stages:

1. **Classify** the target website by type (static, SPA, obfuscated JS, authenticated, anti-bot protected, archive-needed).
2. **Select** the appropriate toolchain based on that classification.
3. **Execute** the workflow with concrete commands and scripts.
4. **Analyze** the extracted data and document findings.

For each stage, the skill recommends specific tools and provides exact setup and usage commands.

## Prerequisites

Before using this skill, install the required runtimes:

- Node.js 22.x or 24.x
- Python 3.10+
- Go 1.22+
- Rust 1.75+
- Java 17+
- Git
- Chrome/Chromium

Optional dependencies include Docker Compose, mitmproxy, and pnpm.

## When to Use This Skill

Use this skill when you need to:
- Clone or scrape a website
- Reverse engineer a web application
- Analyze obfuscated JavaScript
- Discover undocumented APIs
- Archive a site for offline review
- Bypass anti-bot protections for testing

## Tool Coverage

The skill references tools across multiple categories:

- **HTML/CSS extraction and cloning**
- **Browser automation and control frameworks**
- **JavaScript deobfuscation and unpacking**
- **API reverse engineering and traffic capture**
- **Web scraping and crawling**
- **Archive and DOM analysis**

Each tool section includes installation commands and basic usage examples.

## Structure

The skill is defined in a single `SKILL.md` file with the following sections:

- Overview
- Prerequisites
- When to Use This Skill
- How It Works (Step 1-4)
- Tool Selection Criteria
- Best Practices
- Limitations
- Security & Safety Notes
- Common Pitfalls
- Tool Setup Reference
- Related Skills