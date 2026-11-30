# homebrew-caliper

Homebrew tap for [Caliper](https://github.com/calipercad/caliper) — a
terminal-native, AI-assisted parametric CAD toolkit.

```sh
brew tap calipercad/caliper
brew trust calipercad/caliper   # Homebrew 7+ asks you to trust third-party taps
brew install caliper            # installs the `cad` command
```

Builds from source (needs a Rust toolchain, pulled in as a build dependency).
The formula tracks tagged releases; `brew install --HEAD caliper` builds `main`.
