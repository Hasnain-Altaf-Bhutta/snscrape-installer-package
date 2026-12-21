<div align="center">

# snscrape

**Installation guide and setup notes for the snscrape social media scraper**

![Guide](https://img.shields.io/badge/Guide-Unofficial-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Python%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20macOS-informational)

</div>

---

snscrape is a Python tool for scraping social networking services such as Twitter/X, Instagram, Facebook and Reddit without needing official API keys. This repository collects installation guidance and setup notes for developers and data researchers.

> **Unofficial guide repository:** This repository is an independent guide maintained for learning purposes. It is not affiliated with the original developers or trademark owners. For full guides and updates, visit [snscrape](https://snscrape.com/).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [How to Use](#how-to-use)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Links](#links)
- [Disclaimer](#disclaimer)

## Overview

snscrape is a Python tool for scraping social networking services such as Twitter/X, Instagram, Facebook and Reddit without needing official API keys. This repository collects installation guidance and setup notes for developers and data researchers.

## Features

- Scrape profiles, searches, hashtags and threads
- No official API key required
- Export results to JSON and CSV
- Works as a command-line tool or Python library
- Useful for research and data collection

## Quick Start

1. Install Python 3.8 or newer.
2. Install snscrape from the website below or with pip.
3. Run your first scrape from the command line.
4. Export the results to JSON or CSV.

Full details are in the [Installation Guide](docs/installation.md).

## How to Use

- Choose the service and scraper you need, for example a user profile or a hashtag search.
- Limit the number of results while testing.
- Save output to a file for analysis in Python, Excel or a database.

See the [Usage Guide](docs/usage.md) for more detail.

## Documentation

| Guide | Description |
| --- | --- |
| [Installation](docs/installation.md) | Step-by-step setup |
| [Usage](docs/usage.md) | Everyday use and tips |
| [FAQ](docs/faq.md) | Common questions, answered |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common problems |

## FAQ

**Do I need an API key?**
No. snscrape works without official API credentials, though services may rate-limit heavy use.

**Which services are supported?**
Twitter/X, Instagram, Facebook, Reddit, Telegram and others, depending on version.

**Is scraping allowed?**
Always follow each platform's terms of service and local law when collecting data.

More answers are in the [FAQ](docs/faq.md).

## Troubleshooting

- **ModuleNotFoundError:** Reinstall dependencies in the same Python environment you run snscrape from.
- **No results returned:** Check the username/query spelling and whether the account is public.
- **Rate limited:** Slow down requests and reduce the result limit.

## Links

- [snscrape](https://snscrape.com/) — guide website

## Disclaimer

This is an independent educational guide. All trademarks and software belong to their respective owners. Always download software from official sources and follow the applicable terms and local laws.
