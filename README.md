# onward-photos-infra

Infrastructure for the Onward Logistics delivery photo service, as AWS
CloudFormation. Everything is deployed by **CloudFormation GitSync**: a push to
`main` is the deployment. The application lives in a separate repository,
`onward-photos-app` (Python, Django).

Regions: primary `eu-central-1` (application, database, photo bucket) and
second `eu-west-1` (replica photo bucket only).

## Stacks

| Stack (`onward-dev-photos-…`) | Region | Template | What it makes |
|---|---|---|---|
| `network` | primary | `templates/network.yaml` | VPC over 2 AZs, public/app/db subnets, NAT per AZ, S3 endpoint, security groups |
| `registry` | primary | `templates/registry.yaml` | ECR repository (immutable tags, scan on push, keeps the last 20 images) |
| `replica-bucket` | **second** | `templates/replica-bucket.yaml` | Replica S3 bucket (versioned, private, encrypted) |
| `photo-bucket` | primary | `templates/photo-bucket.yaml` | Private photo bucket with versioning and replication to the replica |
| `database` | primary | `templates/database.yaml` | RDS PostgreSQL Multi-AZ; password generated and held in Secrets Manager |
| `app` | primary | `templates/app.yaml` | ECS Fargate service, internet-facing ALB, IAM (managed policies only) |
| `cdn` | primary | `templates/cdn.yaml` | CloudFront; caches `/photos/*` |

`deployments/dev/*.yaml` is one GitSync deployment file per stack (template,
parameters, tags). `bootstrap/` holds the templates that switch GitSync on.

## Building from scratch

```bash
ENV=dev; OWNER="Jordan Steve"; TAGS="Project=onward Environment=$ENV"
PRIMARY=eu-central-1; SECOND=eu-west-1
```

1. **Connections.** Reuse the approved GitHub connection in `$PRIMARY`. In
   `$SECOND` deploy `bootstrap/connection.yaml` as `onward-dev-photos-connection`
   and approve it once in the console (*Developer Tools → Settings → Connections*).
2. **Placeholders.** GitSync only updates stacks that exist:
   `aws cloudformation deploy --template-file bootstrap/placeholder.yaml --stack-name onward-$ENV-photos-<name> --tags $TAGS Owner="$OWNER"`
   for `network` and `registry` in `$PRIMARY`, and `replica-bucket` in `$SECOND`.
3. **GitSync.** Deploy `bootstrap/gitsync.yaml` in `$PRIMARY` (creates the role and
   syncs) with `DeployPhase=1`, then `bootstrap/gitsync-replica.yaml` in `$SECOND`.
4. **Phases.** Create the next placeholders and raise `DeployPhase`:
   2 = `photo-bucket`, `database`; 3 = `app`; 4 = `cdn`; 5 = `pipeline`.
5. **First image.** Before phase 3, build and push one image by hand (tag = commit)
   and set it as `ImageTag` in `deployments/dev/app.yaml`. The service starts
   from it.
6. **Releases.** From phase 5 on, a push to `main` in `onward-photos-app` releases it:
   CodePipeline -> CodeBuild (tests, image to ECR, `taskdef.json`) -> CodeDeploy
   blue/green, with automatic rollback if the new tasks are unhealthy. Do not
   change `ImageTag` after that: CloudFormation cannot change the task definition
   of a service CodeDeploy controls.

## Notes

- No inline IAM policies; no credentials in the repository. RDS generates the
  database password; Secrets Manager generates the Django key and the
  CloudFront-to-ALB header secret.
- The ALB only accepts connections from CloudFront (managed prefix list on its
  security group), and the app answers 403 unless a request carries the secret
  header CloudFront adds (`/health` excepted, for load balancer health checks).
  The listener forwards everything because CodeDeploy switches releases by
  changing its default action.
- CloudFront reaches the ALB over HTTP (no domain or certificate yet).
