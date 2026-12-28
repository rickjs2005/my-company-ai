# Contributing / Como contribuir

Thanks for helping My Company AI improve. Contributions in English or Brazilian Portuguese are welcome.

## Report a problem

Open a GitHub issue for non-security defects or suggestions. Include the following:

- What you tried, what happened and what you expected.
- Steps to reproduce on a fresh install or on a separate data directory.
- Windows, Node.js, pnpm and Claude Code versions (Codex and FFmpeg versions when relevant).
- An anonymized log excerpt or screenshot, if useful.

Never include your token, account credentials, AI conversations, browser profiles, local SQLite databases, client data or private media. For a suspected vulnerability, follow [SECURITY.md](SECURITY.md) instead.

## Work on a change

1. Fork the repository, clone the fork and create a feature branch.
2. Install Node.js 24 and pnpm 10.33.4 on Windows. In the repository directory, use:

   ```powershell
   pnpm install --frozen-lockfile
   pnpm typecheck
   pnpm test
   pnpm build
   ```

3. Make one focused change and add or update tests if it changes behavior.
4. For a manual smoke test, open the app with an empty temporary data directory and stopped production instance:

   ```powershell
   $env:MILWEB_HQ_DATA = Join-Path $env:TEMP ("my-company-ai-dev-" + [guid]::NewGuid())
   $env:MILWEB_HQ_PORT = "4790"
   .\\start-hq.cmd --janela
   ```

   Check the first-run company-name screen and exit cleanly via **Ajustes → Conexões → Encerrar HQ**. Keep your real installation separate. Do not log into or publish to a real social account for a smoke test.
5. Open a pull request with a clear summary, verification results and any limitations.

The ordinary tests use fake AI providers, local test fixtures and temporary files. The optional real Claude Code test consumes the user's plan and is intentionally opt-in; do not enable it on CI. Some media tests require FFmpeg/FFprobe, and some Windows-specific tests need the Windows runner. A passed build is not proof of successful live-provider or network integration.

Use meaningful commit messages, preserve the Windows loopback/token security model and do not add private files or unnecessary dependencies.
