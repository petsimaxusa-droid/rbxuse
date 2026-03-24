# Cookie Bot - Discord Bot

## Overview
Cookie Bot is a Discord bot designed to automate the process of monetizing Roblox cookies. It monitors a specified Discord channel for Roblox cookies, validates them, checks their Robux balance, and automatically submits qualifying cookies to RBXCrate. A core feature is its sophisticated proxy management system, which includes purchasing city-matched proxies from multiple providers (Spyderproxy, Oxylabs, ProxyEmpire, IPRoyal, BrightData) with a robust fallback chain and rapid proxy scanning to minimize 2FA issues during Robux sales. The bot aims to maximize efficiency and Robux acquisition for its users.

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## System Architecture
The bot is a Python 3.11 console application built with `discord.py`. Its entry point is `src/bot.py`. It includes an HTTP server on port 8080 for deployment health checks.

**Key Features:**
- **Cookie Processing**: Detects, validates, and checks Robux balance (min. 50 R$) from Discord messages/embeds.
- **Advanced Proxy Management**:
    - **Six-provider system**: Integrates Spyderproxy (primary), Budget Spyderproxy (secondary), Oxylabs, ProxyEmpire, IPRoyal, and BrightData for proxy acquisition.
    - **City-matched proxies**: Targets specific cities, states, or countries for proxy purchase based on cookie IP information.
    - **Fallback Chain**: Implements a comprehensive proxy fallback strategy (city → state → country → all available proxies → last resort) across all providers.
    - **Rapid Proxy Scanning**: Automatically tests unique proxy sessions for up to 20 seconds (city/state) or 30 seconds (country) when connectivity fails to find a working proxy.
    - **Uniform Provider Handling**: All providers (including ProxyEmpire) use the same 5-attempt + rapid scan pattern for consistency.
    - **Automatic State Lookup**: Uses geocoding API to determine state/region when not provided in embed.
    - **Proxy Connectivity Pre-testing**: Tests proxy connection before adding to RBXCrate to avoid dead proxies.
    - **Speed Filtering**: Rejects proxies responding slower than 3 seconds.
    - **BrightData Cities API Integration**: Uses API for accurate city/state targeting and caching.
    - **ProxyEmpire API Integration**: Uses Cities/Regions API (panel.proxyempire.io/api/v2) for verified city/region targeting with caching. Includes bandwidth monitoring with low-bandwidth warnings in `!proxies` command.
    - **Multi-Provider Bandwidth Monitoring**: Tracks bandwidth/balance for ALL 6 providers (Spyderproxy, Budget Spyderproxy, Oxylabs, ProxyEmpire, IPRoyal, BrightData) via their respective APIs. Background task checks every 5 minutes and sends 10 urgent spam DM alerts when any provider drops critically low (0.5 GB bandwidth or $2 balance). 30-minute cooldown per provider to prevent infinite spam.
- **RBXCrate Integration**: Submits cookies with matching proxies and manages proxy rotation.
- **Rate Management**: Persistent rate storage, supports automatic rate adjustment based on RBXCrate marketplace, with a configurable rate floor.
- **Data Export & Reporting**:
    - Automatic hourly and cumulative cookie exports via DM.
    - Manual `!export <hours>h` command.
    - Daily summary DM including cookie statistics, Robux totals, and proxy breakdown.
- **Notifications**: DMs to bot owner(s) for all actions, including submission results and market crash alerts.
- **Persistent Storage**: Uses `cookie_store.json` for cookies, `rate_config.json` for rates, and `cookie_hashes.json` for duplicate detection.
- **Owner Commands**: `!pause`, `!resume`, `!data`, `!stats`, `!setrate`, `!rates`, `!proxies`, `!cleanup`, `!balance`, `!account`, `!getproxy`, `!checkproxy`, `!help`.
- **Multi-Owner Support**: Supports primary and secondary owner IDs for command access and notifications.
- **Discord Intents**: Requires "Message Content Intent" enabled in Discord Developer Portal.

## External Dependencies
- **Discord API**: `discord.py` library for bot interaction.
- **RBXCrate API**: For cookie submission, proxy management, and market data.
- **IPRoyal**: Residential proxy provider.
- **BrightData**: Residential proxy provider.
- **Spyderproxy**: Primary residential proxy provider (password-based geo-targeting via geo.spyderproxy.com:12321).
- **Budget Spyderproxy**: Secondary residential proxy provider (username-based geo-targeting via budget.spyderproxy.com:9000).
- **Oxylabs**: Residential proxy provider.
- **ProxyEmpire**: Residential proxy provider.
- **Open-Meteo Geocoding API**: For automatic state/region lookup.
- **python-dotenv**: For loading environment variables.
- **requests**: For HTTP requests to various APIs.