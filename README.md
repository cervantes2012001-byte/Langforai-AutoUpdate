# Langforai AutoUpdate

Langforai is a Traditional Chinese prompt-engineering plugin based on the LangGPT structured prompt framework.

## Upstream

- Framework: https://github.com/langgptai/LangGPT
- Upstream branch: `main`
- Local plugin source: `plugin/`
- Mirrored upstream reference material: `upstream/`

## Automation

GitHub Actions checks the upstream repository daily at 05:00 Asia/Taipei (21:00 UTC), and can also be run manually. When upstream content changes, it refreshes the selected reference material, validates the plugin manifest and skill metadata, commits the update, packages the plugin source, and creates a GitHub Release containing the ZIP artifact.

The GitHub workflow does **not** have a supported API to publish directly into ChatGPT Plugin Creator. The release ZIP is prepared for the Plugin Creator update operation; publishing the new plugin release remains a separate authenticated step unless OpenAI exposes a suitable publishing integration.

## License and attribution

Langforai's own source is maintained in this repository. Upstream LangGPT materials are mirrored for reference with attribution; consult the upstream repository's license and notices before redistributing any mirrored material.
