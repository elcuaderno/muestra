# Muestra

A sample vault for [Daftar](https://elcuaderno.github.io), the notes app for Linux, macOS and Android. _Muestra_ is Spanish for "sample". Use it to try the app before you connect notes of your own.

Every note here is invented. [Home](Home.md) is the place to start: it links to a trip, recipes, a reading list, a project plan and a budget, with tasks, tables, a diagram, callouts and formulas in them.

## Open it on Android

Daftar reads a vault from GitHub, and it needs a GitHub account and an access token, also for a public repository like this one.

1. On GitHub, open [the page for a new fine-grained token](https://github.com/settings/personal-access-tokens/new). Give it a name, keep **Public repositories** under Repository access, add no permission, and generate it.
2. In Daftar, open **Settings › Vaults** and add a repository with the owner `elcuaderno`, the name `muestra` and the branch `main`.
3. Choose **REST (token)** as the sync method, paste the token, and sync.

This vault is read-only for you, so a task that you tick here cannot be saved to GitHub.

## Get a copy that you can change

Select **Use this template** at the top of [this page on GitHub](https://github.com/elcuaderno/muestra) and make a private repository. Then make a token for that repository only, with **Contents: Read and write**, and add your copy in Daftar with your own user name as the owner. Each change becomes a commit in your copy.

## Licence

The notes are in the public domain under [CC0 1.0](LICENSE).
