# Git Demo

This is a demo repository for testing Claude Code Assistant integration.

## Features

- 🤖 Claude Code Assistant integrated via GitHub Actions
- 💬 Respond to @claude mentions in issues and PRs
- 🔍 Automatic code review and assistance

## Usage

1. Create an issue or pull request
2. Mention `@claude` in a comment
3. Claude will respond with assistance!

## Setup

The repository includes a GitHub workflow that automatically triggers Claude Code Assistant when:
- Issues are opened
- Pull requests are created or updated  
- Comments mention `@claude`

Make sure the `ANTHROPIC_API_KEY` secret is configured in repository settings.