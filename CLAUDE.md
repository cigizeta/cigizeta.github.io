# CLAUDE.md -- cigizeta.github.io

The personal page of GitHub user cigizeta, served by GitHub Pages at `https://cigizeta.github.io/`:
one hand-written `index.html`, listing the developer's projects. Fattorini's site
(`https://cigizeta.github.io/fattorini/`) is not here: it lives in the `fattorini` repository's
`docs/`, and its top bar links back to this page.

## Never leak secrets or sensitive information

This repository is public, and everything committed may stay public forever, history included.
**Never write**, to any file, commit message or external service:

- **Secrets:** passwords, tokens, API keys, credentials of any kind.
- **Identifying details** beyond what the developer has chosen to put on the page: e-mail
  addresses, IP addresses, machine names, paths, anything about the developer's machines.
- **Personal or household information:** schedules, habits, travel, workplace, where the developer
  lives.

The developer decides what the page says about them. Claude never adds personal details on its
own, and leaves a placeholder in capitals when something is the developer's to write. The same
holds in conversation: when a message or screenshot carries such details, Claude says so in one
line without repeating them.

## No autonomous writes

Bash, and so Git, is denied to Claude. Claude edits files; the developer runs every command.

## Commands for the developer

The developer works on Windows in Git Bash. Commands go in fenced blocks, one command per block, in
Bash syntax. Commit messages are one line.

## The page

- **One file, no build:** `index.html` with its stylesheet inline. No generator, no framework, no
  script, no external font or stylesheet.
- **Fattorini's look:** the same palette (cream, deep green and brass; light and dark following the
  system), the same 52rem column, top bar and footer as Fattorini's site, so moving between them
  feels like one site. A change of style there is mirrored here.
- **Phone first:** readable at phone width, links at least 44px tall, no horizontal scrolling.
- **Repository notes stay off the site:** `_config.yml` tells GitHub Pages' Jekyll to exclude
  `README.md` and `CLAUDE.md`; a new note file at the root is added to its `exclude` list.
- **Links name the file** (`index.html`), so a local `file://` preview works as Pages does.
- **No em dashes or en dashes:** write a double hyphen (--) instead.
