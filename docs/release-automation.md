# Immutable releases

GitHub release immutability is enabled for trysudo. It applies to releases
published after v0.1.0. Check the setting with:

```sh
gh api repos/zaubermaerchen/trysudo/immutable-releases --jq .enabled
```

The Release workflow uploads all four archives and SHA256SUMS to a draft,
downloads them again and verifies the complete set before publishing.
Publication locks the tag and assets.

## Recover an interrupted run

Check the workflow log and the Releases page with maintainer access. Wait for
any active publishing run to finish.

- If no release exists, fix any transient failure and rerun the tag workflow.
- If a draft remains, confirm its tag and origin. Delete only the failed
  draft, keep the tag and rerun the original workflow. Publishing a draft by
  hand skips the workflow's upload checks.
- If the release is public, verify it below. Ship corrections under a new
  version and tag. Never move the published tag or replace its assets.
  If only the Homebrew update failed, rerun the failed job after fixing
  the cause.

## Verify publication

From the repository checkout, set `version` to the published tag and run:

```sh
gh api "repos/zaubermaerchen/trysudo/releases/tags/$version" \
  --jq '{immutable, assets: [.assets[].name]}'
gh release verify "$version"
```

Expect `immutable: true`, a successful verification and exactly five assets:
`SHA256SUMS` and `trysudo-<version>-<os>-<arch>.tar.gz` for each combination
of linux or darwin and amd64 or arm64. Confirm that the Release workflow
opened a trysudo Formula PR in zaubermaerchen/homebrew-tap and check its
version and checksums before merging.
