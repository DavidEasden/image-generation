# Image Generation

A command-line image generation tool powered by AI API. Supports text-to-image and image-to-image (edit) workflows.

## Features

- **Text to Image** (`generate`): Create images from text descriptions
- **Image to Image** (`edit`): Generate new images from one or more input images
- Multiple resolution tiers (1K / 2K / 4K) and aspect ratios (1:1, 16:9, 3:4, etc.)
- Auto-saves images to `outputs/` directory

## Prerequisites

- Python 3.7+
- An API endpoint and key compatible with the OpenAI image API

## Installation

```bash
git clone https://github.com/DavidEasden/image-generation.git
cd image-generation
```

No third-party dependencies are required — only the Python standard library is used.

## Configuration

Edit `scripts/config.toml` with your API credentials:

```toml
api_key = "sk-xxx"                     # Your API key
base_url = "http://localhost:3000/v1"   # API server URL (falls back to DEFAULT_BASE_URL when empty)
```

> ⚠️ If your server uses HTTP instead of HTTPS, make sure `base_url` or `DEFAULT_BASE_URL` uses `http://`, otherwise an SSL error will occur.

## Usage

### Text to Image

```bash
python3 scripts/image_generation.py generate --prompt "a cute cat"
```

Specify size and aspect ratio:

```bash
python3 scripts/image_generation.py generate \
  --prompt "a futuristic city at dusk" \
  --size 2k \
  --ratio 16:9
```

### Image to Image (Edit)

```bash
python3 scripts/image_generation.py edit \
  --image input.png \
  --prompt "change the background to a beach"
```

Multiple input images with an optional mask:

```bash
python3 scripts/image_generation.py edit \
  --image photo1.png \
  --image photo2.png \
  --mask mask.png \
  --prompt "merge these two images"
```

### List Available Resolutions

```bash
python3 scripts/image_generation.py sizes
```

Example output:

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

## Parameters

| Parameter | Description | Required |
|-----------|-------------|----------|
| `--prompt` | Text prompt describing the image | Yes |
| `--image` | Input image path (for `edit`, repeatable) | Required for `edit` |
| `--mask` | Mask image path | No |
| `--size` | Resolution tier: `1k`, `2k`, `4k` | No (requires `--ratio`) |
| `--ratio` | Aspect ratio: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `16:9`, `9:16` | No |

When neither `--size` nor `--ratio` is specified, the API decides the size automatically.

## Output

Generated images are saved in the `outputs/` folder of the current working directory. File names use the format `YYYYMMDD_HHMMSS.png`.
