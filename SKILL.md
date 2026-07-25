---
name: image-generation
description: Use when the user has an AI image generation request, or any scenario that needs AI image generation.
---

# Image Generation

Use `scripts/image_generation.py` to generate or edit images with the configured image API.

Before generating or editing images, open `scripts/config.toml` and fill `api_key`:

```toml
api_key = "..."
```

Optional custom API settings are also in `scripts/config.toml`:

```toml
base_url = ""
DEFAULT_BASE_URL = "http://localhost:3000/v1"
DEFAULT_MODEL = "gpt-image-2"
```

The script reads settings from `scripts/config.toml`. It also has an `api_key = ""` fallback at the top of `scripts/image_generation.py`.

## Commands

- Text to image:

```bash
python3 scripts/image_generation.py generate --prompt "..."
```

- Image to image:

```bash
python3 scripts/image_generation.py edit --image input.png --prompt "..."
```

- Show resolved pixel sizes:

```bash
python3 scripts/image_generation.py sizes
```

## Parameters

- `--prompt`: Required generation or edit prompt.
- `--image`: Required for `edit`; repeat it for multiple input images.
- `--mask`: Optional mask image for `edit`.
- `--size`: Optional. Choose `1k`, `2k`, or `4k`. Requires `--ratio` when used.
- `--ratio`: Optional. Choose `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `16:9`, or `9:16`. Uses `1k` when passed without `--size`.

If neither `--size` nor `--ratio` is passed, the script sends `size: auto`.

Do not modify the user's prompt unless the user explicitly asks for prompt changes.

The script reads API settings from `scripts/config.toml` first, then falls back to `api_key` in `scripts/image_generation.py`. Final images are saved in `outputs/` under the current workspace directory.

After generating images, send the image files to the user in the conversation when a tool is available. Always send the full image paths to the user.
