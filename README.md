# AutoVID — Faceless Shorts on GitHub Actions

Generate a complete faceless YouTube Short with OpenCode in GitHub Actions. Each run asks for a video prompt and an OpenCode model, renders the video in the cloud, bundles the full project and assets into one ZIP, and uploads that ZIP as a workflow artifact.

## Run it

1. Open the **Actions** tab.
2. Select **Generate Faceless Short**.
3. Click **Run workflow**.
4. Enter:
   - **Prompt** — the topic or exact video brief. You can include a style such as Deep Dive 3D, Night File 3D, Stick Story, Paper Atlas, Inside Out, or Tall Tale.
   - **Model** — the OpenCode model ID in `provider/model` format, for example `anthropic/claude-sonnet-4-5` or `openai/gpt-5`. Use the exact ID supported by your provider.
5. Click **Run workflow** and wait for the job to finish.
6. Open the completed run and download the **faceless-shorts-output** artifact.

The ZIP contains the rendered MP4 plus the generated project, narration, captions, source files, review images and other assets.

## Configure your model provider

The model name selects the model; it does not authenticate you. Add the API key for the provider you choose:

1. Open **Settings → Secrets and variables → Actions**.
2. Click **New repository secret**.
3. Add the provider key using the matching name below.

| Provider | Secret name |
|---|---|
| Anthropic | `ANTHROPIC_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Google AI | `GOOGLE_API_KEY` or `GOOGLE_GENERATIVE_AI_API_KEY` |
| Gemini-compatible setup | `GEMINI_API_KEY` |
| Groq | `GROQ_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| Mistral | `MISTRAL_API_KEY` |
| xAI | `XAI_API_KEY` |
| OpenCode Zen | `OPENCODE_API_KEY` |

Only add the secret for the provider you intend to use. Never put API keys in the workflow inputs or commit them to the repository.

## What the workflow does

- Installs Node.js 22, Python 3.11, Google Chrome and FFmpeg.
- Installs OpenCode and the OpenCode-ready Faceless Shorts skill from [Ramshad-dev/faceless-shorts](https://github.com/Ramshad-dev/faceless-shorts).
- Runs the skill's setup script to install the local voice and word-timing models.
- Runs OpenCode non-interactively with your selected model and prompt. Starting the workflow counts as approval to build, so it does not pause for the skill's intermediate plan confirmation.
- Saves the complete project under `output/`, zips the generated videos and assets, and uploads one artifact.

The runner is temporary, so setup and model downloads are repeated on each run. Jobs can run for up to six hours. The artifact is retained for 14 days.

## Notes

- The skill is cloned from its OpenCode-compatible upstream repository at runtime; it is not copied into this repository.
- The generated video is not automatically published to YouTube or uploaded to any external service.
