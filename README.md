# Homebrew tap for Clawd

[Clawd](https://github.com/Jojoboss1/clawd) is a friendly desktop buddy for your Mac. He pulls 20 faces, thinks along while Claude Code or Codex works, and shows your Claude and ChatGPT usage.

```bash
brew install --cask jojoboss1/tap/clawd
```

Update with `brew upgrade --cask clawd`, remove with `brew uninstall --cask clawd`.

Needs macOS 26 or later. Clawd isn't notarized by Apple yet, so the first time you open it, click **Done**, then **Open Anyway** in System Settings → Privacy & Security.

The cask in `Casks/clawd.rb` is published by Clawd's `release.sh`; don't edit it here.

