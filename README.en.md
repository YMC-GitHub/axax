# axax - M3U8 Video Downloader

## Introduction

axax is a lightweight M3U8 video download tool that supports multi-threaded downloading, AES-128 decryption, and intelligent Header management.

## Features

- 🚀 Multi-threaded downloading with configurable concurrency
- 🔐 Automatic detection and decryption of AES-128 encrypted videos
- 🎯 Intelligent Header management with multi-site support
- 📁 Automatic domain-based organization with `{domain}` placeholder
- 📊 Real-time progress display
- 🔄 Resumable download support

## Installation

### Linux/macOS

```bash
# Download binary
wget https://github.com/example/axax/releases/latest/download/axax-linux-amd64
chmod +x axax-linux-amd64
sudo mv axax-linux-amd64 /usr/local/bin/axax

# Verify installation
axax version
```

### Windows

Download `axax-windows-amd64.exe`, rename to `axax.exe`, and place it in your system PATH.

### Docker

```bash
docker build -f Dockerfile.axax -t axax .
docker run --rm axax version
```

## Quick Start

### Basic Download

```bash
# Download M3U8 video
axax download -u "https://example.com/video/index.m3u8"

# Specify output filename and threads
axax download -u "https://example.com/video/index.m3u8" -o myvideo -n 32

# Use custom headers
axax download -u "https://example.com/video/index.m3u8" -H "Referer: https://example.com"

# Load headers from file
axax download -u "https://example.com/video/index.m3u8" -hf headers.txt -s
```

### Smart Download (Recommended)

```bash
# Auto-detect Header and organize by domain
axax dada -u "https://example.com/video/index.m3u8" -sp "/downloads/{domain}"

# Specify Header file
axax dada -u "https://example.com/video/index.m3u8" -h mysite -o myvideo
```

## Command Options

### download Command

| Option | Description | Default |
|--------|-------------|---------|
| `-u, --url` | M3U8 URL (required) | - |
| `-o, --output` | Output filename | `movie` |
| `-n, --threads` | Download threads | `24` |
| `-sp, --save-path` | Save path | Current directory |
| `-r, --retry` | Retry count | `5` |
| `-t, --timeout` | Timeout (seconds) | `30` |
| `-H, --header` | Custom header (can be used multiple times) | - |
| `-hf, --header-file` | Header file path | - |
| `-s, --insecure` | Skip SSL verification | `false` |
| `--keep` | Keep TS files | Auto-cleanup |

### dada Command

| Option | Description | Default |
|--------|-------------|---------|
| `-u, --url` | M3U8 URL (required) | - |
| `-o, --output` | Output filename | `video` |
| `-n, --threads` | Download threads | `20` |
| `-h, --header` | Header filename | Auto-detect |
| `-sp, --save-path` | Save path (supports `{domain}`) | `/downloads/temp` |
| `-s, --insecure` | Skip SSL verification | `true` |
| `--no-overwrite` | Don't overwrite existing files | `false` |

## Header File Configuration

### File Format

```txt
# Comment line
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Accept: */*
Accept-Encoding: gzip, deflate, br
Referer: https://example.com/  # Inline comment
Origin: https://example.com
```

### File Locations

- Default: `/conf/header/header_xx.txt`
- Custom: `/conf/header/${name}.txt`
- Domain auto-match: `/conf/header/${domain}.txt`

### Search Order (dada command)

1. `/conf/header/${header_name}.txt`
2. `/conf/header/${domain}.txt`
3. `/conf/header/header_xx.txt`

## Usage Examples

### Domain-Based Organization

```bash
# Use {domain} placeholder for automatic organization
axax dada -u "https://site1.example.com/video.m3u8" -sp "/downloads/{domain}"
# File saved to: /downloads/site1.example.com/video.mp4

axax dada -u "https://site2.example.com/video.m3u8" -sp "/downloads/{domain}"
# File saved to: /downloads/site2.example.com/video.mp4
```

### Batch Download Script

```bash
#!/bin/bash
# batch_download.sh

URLS=(
    "https://site1.example.com/video1.m3u8"
    "https://site1.example.com/video2.m3u8"
    "https://site2.example.com/video.m3u8"
)

for url in "${URLS[@]}"; do
    name=$(basename "$url" .m3u8)
    axax dada -u "$url" -o "$name" -sp "/downloads/{domain}"
done
```

## Environment Variables

```bash
export AXAX_COOKIE="session=xxx"
export AXAX_SAVE_PATH="/downloads"
export AXAX_THREADS=32
```

## FAQ

### 1. SSL Certificate Verification Failed

```bash
# Use -s flag to skip verification
axax download -u "URL" -s
axax dada -u "URL" -s
```

### 2. Video Cannot Be Played

```bash
# Use ffmpeg to remux
ffmpeg -i video.mp4 -c copy -movflags +faststart fixed.mp4
```

### 3. How to View Download History

```bash
cat /downloads/temp/download_history.txt
cat /downloads/domain.example.com/download_history.txt
```

## Uninstall

```bash
sudo rm /usr/local/bin/axax
```

## License

MIT License Or Apache License 2.0

---

**Happy Downloading! 🎬**