Documentation for yt-dlp-ui. The sidebar lists the documentation for specific topics.

## Getting Started

- **[Quick Start Guide](Quickstart)** - Get up and running in 5 minutes
- **[Development Guide](Development)** - Architecture, API, and contributing

## Features & Operations

- **[Complete Feature List](Features)** - All implemented features
- **[CI/CD Guide](CI-CD-Guide)** - Pipeline setup and deployment
- **[CI/CD Pipeline Setup](CI-CD-Pipeline-Setup)** - Quick reference
- **[Security Configuration](Security-Config)** - Authentication and security

## Reference (Main Repository)

These files are maintained in the main repository for AI assistant context:

- [**Project State**](https://github.com/alexholliz/yt-dlp-ui/blob/main/PROJECT_STATE.md) - Current status, history, roadmap, and technical decisions
- [**Testing Checklist**](https://github.com/alexholliz/yt-dlp-ui/blob/main/TESTING_CHECKLIST.md) - Testing strategy and patterns
- [**CI/CD Checklist**](https://github.com/alexholliz/yt-dlp-ui/blob/main/CI_CD_CHECKLIST.md) - Pipeline status and deployment verification

## External Links

- [GitHub Repository](https://github.com/alexholliz/yt-dlp-ui)
- [Container Registry](https://github.com/alexholliz/yt-dlp-ui/pkgs/container/yt-dlp-ui)
- [Issue Tracker](https://github.com/alexholliz/yt-dlp-ui/issues)
- [CI/CD Actions](https://github.com/alexholliz/yt-dlp-ui/actions)

---

## What this project is

A self-hosted web UI for managing yt-dlp downloads with intelligent playlist handling.

## Features

- **Smart URL Handling**: Channels, playlists, single videos, and `/playlists` URLs
- **Intelligent Playlist Management**: Enumerate and selectively download playlists from channels
- **SponsorBlock Integration**: Skip or mark sponsored segments, intros, outros, and more
- **yt-dlp Profiles**: Reusable download configurations with presets
- **YouTube Data API v3**: Optional API key for faster channel enumeration
- **Flexible Organization**: Flat or playlist-organized directory structures  
- **Download Manager**: Queue system with progress tracking and retry functionality
- **Automatic Scheduling**: Periodic checking for new content
- **Cookie Support**: Manage cookies through UI for authenticated downloads
- **Advanced Options**: Full yt-dlp command line parameter support
- **Real-time Status**: Live download progress and queue monitoring
- **Modern UI**: Tabbed interface with dark theme

## License

MIT

## Credits

- Inspired by [Pinchflat](https://github.com/kieraneglin/pinchflat)
- Powered by [yt-dlp](https://github.com/yt-dlp/yt-dlp)