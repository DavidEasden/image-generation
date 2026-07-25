# image-generation Skill Installation

This skill can be installed by different AI agents, not only Codex. Before installing or using it, the agent must run these checks.

## 1. Check Local API Key Configuration

Check whether `scripts/config.toml` exists in this skill and includes `api_key`.

If the local API key is not configured, stop immediately and tell the user:


Do not continue installation until the user has configured the local API key.

## 2. Check For Duplicate Image Skills

Search the user's existing skills before installation.

Look for any other skill that provides AI image generation, text-to-image, image-to-image, image editing, or image API generation behavior.

If a duplicate or overlapping image-generation skill exists, stop immediately and tell the user which skill appears to overlap. Wait for the user to decide how to handle it before continuing.

## 3. Install

If both checks pass, install the `image-generation` skill normally in the target agent's skill directory.
