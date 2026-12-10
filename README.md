# ChatGPT desktop configuration example

This example contains a Codex configuration bundle for a public HTTPS endpoint. It disables native computer use, external browser use, and the in-app browser. It also limits approvals to `on-request` with user or automatic review, and allows only the `:read-only` and `:workspace` permission profiles, with `:workspace` as the default. The permission profile settings need Codex 0.138.0 or later.

## Publish the bundle

1. Create a GitHub repository. To use GitHub's raw file endpoint without sign-in, make the repository public.
2. Push this repository's `main` branch to GitHub. Keep the file at `codex/config/bundle`. Codex appends this path to the configured base URL.
3. Open the raw file URL in a private browser window. Confirm that it returns the JSON bundle without a sign-in.

The bundle is public when you publish it this way. Keep credentials and private settings out of it.

## Point the macOS profile at the repository

Replace `OWNER` with the GitHub user or organization that owns the repository. If you use a different repository name or branch, update the URL too.

```toml
[config_server]
base_url = "https://raw.githubusercontent.com/OWNER/chatgpt-config-example/main"
```

Encode this TOML as a single-line Base64 string. In a separate test profile, use that string as the value of the forced `requirements_toml_base64` preference under `com.openai.codex`. Use the server URL as the only requirement in the test profile so that you can check which settings the server supplies.

## Verify the test

Install the profile on a test Mac and restart the client. Where available, use `/debug-config` in Codex CLI to check the source of the requirements. Change a feature requirement on GitHub, let the client refresh its cache, and start a new session to check that it received the change.

OpenAI documents the configuration server for Codex CLI and desktop use. Verify enforcement separately in ChatGPT Business Work mode before you rely on it.

- [OpenAI configuration server guide](https://learn.chatgpt.com/docs/enterprise/configuration-server)
- [OpenAI macOS managed preferences](https://learn.chatgpt.com/docs/enterprise/managed-configuration#macos-managed-preferences-mdm)
