# graalsystems Homebrew tap

Homebrew formulae for the open-source products of [graalsystems](https://github.com/graalsystems).

```sh
brew install graalsystems/tap/tranibor
tranibor --version
```

| Formula | What it installs |
|:--|:--|
| `tranibor` | The `tranibor` CLI of [Tranibor](https://github.com/graalsystems/tranibor), the platform of governed AI agents (macOS and Linux, arm64 and x86_64) |

The formula downloads the native file the Tranibor release attaches for your platform and checks it against
the digest in that release's `manifest.json`. `scripts/render_formula.py` writes it from that manifest, and
the `bump` workflow follows each new release within six hours. The `test` workflow installs it on Linux and
macOS, runs `tranibor --version` and `brew audit --strict`.

Tranibor itself: [documentation](https://graal.systems/en/docs/agentic-platform), [CLI reference](https://github.com/graalsystems/tranibor/blob/main/docs/cli.md),
issues in [graalsystems/tranibor](https://github.com/graalsystems/tranibor/issues).

Apache 2.0.
