<div align="center">

<a href="https://github.com/0xTimQ/free-lovable">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="free-lovable: a free, open-source app that builds React apps from chat, an alternative to Lovable" src="assets/banner-dark.png" width="100%">
  </picture>
</a>

<br/>

[![Cost](https://img.shields.io/badge/the_app-$0-111111?style=flat-square)](#-what-is-this)
[![Runs_in](https://img.shields.io/badge/Runs_in-your_browser-1F1E1D?style=flat-square)](#-step-1-check-what-you-have)
[![License](https://img.shields.io/badge/license-MIT-111111?style=flat-square)](#-license--disclaimer)
[![Stars](https://img.shields.io/github/stars/0xTimQ/free-lovable?style=flat-square&logo=github&color=111111)](https://github.com/0xTimQ/free-lovable/stargazers)
[![Checked](https://img.shields.io/badge/checked-2026--12--16-111111?style=flat-square)](#-license--disclaimer)

[![Follow @0xTimQ](https://img.shields.io/badge/Follow-@0xTimQ-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=0xTimQ)

<sub>⭐ If this saves you time, star the repo so others can find it, and follow <a href="https://x.com/0xTimQ">@0xTimQ</a> for new free AI tools.</sub>

**Unofficial community guide. Not a Lovable product and not affiliated with Lovable.**

</div>

---

## 📌 What is this?

A step-by-step setup guide for a free and open-source **app that builds React apps from chat**. You describe what you want, or point it at a website, and it writes and runs the React code in a sandbox you can see live. This repo does not contain the app's code: you install it from its original source, and the guide just makes that easy.

| | |
|---|---|
| **What it does** | Chats with an AI model to build and edit React apps, and can recreate a website as a React app |
| **Runs on** | Your own computer, opened in the browser at localhost:3000 |
| **Needs** | Node.js, a Firecrawl API key, one model provider key, and a sandbox (Vercel or E2B) |
| **App license** | MIT |
| **Cost** | The app is **$0**. Firecrawl, the model provider and the sandbox have their own free tiers or usage pricing |

**Why look at it?**
- 💸 **Free app:** open source, no subscription for the app itself
- 💬 **Chat to build:** ask for changes in plain words
- 🔁 **Clone a site:** give it a URL and it recreates the site as a React app
- 🧠 **Pick your model:** Gemini, Anthropic, OpenAI or Groq

## ⚡ The short version

```bash
git clone https://github.com/firecrawl/open-lovable.git
cd open-lovable
pnpm install
```

Add a `.env.local` file with your Firecrawl key, one model key and your sandbox settings (see Step 3), then:

```bash
pnpm dev
```

Open http://localhost:3000.

## ✅ Step 1: Check what you have

| Need | Check it |
|---|---|
| Node.js and a package manager | `node --version`, plus pnpm, npm or yarn |
| A Firecrawl API key | Required, from [firecrawl.dev](https://firecrawl.dev) |
| One model provider key | Gemini, Anthropic, OpenAI or Groq |
| A sandbox | Vercel (default) or E2B |

## 📥 Step 2: Install the app

```bash
git clone https://github.com/firecrawl/open-lovable.git
cd open-lovable
pnpm install  # or npm install / yarn install
```

## 🔑 Step 3: Add your keys

Create a file named `.env.local` in the `open-lovable` folder:

```env
FIRECRAWL_API_KEY=your_firecrawl_api_key

# one of these
GEMINI_API_KEY=your_gemini_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key

# sandbox: Vercel (default) or E2B
SANDBOX_PROVIDER=vercel
VERCEL_OIDC_TOKEN=auto_generated_by_vercel_env_pull
# or
# SANDBOX_PROVIDER=e2b
# E2B_API_KEY=your_e2b_api_key
```

For the Vercel sandbox in development, the original README says to run `vercel link` and then `vercel env pull` to get the token. A Vercel personal access token also works.

## 🚀 Step 4: Run it

```bash
pnpm dev
```

Open http://localhost:3000, describe the app you want or paste a website URL, and watch it build in the sandbox.

## 🧯 Troubleshooting

| Problem | What it means | Fix |
|---|---|---|
| The app cannot read a site | The Firecrawl key is missing or wrong | Check `FIRECRAWL_API_KEY` in `.env.local` |
| No model answers | No provider key is set | Add one of the Gemini, Anthropic, OpenAI or Groq keys |
| The preview sandbox does not start | Sandbox settings are missing | Set up Vercel (`vercel link`, `vercel env pull`) or switch to E2B with `E2B_API_KEY` |
| Changes to keys do nothing | The dev server was already running | Restart `pnpm dev` after editing `.env.local` |

For mistakes in this guide, [open an issue here](https://github.com/0xTimQ/free-lovable/issues/new).

## 📜 License & disclaimer

The text of this guide and its images: MIT. See [LICENSE](LICENSE). The app has its own license, see its repository.

**Not affiliated with, endorsed by or connected to Lovable.** "Lovable" is a trademark of its owner and is used here only to describe what the app is an alternative to. This is an unofficial community guide. We make no performance claims.

---

<div align="center">

⭐ **Star this repo if it saved you money** · Found a problem? [Open an issue](https://github.com/0xTimQ/free-lovable/issues/new)

[![Follow @0xTimQ](https://img.shields.io/badge/Follow-@0xTimQ-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=0xTimQ)

<sub>Made by [@0xTimQ](https://x.com/0xTimQ)</sub>

<sub>Credits: the app in this guide is <a href="https://github.com/firecrawl/open-lovable">Open Lovable</a> by the Firecrawl team, MIT license. Not copied or redistributed here. Facts checked against its README on 2026-12-16</sub>

</div>
