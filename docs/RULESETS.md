# Repository rulesets for fount-labs/fount-cloud-runner-prod

Add these before the first tag. They match `fount-labs/fount-cloud-coordinator`'s and
`fount-labs/fount-mail-vault`'s (read with `gh api repos/fount-labs/<repo>/rulesets/<id>`,
2026-11-24). An org admin runs, once the repo exists:

```sh
gh api -X POST repos/fount-labs/fount-cloud-runner-prod/rulesets --input docs/rulesets/release-tags.json
gh api -X POST repos/fount-labs/fount-cloud-runner-prod/rulesets --input docs/rulesets/release-tags-permanent.json
```

| Ruleset | Target | Applies to | Rules | Bypass |
|---|---|---|---|---|
| `release tags` | tag | `refs/tags/v*` | `creation` | `OrganizationAdmin`, always: only org admins create `v*` tags |
| `release tags (permanent)` | tag | `refs/tags/v*` | `update`, `deletion` | none: no one, admins included, moves or deletes a `v*` tag |

**Check:** `gh api repos/fount-labs/fount-cloud-runner-prod/rulesets --jq '.[] | {name,target,enforcement}'` lists
both, `enforcement: active`. Don't push a test tag to prove it: a `v*` tag here can never be
deleted, and a release here is attested for good.

## Optional: `main`

`docs/rulesets/main.json` blocks deleting `main`, force pushes, and direct pushes (a pull
request, zero approvals). fount-mail-vault has one (with its CI's `test` and `compare-digests`
required, which this config-only repo doesn't run, so they are left out here);
fount-cloud-coordinator and fount-cloud-runner have none. The release check already refuses a tag
that isn't on `main`, so without it anyone with write access can put a config on `main` that an
admin then tags. It's a review aid, not a security boundary: the admin tag is the approval.

```sh
gh api -X POST repos/fount-labs/fount-cloud-runner-prod/rulesets --input docs/rulesets/main.json
```
