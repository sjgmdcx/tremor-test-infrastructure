<h1><img src="docs/brand/tremor-banner.svg" alt="Tremor: Chaos-as-Code for Kubernetes" width="100%"></h1>

# tremor-test-infrastructure

Test infrastructure for [Tremor](https://github.com/sjgmdcx/tremor), the chaos-as-code runner. It holds the infrastructure as code that gives Tremor safe, non-production targets to test against. Pre-built experiments will live in [tremor-experiments](https://github.com/sjgmdcx/tremor-experiments).

Everything here was moved out of the Tremor repository with its commit history. Each moved commit names the Tremor commit it came from.

## AWS FIS test resources

Tremor's `tremor fis` command reads one EventBridge event. When FIS reports the experiment as `running`, Tremor starts an observe run of the experiment file. With `--stop-on-refute`, a refuted run calls FIS `StopExperiment`. FIS injects the fault. Tremor never does. See the Tremor README for the command itself.

![AWS architecture for the Tremor FIS test resources](docs/diagrams/aws-fis-test.svg)

The diagram uses the official AWS Architecture Icons. A PNG copy is in `docs/diagrams/aws-fis-test.png`.

The resources create one tagged EC2 instance, an FIS experiment template that stops it for five minutes, a role for FIS, a role Tremor runs as (`fis:GetExperiment` and `fis:StopExperiment` only), and an EventBridge rule into an SQS queue. Use a non-production account. Nothing in CI deploys them, and no account ids or credentials are committed. The account id in `aws/cdk/cdk.json` is the AWS documentation placeholder. Pick one of the three equivalent builds:

| Option | Path | Notes |
| --- | --- | --- |
| CloudFormation | `aws/cloudformation/fis-test.yaml` | Deploy with `aws cloudformation deploy`. Pass `RunnerPrincipalArn`. |
| Terraform | `aws/terraform/main.tf` | Set `runner_principal_arn` and `ami_id`. Run `terraform init` and `terraform plan` before apply. |
| AWS CDK (TypeScript) | `aws/cdk` | Set `runnerPrincipalArn` in `cdk.json`, then `npm ci`, `npx tsc` and `npx cdk deploy`. |

All three create the same resources, so pick the one your team already uses. Pulumi is not built yet.

What gets built, and what each piece is for:

| Resource | Purpose |
| --- | --- |
| EC2 instance tagged `tremor-chaos=test` | The only thing the experiment touches. Its Name tag is `tremor-fis-test`. |
| FIS experiment template | Stops every instance with the tag for five minutes (`startInstancesAfterDuration: PT5M`). It has no stop-condition alarm (`source: none`), so FIS will not halt it on its own. Use it only in a test account. |
| FIS service role | Lets FIS stop and start instances, and only those carrying the tag. |
| Tremor runner role | Lets the process running `tremor fis` call `fis:GetExperiment` and `fis:StopExperiment` on experiments. It cannot create, change or delete FIS templates or EC2 instances. Its trust policy names the principal you pass in. |
| EventBridge rule and SQS queue | The rule matches `aws.fis` events of type `FIS Experiment State Change` and sends them to the queue. |

How Tremor uses it:

1. Someone starts the FIS experiment from the template, with `aws fis start-experiment` or the console. Tremor does not start it.
2. FIS publishes state-change events. The rule delivers them to the SQS queue.
3. A consumer reads the queue and hands each event to Tremor, as a JSON file or on stdin, with the experiment id it should match: `tremor fis experiment.yaml --event - --fis-experiment-id EXP... --stop-on-refute`. Tremor observes the probes while the instance is stopped, and writes the usual run record.
4. If the observe run is refuted and `--stop-on-refute` is set, Tremor calls `StopExperiment` for that experiment id, which ends the fault early.

Two gaps to know about. The queue consumer is not built. Tremor reads an event that something else has already fetched, so the handler wiring (for example, a small Lambda or a cron job that reads the queue) is yours to write. And the queue is only a convenience. Tremor has no polling fallback, so a missed event means no observe run.

## Verification

CI runs static checks on every pull request and never touches an AWS account: `cfn-lint` on the CloudFormation template, `terraform fmt`, `init` and `validate` on the Terraform module, and `tsc` plus `cdk synth` on the CDK app. None of the three builds has been deployed by CI.

Tremor's unit tests use fake FIS and GitHub clients. They check Tremor's own logic, not the AWS event fields or the `StopExperiment` response against a live account.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
