# Flagsmith Renovate presets

Shared [Renovate](https://docs.renovatebot.com/) configuration for Flagsmith repositories.

## Choose a preset

| Preset | Use it for | Effect |
| --- | --- | --- |
| `github>Flagsmith/renovate-config` | A repository with its own update policy | Sets the `deps:` commit prefix with no scope. Pins GitHub Actions to commit SHAs and Docker images to digests. Merges security fixes automatically, unless the fix is a major version. Ignores commits by the Flagsmith engineering bot. |
| `github>Flagsmith/renovate-config:security-only` | Most repositories | Applies the defaults. Opens pull requests for security fixes only, plus one a month to refresh pinned Docker digests. |
| `github>Flagsmith/renovate-config:sdk` | SDK clients | Applies `security-only`. Also updates the SDK spec and git submodules. |
| `github>Flagsmith/renovate-config:go` | Go repositories that want regular updates, alongside another preset | Updates direct Go module dependencies and runs `go mod tidy`. Leaves indirect dependencies to security fixes. |

## Use a preset

Add `renovate.json` to the root of your repository.

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>Flagsmith/renovate-config:security-only"]
}
```

## Combine presets

`go` adds to another preset rather than replacing it. List it after the base preset.

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>Flagsmith/renovate-config:sdk", "github>Flagsmith/renovate-config:go"]
}
```

## Override a preset

Add your own settings after `extends`. Renovate applies your `packageRules` after the rules of the preset, so your rules win. This example turns on updates for one package.

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>Flagsmith/renovate-config:sdk"],
	"packageRules": [
		{
			"matchPackageNames": ["flagsmith-flag-engine"],
			"enabled": true
		}
	]
}
```

## Automatic merges

Renovate merges a security fix by itself when the fix is not a major version and every check passes. For a repository with no checks, see [Absence of tests](https://docs.renovatebot.com/key-concepts/automerge/#absence-of-tests) in the Renovate documentation.

If the repository requires an approving review, cubic gives it. The approval rules are in [Flagsmith/cubic-config](https://github.com/Flagsmith/cubic-config). If cubic does not approve, the pull request waits for a person.

To keep every merge manual, for example where a merge starts a deployment, add this rule.

```json
{
	"$schema": "https://docs.renovatebot.com/renovate-schema.json",
	"extends": ["github>Flagsmith/renovate-config:security-only"],
	"packageRules": [
		{
			"matchPackageNames": ["*"],
			"automerge": false
		}
	]
}
```

## Change a preset

A change to a preset reaches every repository that extends the preset. Open a pull request. The `Validate presets` check must pass before you merge.

If a preset extends one of Renovate's own presets, list `github>Flagsmith/renovate-config` last. Renovate's `config:recommended` preset sets its own commit prefix, and the later entry wins.
