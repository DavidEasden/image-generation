# Image Generation

一个基于 AI API 的命令行图片生成工具，支持文生图和图生图（图片编辑）。

## 功能

- **文生图** (`generate`)：根据文字描述生成图片
- **图生图** (`edit`)：基于一张或多张输入图片生成新图片
- 支持多种分辨率（1K / 2K / 4K）和宽高比（1:1、16:9、3:4 等）
- 自动保存图片到 `outputs/` 目录

## 前置要求

- Python 3.7+
- 一个兼容 OpenAI 图片 API 的服务端地址和 API key

## 安装

```bash
# 克隆仓库
git clone https://github.com/DavidEasden/image-generation.git
cd image-generation
```

无需安装第三方依赖，全部使用 Python 标准库。

## 配置

编辑 `scripts/config.toml`，填入你的 API 信息：

```toml
api_key = "sk-xxx"                     # 你的 API key
base_url = "http://localhost:3000/v1"   # API 服务地址（为空时使用 DEFAULT_BASE_URL）
```

> ⚠️ 如果服务端使用 HTTP 而非 HTTPS，请务必在 `base_url` 或 `DEFAULT_BASE_URL` 中使用 `http://`，否则会报 SSL 错误。

## 使用

### 文生图

```bash
python3 scripts/image_generation.py generate --prompt "一只可爱的猫"
```

指定尺寸和比例：

```bash
python3 scripts/image_generation.py generate \
  --prompt "科幻城市，黄昏" \
  --size 2k \
  --ratio 16:9
```

### 图生图（编辑）

```bash
python3 scripts/image_generation.py edit \
  --image input.png \
  --prompt "把背景改成沙滩"
```

多张输入图片 + 可选的蒙版：

```bash
python3 scripts/image_generation.py edit \
  --image photo1.png \
  --image photo2.png \
  --mask mask.png \
  --prompt "合并两张图片"
```

### 查看可用的分辨率

```bash
python3 scripts/image_generation.py sizes
```

输出示例：

```json
{
  "1k": {
    "1:1": "1024x1024",
    "16:9": "1280x720",
    ...
  },
  ...
}
```

## 参数说明

| 参数 | 说明 | 必填 |
|------|------|------|
| `--prompt` | 图片描述文字 | 是 |
| `--image` | 输入图片路径（edit 命令，可重复） | edit 命令必填 |
| `--mask` | 蒙版图片路径 | 否 |
| `--size` | 尺寸档位：`1k`、`2k`、`4k` | 否（与 `--ratio` 搭配使用） |
| `--ratio` | 宽高比：`1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`16:9`、`9:16` | 否 |

未指定 `--size` 和 `--ratio` 时，使用 `auto` 由 API 自动决定尺寸。

## 输出

生成的图片保存在当前目录的 `outputs/` 文件夹中，文件名格式为 `YYYYMMDD_HHMMSS.png`。
