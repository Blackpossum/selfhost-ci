# selfhost-ci

Reusable GitHub Actions workflows for apps deployed to the consyclestudio.site self-host platform.

| Workflow | Runs on | Does |
|---|---|---|
| `build.yml` | push to `develop`, PRs | gitleaks (full history) → build → Trivy (fail on CRITICAL). On `develop` only: push `:sha-<commit>`, cosign sign, attach CycloneDX SBOM, self-verify, move `:staging` to that digest |
| `promote.yml` | tag `vX.Y.Z` | finds `:sha-<tagged commit>` (refuses if that commit never reached staging), verifies the signature, tags the **same digest** `:prod` and `:vX.Y.Z` |
| `weekly-scan.yml` | weekly cron | rescans `:prod`, opens or updates one `security-scan` issue if fixable HIGH/CRITICAL CVEs exist |

## Use in an app repo

1. Copy `examples/deploy.yml` to `.github/workflows/deploy.yml`.
2. On the laptop, run `selfhost-app add <name>`: it creates the signing key and sets the
   `COSIGN_PRIVATE_KEY` / `COSIGN_PASSWORD` repo secrets with `gh`, and registers the public key in Podman's policy.
3. The app needs a `Dockerfile` that builds a single-platform image listening on port 8080, with a `/healthz` endpoint.

## Release flow

```
git push origin develop          # -> staging (<app>-staging.consyclestudio.site)
# test on staging as long as the change needs
git tag v1.2.0 <commit on develop>
git push origin v1.2.0           # -> production (<app>.consyclestudio.site)
```

## Security notes

- Every third-party action is pinned to a commit SHA; tool binaries (trivy, gitleaks, crane) are pinned by version and SHA-256.
- Signatures use cosign's legacy `.sig` tag format with a key pair, because Podman's `policy.json` cannot verify
  keyless (GitHub OIDC) signatures yet. Switch to keyless when containers/image supports URI identities.
- One signing key per app: a leaked key affects one app only. Rotate yearly with `selfhost-app rotate-key <name>`.
- Images are built single-platform with no BuildKit attestation index, so the signed digest is exactly what Podman pulls.
- Callers pin this repo at `@v1`. After changing a workflow here, move the tag: `git tag -f v1 && git push -f origin v1`.
