# LinkedIn Studio

A standalone HTML app for generating LinkedIn posts, replies, and engagement content — powered by the Anthropic API.

## Setup

1. Download `index.html`
2. Deploy to GitHub Pages (or run locally by just opening the file in a browser)
3. Enter your Anthropic API key in the top-right input — it is saved to localStorage so you only need to do this once

## Getting an Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account or log in
3. Go to API Keys and create a new key
4. Paste it into the app

## Deploying to GitHub Pages

1. Create a new GitHub repository
2. Upload `index.html` to the root of the repo
3. Go to Settings > Pages
4. Set Source to `main` branch, root folder
5. Your app will be live at `https://yourusername.github.io/your-repo-name`

## Features

- **Write a post** — Brain dump your ideas, pick a tone and length, generate 1-3 variants
- **Reply to a post** — Paste any post or comment, get tailored replies
- **Reply to a comment** — Paste a comment left on your post, reply in context
- **Engage with a post** — Get both a comment to leave and a full repost draft

## Notes

- Your API key is stored in your browser's localStorage only — it never leaves your device except to call the Anthropic API directly
- All content is generated in English regardless of the language of the input
- The app is pre-configured with Bit2Me brand guidelines (infrastructure provider, not investment advisor)
