# AutoVID — just an automated video creator via GitHub Actions

Generate a complete faceless YouTube Short with OpenCode in GitHub Actions. Each run asks for a video prompt and an OpenCode model, renders the video in the cloud, bundles the video/full project and assets into one ZIP, and uploads that ZIP as a workflow artifact.

## Run it

**FORK THIS REPO**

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

## The Catch

1. If Your fork is private, GitHub will bill you $0.74 (for 2h 10m)

2. if your fork is public, Anyone can see your actions (others cannot run unless with your permission as a contributor)

3. MODIFYING OPENCODE SUCH SO A MODEL IS BEING DOWNLOADED AND USED ON GITHUB SERVERS AS A PUBLIC FORK IS A VIOLATION OF GITHUB TERMS OF SERVICE AND WILL GET YOUR ACCOUNT SUSPENDED (don't worry, this report doesn't do that :) )

4. The runner is temporary, so setup and model downloads are repeated on each run. Jobs can run for up to six hours. The artifact is retained for 14 days.

5. Tokens are limited to 200k on some models per workflow (this is due to opencode models being ran for free on their cloud servers)

6. It takes 2 hours (prompt: what happens if GTA 6 is delayed the final second?) and 11 minutes (prompt: say hi for 1 second) (both use opencode/deepseek-v4.1-flash-free)
It depends on model, prompt, length, style






