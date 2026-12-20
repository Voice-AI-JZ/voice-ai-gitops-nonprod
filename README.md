# Voice AI — GitOps, non-production (dev, qa, staging)

Desired state of the non-production environments. Argo CD on the non-prod EKS cluster syncs
`environments/<env>/chart` of `main` into the namespace of the same name. Production has its own repository
([voice-ai-gitops-prod](https://github.com/Voice-AI-JZ/voice-ai-gitops-prod)) and its own credentials: nothing here can
change production.

| Repository | Role |
|---|---|
| [voice-ai-application](https://github.com/Voice-AI-JZ/voice-ai-application) | application, Helm chart, CI and release (publishes releases to dev here), **operator documentation** |
| [voice-ai-infrastructure](https://github.com/Voice-AI-JZ/voice-ai-infrastructure) | AWS infrastructure (Terraform), including Argo CD |
| **voice-ai-gitops-nonprod** (this one) | dev, qa, staging |
| [voice-ai-gitops-prod](https://github.com/Voice-AI-JZ/voice-ai-gitops-prod) | production |

Setup and the whole flow: [setup guide](https://github.com/Voice-AI-JZ/voice-ai-application/blob/main/docs/aws/setup-guide.md),
[Argo CD](https://github.com/Voice-AI-JZ/voice-ai-application/blob/main/docs/aws/argocd.md),
[CI/CD](https://github.com/Voice-AI-JZ/voice-ai-application/blob/main/docs/aws/ci-cd.md).

```
releases/<release-id>/release.json   immutable manifest: commit, image digests, chart identity, build run
releases/<release-id>/chart/         validated chart snapshot of that commit
environments/<env>/values.yaml       human-owned configuration (hostnames, ARNs, CIDRs, sizes, checks)
environments/<env>/chart/            = releases/<deployed release>/chart   (written by releasectl)
environments/<env>/release.values.yaml  release id + digests             (written by releasectl)
environments/<env>/HISTORY.md        deployment history (git log is the authoritative record)
verifications/<env>/<release>.json   evidence that a release synced and passed its smoke test in <env>
bootstrap/*.yaml                     AppProjects, locked default project, root Application (applied by an admin)
bootstrap/applications/              one Application per environment (synced from main by the root Application)
scripts/releasectl.py, verification.py, validate.sh
```

## Release flow
| Step | Who | How |
|---|---|---|
| dev | application repository release workflow (GitOps bot App) | `releasectl publish --deploy-to dev`, pushed to `main`; waits for `argocd/voiceai-dev` |
| qa | anyone with workflow rights, reviewed PR | Actions → *promote* (release id, target `qa`): evidence from dev, PR |
| staging | as qa | target `staging`, evidence from qa |
| production | production repository | *promote-production* there, evidence from staging (this repository's commit statuses) |
| rollback | as promotion with *rollback* ticked | only to a release verified in that environment before |

A release is **verified** in an environment when the GitOps commit that deployed it carries a successful
`argocd/voiceai-<env>` commit status. Argo CD Notifications sets it after the sync of exactly that revision (PreSync
migrations, PostSync smoke test) succeeded and the application is Healthy.

## Setup (once)
1. Protect `main` (pull requests, required check *validate*, CODEOWNERS review; allow the GitOps bot App to push to
   `main` for dev deployments only — [github.md](https://github.com/Voice-AI-JZ/voice-ai-application/blob/main/docs/aws/github.md)).
2. Fill `environments/*/values.yaml` from the Terraform outputs.
3. On the non-prod admin host: `bootstrap/apply.sh` (again whenever a `bootstrap/*.yaml` file changes;
   `bootstrap/applications/` is synced by the root Application).
4. GitHub environments `promote-qa`, `promote-staging`: variable `GITOPS_APP_ID`, secret `GITOPS_APP_PRIVATE_KEY`.

## Validate locally
`bash scripts/validate.sh` and `python3 -m pytest scripts/tests` (needs helm; kubeconform/checkov optional).
