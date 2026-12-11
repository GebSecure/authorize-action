# GebSecure authorize action

Ask GebSecure whether a GitHub Actions workflow may perform an action, such as a production deploy, before it
runs. The decision follows your GebSecure policies: the step passes on `ALLOW`, fails on `DENY`, and on
`APPROVAL_REQUIRED` waits for a person to approve or reject the request in the GebSecure console. Every decision
is recorded in the GebSecure audit log with the workflow's repository, commit, actor and run.

## Usage

1. In the GebSecure console, register the pipeline as an identity of type **CI/CD pipeline** and copy its client
   secret.
2. Add the secret to the repository as `GEBSECURE_CLIENT_SECRET`.
3. Add a policy for the action, for example "deploys to production need approval outside business hours".
4. Put the action in front of the step it guards:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      GEBSECURE_CLIENT_SECRET: ${{ secrets.GEBSECURE_CLIENT_SECRET }}
    steps:
      - uses: actions/checkout@v4
      - uses: gebsecure/authorize-action@v0
        with:
          action: deploy:create
          resource: aws:production
          context: '{"service": "billing-api"}'
      - run: ./deploy.sh # runs only when GebSecure allows it
```

To decide in later steps instead of failing, set `fail-on-deny: 'false'` and read the outputs:

```yaml
      - id: gate
        uses: gebsecure/authorize-action@v0
        with:
          action: deploy:create
          resource: aws:production
          wait: 'false'
          fail-on-deny: 'false'
      - if: steps.gate.outputs.decision == 'APPROVAL_REQUIRED'
        run: echo "Approve it here: ${{ steps.gate.outputs.approval-url }}"
```

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `action` | (required) | Action to authorize, e.g. `deploy:create` |
| `resource` | (required) | Resource, e.g. `aws:production` |
| `context` | `{}` | Extra context as a JSON object; `github` (repository, ref, sha, actor, workflow, run id, event) is always added |
| `wait` | `true` | Wait for a human approval when policy requires one |
| `timeout` | `1800` | Seconds to wait for the approval |
| `poll-interval` | `5` | Seconds between approval checks |
| `fail-on-deny` | `true` | Fail the step on `DENY` or when approval is not granted |
| `dry-run` | `false` | Evaluate without recording usage or creating an approval request |
| `api-url`, `gateway-url` | GebSecure cloud | For self-hosted or regional deployments |
| `cli-version` | `^0.2.0` | Version of `@gebsecure01/cli` to install |

## Outputs

`decision` (`ALLOW`, `DENY` or `APPROVAL_REQUIRED`), `decision-id`, `approval-id` and `approval-url`.

## Credentials

The action reads `GEBSECURE_CLIENT_SECRET` (recommended: the pipeline's own identity) or `GEBSECURE_API_KEY`
from the job environment. Pass them from repository secrets with `env:`, never as inputs. The pipeline's
credential is all it needs: an approval is single use and bound to the exact request.

The action runs `gebsecure authorize` from the [GebSecure CLI](https://docs.gebsecure.com/reference/cli.html),
which works the same in any other CI system:

```sh
gebsecure authorize deploy:create aws:production --wait   # exit 0 allow, 10 deny, 11 not approved
```

This directory is the source of `gebsecure/authorize-action`; it is published there when the CLI is released.
