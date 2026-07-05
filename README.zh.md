# axax - M3U8 视频下载器

## 简介

axax 是一款轻量级的 M3U8 视频下载工具，支持多线程下载、AES-128 解密和智能 Header 管理。

## 特性

- 🚀 多线程下载，支持自定义并发数
- 🔐 自动识别并解密 AES-128 加密视频
- 🎯 智能 Header 管理，支持多站点配置
- 📁 按域名自动分类保存（`{domain}` 占位符）
- 📊 实时进度显示
- 🔄 断点续传

## 安装

### Linux/macOS

```bash
# 下载二进制文件
wget https://github.com/ymc-github/axax/releases/latest/download/axax-linux-amd64
chmod +x axax-linux-amd64
sudo mv axax-linux-amd64 /usr/local/bin/axax

# 验证安装
axax version
```

### Windows

下载 `axax-windows-amd64.exe`，重命名为 `axax.exe`，放入系统 PATH 目录。

### Docker

```bash
docker build -f Dockerfile.axax -t axax .
docker run --rm axax version
```

## 快速使用

### 基础下载

```bash
# 下载 M3U8 视频
axax download -u "https://example.com/video/index.m3u8"

# 指定文件名和线程数
axax download -u "https://example.com/video/index.m3u8" -o myvideo -n 32

# 使用自定义请求头
axax download -u "https://example.com/video/index.m3u8" -H "Referer: https://example.com"

# 从文件加载请求头
axax download -u "https://example.com/video/index.m3u8" -hf headers.txt -s
```

### 智能下载（推荐）

```bash
# 自动检测 Header 并按域名分类保存
axax dada -u "https://example.com/video/index.m3u8" -sp "/downloads/{domain}"

# 指定 Header 文件
axax dada -u "https://example.com/video/index.m3u8" -h mysite -o myvideo
```

## 命令参数

### download 命令

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `-u, --url` | M3U8 地址 (必需) | - |
| `-o, --output` | 输出文件名 | `movie` |
| `-n, --threads` | 下载线程数 | `24` |
| `-sp, --save-path` | 保存路径 | 当前目录 |
| `-r, --retry` | 重试次数 | `5` |
| `-t, --timeout` | 超时时间(秒) | `30` |
| `-H, --header` | 自定义请求头 (可多次使用) | - |
| `-hf, --header-file` | 请求头文件路径 | - |
| `-s, --insecure` | 跳过 SSL 验证 | `false` |
| `--keep` | 保留 TS 文件 | 自动清除 |

### dada 命令

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `-u, --url` | M3U8 地址 (必需) | - |
| `-o, --output` | 输出文件名 | `video` |
| `-n, --threads` | 下载线程数 | `20` |
| `-h, --header` | Header 文件名 | 自动检测 |
| `-sp, --save-path` | 保存路径 (支持 `{domain}`) | `/downloads/temp` |
| `-s, --insecure` | 跳过 SSL 验证 | `true` |
| `--no-overwrite` | 不覆盖已存在文件 | `false` |

## Header 文件配置

### 文件格式

```txt
# 注释行
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Accept: */*
Accept-Encoding: gzip, deflate, br
Referer: https://example.com/  # 行尾注释
Origin: https://example.com
```

### 文件位置

- 默认: `/conf/header/header_xx.txt`
- 自定义: `/conf/header/${name}.txt`
- 域名自动匹配: `/conf/header/${domain}.txt`

### 查找顺序（dada 命令）

1. `/conf/header/${header_name}.txt`
2. `/conf/header/${domain}.txt`
3. `/conf/header/header_xx.txt`

## 使用示例

### 按域名分类保存

```bash
# 使用 {domain} 占位符自动分类
axax dada -u "https://site1.example.com/video.m3u8" -sp "/downloads/{domain}"
# 文件保存到: /downloads/site1.example.com/video.mp4

axax dada -u "https://site2.example.com/video.m3u8" -sp "/downloads/{domain}"
# 文件保存到: /downloads/site2.example.com/video.mp4
```

### 批量下载脚本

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

## 环境变量

```bash
export AXAX_COOKIE="session=xxx"
export AXAX_SAVE_PATH="/downloads"
export AXAX_THREADS=32
```

## 常见问题

### 1. SSL 证书验证失败

```bash
# 使用 -s 参数跳过验证
axax download -u "URL" -s
axax dada -u "URL" -s
```

### 2. 视频无法播放

```bash
# 使用 ffmpeg 重新封装
ffmpeg -i video.mp4 -c copy -movflags +faststart fixed.mp4
```

### 3. 如何查看下载历史

```bash
cat /downloads/temp/download_history.txt
cat /downloads/domain.example.com/download_history.txt
```

## 卸载

```bash
sudo rm /usr/local/bin/axax
```

## 许可证

MIT License Or Apache License 2.0

---

**Happy Downloading! 🎬**