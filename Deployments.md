# Deployments

## Environments

| Environment | Purpose | Trigger |
|-------------|---------|---------|
| `local` | Individual developer | Docker Compose + Expo dev server |
| `staging` | Integration testing, pre-release | Automatic on push to `main` |
| `prod` | Live users | Manual via `workflow_dispatch` |

There is no shared dev environment. Each developer runs the full stack locally.

## Deployment flow

```
PR merged to main
  └── CI passes (format, lint, archunit, test, build)
       └── Auto-deploy to staging
            ├── Backend: Docker image → staging VM
            └── Mobile: EAS Update (OTA) + EAS preview build

Manual trigger (deploy-prod.yml)
  └── Deploy to prod
       ├── Backend: Docker image → prod VM
       └── Mobile: EAS production build → App Store / Play Store
```

## Staging (automatic)

Every merge to `main` triggers a staging deploy automatically:

- **Backend**: CI builds a fat JAR, packages it as a Docker image, pushes to the
  container registry, and deploys to the staging VM. Smoke tests validate the
  deployment.
- **Mobile**: EAS Update pushes JavaScript changes over-the-air to all existing
  preview builds. A new preview build is created for first-time testers.

No manual approval required. If staging breaks, the team gets notified and reverts
via a new PR.

## Production (manual)

Production deployments use a separate `deploy-prod.yml` workflow triggered manually
via `workflow_dispatch`:

1. A contributor goes to the Actions tab and selects "Deploy to Production"
2. Selects "I confirm deployment to production" from a dropdown
3. The workflow deploys the **same Docker image** that was validated on staging
4. Post-deploy smoke tests confirm the deployment

Only users with **write access** to the repository can trigger this workflow.
GitHub Environments can optionally add required reviewers and a wait timer.

## Mobile testing

Mobile testers don't need App Store approval to test changes:

- **EAS Preview Builds**: installable `.app` / `.apk` files distributed directly
  to testers. Built automatically on push to `main`, pointing to the staging backend.
- **EAS Update (OTA)**: JavaScript and asset changes are pushed over-the-air.
  Testers install the preview build once, then receive JS updates automatically
  on app launch — no rebuild needed.
- **TestFlight / Play Console**: used for release candidates that include native
  code changes.

## Infrastructure

Terraform provisions cloud resources (VMs, databases, networking). Ansible
configures the VMs (Docker, Nginx, app deployment). Both are scaffolded in
the repo but not yet implemented — cloud provider selection is pending
[ADR 0006](https://github.com/guilherme-andrade/polyglot-ai/blob/main/docs/architecture/adr/0004-deployment-strategy.md).

See [ADR 0005](https://github.com/guilherme-andrade/polyglot-ai/blob/main/docs/architecture/adr/0005-environments-and-deployment-pipeline.md)
for the full deployment specification.
