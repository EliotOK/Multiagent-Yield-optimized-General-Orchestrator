# MYGO

![GPT directs the team with a megaphone while DeepSeek carries notes, GLM codes, Gemini draws and Kimi reviews.](docs/images/mygo-cover.png)

[简体中文](README.md)

MYGO is a Codex plugin for working with several models in one chat. When a test fails, DeepSeek can find the error, GLM can draft a fix, and Luna can apply it. The Codex model you’re talking to assigns the work, checks the result, and reports back.

## Install

Open Codex on the computer where you want to use MYGO and send this message:

> Install and configure the MYGO plugin from the GitHub repository EliotOK/Multiagent-Yield-optimized-General-Orchestrator. Check for an existing Magpie installation and local provider keys first. Tell me when I need to enter a key or restart Codex. Once it’s ready, ask a native DeepSeek subagent in this chat to calculate 17 × 23.

Guided setup supports Windows x64 with a recent Codex Desktop release and Python 3.11 or later. Enter keys in the local password window. To verify the setup, open **DeepSeek’s child chat** and look for its answer, **391**. On macOS and Linux, configure Magpie manually first. [Manual setup and routing guide](mygo/references/model-routing.md)

<details>
<summary>Install or update from the terminal</summary>

```powershell
codex plugin marketplace add EliotOK/Multiagent-Yield-optimized-General-Orchestrator
codex plugin add mygo@mygo
```

Reopen Codex and send `$mygo open MYGO settings`. Follow the panel prompts to connect your providers and enable native subagents. On Windows, MYGO checks the local Magpie gateway at plugin startup and starts it if needed.

</details>

**Updating MYGO**　On 0.3.12, open MYGO settings, click **检查更新** (Check for updates), then **更新 MYGO** (Update MYGO). Restart Codex after installation. Starting with 0.3.13, the plugin checks GitHub in the background at startup, with at most one successful check per day per Codex profile. A desktop notification announces each newer version once. You can also check manually or run `codex plugin marketplace upgrade mygo`.

If Codex cannot connect to `127.0.0.1:3425` after setup, open Magpie Desktop. With only the CLI installed by MYGO, run `& "$env:LOCALAPPDATA\MYGO\bin\magpie.exe" serve` in PowerShell. Keep it running and retry Codex. [Magpie gateway troubleshooting](https://usemagpie.ai/docs/agent-drift)

## Use it in a chat

Start a request with `$mygo`. Let Codex choose the team, or name the models you want:

> $mygo A test started failing after the last update. Have DeepSeek find the first error in this public test log, GLM suggest the smallest fix, and Luna apply it and rerun the test. Tell me what broke and whether the fix worked.

By default, **DeepSeek** searches logs and sources, **GLM** drafts code, **Luna** edits files and runs tests, **Kimi** plans and reviews, and **Gemini** writes and gives design feedback. To change a model or its role, send `$mygo open MYGO settings`, make your selections under **模型与分工**, and click **保存分工**.

To use another provider such as Qwen, open **供应商密钥**, choose **添加供应商**, and refresh the panel after adding your key. Pick a connected model for a role and sync the selected models when prompted.

The role picker shows synced models by default. To use a new model, click **刷新模型列表** under its provider, then **显示更多型号** in the roles section. Pick the model and sync it when prompted. **同步 Codex 模型菜单** writes the chat picker with the built-in Codex models and synced models available in MYGO. Built-in Codex models come first, followed by external models grouped by provider with newer versions first. Codex loads the new list when it next starts.

To pin the recommendations on this device, list synced model IDs for each provider in `mygo/recommended-models.json` under the Codex configuration directory. The array sets the order within that provider.

External models receive the material assigned to them. To limit what you share, say so in the request, for example “Send only this log excerpt to DeepSeek.”

[Legacy PowerShell workflow](mygo/references/legacy-workflow.md) · [Report a security issue](SECURITY.md) · [Code license](LICENSE)

AI-generated cover illustration based on [ZipZipPipe’s AI character series](https://www.bilibili.com/opus/1233069202138464289). The original DeepSeek whale character was created by 上善无形.

## License

The [custom license](LICENSE) permits commercial use. Only Anthropic, PBC needs prior written authorization from the copyright holder to use covered material, directly or through others acting on its behalf, for commercial AI training, knowledge distillation or other model improvement (including fine-tuning). Independent use by its customers is unaffected. Third-party terms remain in effect.
