# jda-content-intake-dist

Public **release artifacts only** for [JDA Content Intake](https://github.com/JDA-Worldwide/jda-content-intake).

- Source code lives in a **private** repository.
- Sites install or auto-update from the zip assets and [`update.json`](./update.json) published here.
- Do not open PRs with plugin PHP here — this repo is CI-fed from tagged releases.

## Update feed URL

WordPress sites poll:

`https://raw.githubusercontent.com/JDA-Worldwide/jda-content-intake-dist/main/update.json`

Manual installs: download `jda-content-intake-VERSION.zip` from [Releases](https://github.com/JDA-Worldwide/jda-content-intake-dist/releases).
