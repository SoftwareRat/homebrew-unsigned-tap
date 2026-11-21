# SoftwareRat/homebrew-unsigned-tap

> **Discontinued — November 21, 2026**
>
> This project has been discontinued and is no longer maintained.
> Please use **[open-tap/homebrew-casks](https://github.com/open-tap/homebrew-casks)** instead.
>
> The replacement project is a community-maintained Homebrew tap for casks
> disabled by the official repository and unsigned or unnotarized applications.
> New installations and updates should use that repository.

---

## Migration

Remove this tap:

```bash
brew untap SoftwareRat/unsigned-tap
```

Add and trust the recommended replacement:

```bash
brew tap open-tap/casks
brew trust open-tap/casks
```

Then install casks using the replacement tap:

```bash
brew install --cask open-tap/casks/<cask-token>
```

For installation instructions, troubleshooting, and the current list of
available casks, refer to the
[open-tap/homebrew-casks repository](https://github.com/open-tap/homebrew-casks).

---

## About this project

This tap was created to make macOS applications available through Homebrew even
when they were rejected by the official
[Homebrew/homebrew-cask](https://github.com/Homebrew/homebrew-cask) repository
because they failed Gatekeeper checks.

It hosted casks for unsigned or unnotarized applications and included
installation logic to remove the macOS quarantine attribute.

This repository is kept for historical reference only. Its cask definitions may
be outdated, and no further maintenance, updates, or support will be provided.

Thank you to everyone who used or contributed to this project.
