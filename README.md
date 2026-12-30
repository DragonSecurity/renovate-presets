# DragonSecurity Renovate Presets

DragonSecurity's shared Renovate configuration: grouped updates, automerge behind CI, and a cooldown on new releases.

## 🚀 Quick Start

Add this preset to your repository's Renovate configuration:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>DragonSecurity/renovate-presets"]
}
```

## 📋 Features

- **Schedule**: routine updates open on Mondays, and major updates on the first Thursday of the month. Vulnerability fixes and our own releases may open at any time.
- **Automerge**: everything merges by pull request once every check is green, except the cases below.
- **Pinned digests**: Docker images and GitHub Actions are pinned by digest. Actions also move onto an exact version, `# v7.0.1` rather than `# v7`.
- **Signed-off commits**: Renovate's commits carry the sign-off our DCO check requires.
- **Vulnerability alerts**: GitHub and OSV alerts open pull requests without waiting for the cooldown.

### What needs a person
These are never automerged:

- Major updates
- Vulnerability fixes (labelled `security` and `automated-fix`)
- Rollbacks (labelled `rollback`)
- Security engine bumps such as Trivy or gitleaks (labelled `security-engine`)
- An action whose tag now points at a different commit (labelled `moved-tag`)

### Grouping
- Minor and patch updates are grouped per manager for npm (including pnpm and yarn), Go,
  Cargo and Python. A dependency that is several minors behind goes straight to the newest
  one in a single pull request; it does not get a pull request for every minor in between.
- Docker has one group for minor, patch and digest updates. GitHub Actions have one for minor
  and patch updates, and another for moved tags, so one moved tag does not hold back the rest.
- Node.js has one group, "Node.js", across `.nvmrc`, `.node-version` and the `node` Docker
  image, so every place that pins the runtime moves in one pull request.
- Major updates are not grouped: each dependency gets its own pull request, straight to its
  newest major, so one upgrade that breaks does not hold the others back. Node.js majors
  still move as the "Node.js" group.
- Security engines share one group, and so do our own releases.

## 🔧 Presets

- **`default.json`**: what `github>DragonSecurity/renovate-presets` resolves to.
- **`generators.json`**: an addition for repositories that generate other projects. Extend
  it as `github>DragonSecurity/renovate-presets:generators`.

Renovate only loads presets written as JSON, so do not add one in YAML.

## 📊 Update Strategy

### Go Major Upgrades
For Go modules the major version is part of the import path, so `.../go-github/v90` and
`.../go-github/v91` are different packages. Bumping `go.mod` alone therefore adds a
dependency nothing imports: `go mod tidy` deletes it again, and the pull request passes
CI green while changing nothing.

Two `postUpdateOptions` close that:

- **`gomodUpdateImportPaths`** rewrites the import paths across the repository when a
  major update lands, which is the part that makes the upgrade real.
- **`gomodTidy`** runs `go mod tidy` afterwards, so a `require` line nothing links
  against cannot survive into the PR.

Genuine API breaking changes still need a person — no tool can rename a struct field for
you. The difference is that the PR now fails CI honestly instead of passing while doing
nothing.

### Cooldown Periods
A release must be 5 days old before it is offered. Pins, digests (see below for actions), lockfile maintenance,
vulnerability fixes and our own releases skip the wait, as do releases whose registry
gives no timestamp.

### Moved Action Tags
In March 2025 the existing tags of `tj-actions/changed-files` were moved to a commit that
leaked CI secrets. To Renovate that is a digest update: same version, different commit.

A pin that follows a bare major (`# v7`) gets a digest update for every ordinary release too,
so the two look the same. The preset therefore moves actions onto exact versions. Ordinary
releases then arrive as new versions and wait out the cooldown, and a digest update means
somebody moved a tag that should have stayed put.

When a `moved-tag` pull request opens:

1. Compare the two commits, and look for an explanation in the action's releases or issues.
2. Merge it only if you can explain the move. Otherwise close it: the old commit stays pinned.

A repository still on bare majors can get one of these for an ordinary release. Merge the
version update instead, and it goes away. An action that publishes no exact versions always
gets them.

### Version Holds
A hold is for a major nobody can take yet. Without one Renovate re-offers it on every run,
and the pull request can only ever be closed.

- **TypeScript is held below 7** while `@hey-api/openapi-ts` still needs 6. The generator
  reads the TypeScript compiler's internals, which moved in 7: it dies with
  `Cannot read properties of undefined (reading AnyKeyword)`, produces no SDK, and the gate
  fails in every repository that generates a client from its OpenAPI document. Its peer
  range ends at 6, so the upgrade cannot be taken by hand either. TypeScript 6.x minors and
  patches keep flowing.

- **Node.js takes even majors only**, for the `node` Docker image and for `.nvmrc` /
  `.node-version`. Odd releases never become LTS and reach end of life within months. A new
  even line still arrives as a major, so a person decides when it is LTS enough to take.
  This hold is permanent: it follows Node's release schedule, not a bug.

Each hold names the condition that ends it, so it is a dated decision rather than a policy.
Lift the TypeScript one, in `default.json`, as soon as a released
`@hey-api/openapi-ts` supports TypeScript 7.

### Our Own Images
DragonSecurity images on `ghcr.io/dragonsecurity/` are tagged `vX.Y.Z`, the same as the
git tag they are built from. Renovate's Docker versioning cannot parse a leading `v`, so
the preset gives those images regex versioning. Reference them by version, as in
`ghcr.io/dragonsecurity/app:v1.2.0`. Renovate then opens an update for each release
and pins the digest. Our own releases also skip the cooldown.

### Weekly Updates
Every pull request costs a CI run, and merging it costs another one on `main`. Opened at any
time, npm alone reached over 30 pull requests a month in one repository, so routine updates
now open once a week and minor and patch updates share a pull request.

The window is all of Monday, Dublin time, because hosted Renovate may visit a repository only
every few hours. A pull request that is already open can still be updated and merged on any
day. To get an update sooner, tick its box on the dependency dashboard.

### Rate Limiting
- **Concurrent PRs**: 10 maximum
- **Hourly PR Creation**: 10 maximum
- Open major updates count towards the limit. Vulnerability fixes ignore it.

## 🛠️ Customization

### Adding a Schedule
```json
{
  "extends": ["github>DragonSecurity/renovate-presets"],
  "schedule": ["after 8am and before 6pm every weekday"]
}
```

### Disabling Automerge
```json
{
  "extends": ["github>DragonSecurity/renovate-presets"],
  "packageRules": [
    {
      "matchUpdateTypes": ["minor"],
      "automerge": false
    }
  ]
}
```

### Adding Custom Grouping
```json
{
  "extends": ["github>DragonSecurity/renovate-presets"],
  "packageRules": [
    {
      "matchPackageNames": ["/^eslint/"],
      "groupName": "ESLint packages"
    }
  ]
}
```

### Changing Timezone
```json
{
  "extends": ["github>DragonSecurity/renovate-presets"],
  "timezone": "America/New_York"
}
```

## 🔍 Monitoring

### Dependency Dashboard
Enabled by default. View at: `https://github.com/YOUR_ORG/YOUR_REPO/issues`

The dashboard shows:
- Pending updates
- Rate-limited updates
- Updates pending approval
- Rejected/ignored updates

### Labels
All PRs are tagged with:
- `dependencies` - Standard label for all dependency updates
- `security`, `automated-fix` - Added to vulnerability alerts

## 🚨 Troubleshooting

### Updates Not Running
1. Check the day: routine updates open only on Mondays
2. Check whether the release is still in its 5-day cooldown
3. Verify Renovate has repository access
4. Check rate limits haven't been exceeded
5. Review the dependency dashboard for pending updates

### Too Many PRs
- Reduce `prConcurrentLimit` (default: 10)
- Reduce `prHourlyLimit` (default: 10)
- Add more aggressive grouping rules

### Automerge Not Working
- Ensure branch protection rules allow Renovate to merge
- Check that every check is green, not only the required ones. If `main` fails a check, so does
  every update, and they wait until it is fixed
- Allow a few hours: Renovate merges on its next visit, not the moment CI finishes

Leave `platformAutomerge` off. With it on, GitHub merges as soon as the *required* checks pass,
which in a repository that requires only DCO is before CI has finished.

### Major Updates Not Appearing
- They open only on the first Thursday of the month
- Check the dependency dashboard: they may be rate limited or in their cooldown
- Check for a version hold (see above)

## 📚 Additional Resources

- [Renovate Documentation](https://docs.renovatebot.com/)
- [Configuration Options Reference](https://docs.renovatebot.com/configuration-options/)
- [Preset Config Documentation](https://docs.renovatebot.com/config-presets/)

## 🤝 Contributing

This preset is managed by github-org-manager. For changes:
1. Submit issues for configuration improvements
2. Test changes in a fork before proposing
3. Document any new features or changes

## 📄 License

This preset configuration is available for use by DragonSecurity and affiliated projects.
