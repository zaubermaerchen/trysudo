# trysudo

Run a command with sudo when allowed, otherwise run it directly.

Non-root invocations inquire about the exact command with sudo, then replace
trysudo with sudo on success or run directly after an ordinary preflight failure.
`-n` and `--non-interactive` disable interactive sudo authentication in both
steps. Effective root runs directly without preflight. Direct execution retains
the current environment and credentials.

Interruption, a signaled preflight child, and internal errors abort without
running the target. Direct fallback emits a best-effort stderr notice. Once an
execution path is committed, failures never retry through the other path.
Real/effective UID or GID mismatches are rejected. Ordinary sudo absence can
fall back to direct execution; unexpected sudo lookup or runtime errors, such
as a symlink loop (`ELOOP`), abort without running the target.

Go runtime initialization and the final exec handoff do not guarantee perfect
preservation of signal dispositions. Signals ignored before trysudo starts,
notably `SIGTERM`, `SIGQUIT`, or `SIGPIPE`, may not remain ignored in the final
target process, depending on the runtime and launch environment. This does not
change the rule that an interruption observed by trysudo prevents target execution.

Standard I/O inheritance refers to the descriptors received after Go runtime
initialization. If fd 0, 1, or 2 was closed before launch, the runtime may reopen
it, for example to `/dev/null`; its original closed state is not guaranteed to
reach the target.

Install with Homebrew on Linux or macOS:

```sh
brew install zaubermaerchen/tap/trysudo
trysudo --version
trysudo --help
```

Alternatively, download the archive for your operating system (`linux` or
`darwin`) and architecture (`amd64` or `arm64`) together with `SHA256SUMS`
from [GitHub Releases](https://github.com/zaubermaerchen/trysudo/releases).
For releases after v0.1.0, verify the downloaded archive's build provenance
with the GitHub CLI before extracting it. Set `version` to the expected tag
and adjust the platform in `archive` to match your download.

```sh
archive="trysudo-${version:?Set version to the release tag}-linux-amd64.tar.gz"
gh attestation verify "$archive" \
  --repo zaubermaerchen/trysudo \
  --source-ref "refs/tags/$version" \
  --signer-workflow zaubermaerchen/trysudo/.github/workflows/release.yml
```

If you know the expected full commit SHA, also pass `--source-digest "$commit"`
with `commit` set to that SHA. Stop if verification fails.

After successful verification, install from a directory containing only the
downloaded archive and checksum file. For v0.1.0, which predates attestations,
set `archive` to the downloaded filename and start here:

```sh
sha256sum --ignore-missing --check SHA256SUMS &&
  tar -xzf "$archive" &&
  mkdir -p "$HOME/.local/bin" &&
  install -m 755 trysudo "$HOME/.local/bin/trysudo" &&
  "$HOME/.local/bin/trysudo" --version &&
  "$HOME/.local/bin/trysudo" --help
```

Continue only if the checksum check succeeds. On macOS, use
`shasum -a 256 --ignore-missing --check SHA256SUMS` and the matching `darwin`
archive. Add `$HOME/.local/bin` to your `PATH` if it is not already present.

Building from source requires Go 1.26 or newer.

```sh
go build -o trysudo .
./trysudo --help
./trysudo --version
go test ./...
```

Development builds report `trysudo devel`. Set a version at build time with
`go build -ldflags '-X main.version=v0.1.0' -o trysudo .`.

One manual real-sudo verification session covered Ubuntu Linux amd64 with
Ubuntu-packaged upstream sudo 1.9.15p5. The binary was built with Go 1.24.7 after
temporarily lowering the `go.mod` directive in a working copy; this does not
validate the project's official Go 1.26 build. macOS and sudo-rs are unverified
and remain best effort.

CI checks Ubuntu and macOS with Go 1.26 and 1.27, but passing its Go test suite
does not establish real-sudo execution compatibility. The **Release**
workflow builds Linux and macOS archives for amd64 and arm64, checks their
contents and checksums, and smoke-tests generated binaries on Linux and macOS.
Pushing an annotated `vMAJOR.MINOR.PATCH` tag triggers publication. The workflow
checks that the tag still points to the triggering commit, requires release
notes in `docs/RELEASE-<tag>.md` and checks for an existing release or draft.
It attests the four verified archives before uploading them and `SHA256SUMS`
to a draft, then verifies the uploaded files before publishing.
Manual workflow runs build and verify artifacts without publishing a release.

After a stable tagged release is published, the workflow validates its assets
and opens a Formula update PR in `zaubermaerchen/homebrew-tap` using
`HOMEBREW_TAP_APP_ID` (repository variable) and
`HOMEBREW_TAP_APP_PRIVATE_KEY` (repository secret). A maintainer reviews and
merges the PR after the tap's checks pass.

See [the v0.1 specification](docs/SPEC.md) for the runtime contract and its limitations.
