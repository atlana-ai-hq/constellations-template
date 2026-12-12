<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlana-ai-hq/.github/main/brand/primary-dark.svg">
    <img src="https://raw.githubusercontent.com/atlana-ai-hq/.github/main/brand/primary-light.svg" alt="Atlana" width="96">
  </picture>
</p>

# Constellations catalogue

A catalogue of moons and Atlana packs for your team, for [atlana-moons](https://github.com/atlana-ai-hq/atlana-moons) and [Atlana Station](https://github.com/atlana-ai-hq/atlana-station). Create your own with **Use this template** (it can be private).

## Use it

In `.moons/moons.yaml`, list it next to the public catalogue:

```yaml
constellations:
  - github:your-org/your-catalogue
  - github:atlana-ai-hq/constellations
```

- `moons search <words>` and `moons add <name>` (a name in several catalogues: `owner/repo/name`)
- `ATLANA_CONSTELLATIONS=github:your-org/your-catalogue station install <pack-name>`
- A private catalogue is read with `GITHUB_TOKEN` (moons) or your git credentials (station).

## Add a moon

```bash
git clone git@github.com:your-org/your-catalogue.git
moons publish <moon> --into your-catalogue --tags go,review --author you
cd your-catalogue && git checkout -b add-<moon> && git add -A && git commit -m "feat: add <moon>"
```

Then open a pull request. `moons publish --into` copies the moon to `moons/<name>/` and adds its entry with `"source": "./moons/<name>"`. A pack goes in `packs/<name>/` with an entry of `"kind": "pack"`, or any entry can point to another repo with `github:owner/repo//path@ref`.

A moon entry may also say what the moon may do with `"role": "worker"` (or `orchestrator`, `watcher`); it must match the `role:` in the moon's `moon.yaml`, and packs take no role. `moons add` shows it before installing. Older moons (before v0.1.6) and station (before v0.1.26) refuse a catalogue that uses `role`.

## Checks

Every pull request runs `station constellations check` (`.github/workflows/check.yml`, station pinned at v0.1.26): the file's format, then each entry: packs with the pack checks, moons with the moon checks. Run it yourself with `station constellations check`.

A private catalogue's contributors are collaborators, not forks, so its CI may also use secrets, for example to run `moons validate`.

## Protect `main`

After creating your catalogue, require the check and pull requests (repo admin, with the GitHub CLI):

```bash
gh api -X PUT repos/your-org/your-catalogue/branches/main/protection --input - <<'JSON'
{
  "required_status_checks": {"strict": true, "contexts": ["check"]},
  "enforce_admins": false,
  "required_pull_request_reviews": {"required_approving_review_count": 1, "dismiss_stale_reviews": true},
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false,
  "required_conversation_resolution": true,
  "required_linear_history": true
}
JSON
```

Use `"required_approving_review_count": 0` while you are the only member: GitHub doesn't let you approve your own pull request.

Entries are untrusted: `moons add` shows the source and commit and asks before installing, and every script asks for approval before its first run.
