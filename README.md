# The Family Rounders Cup

A serverless AWS web app for a family rounders tournament: captains log in,
add players and submit scores, and everyone sees a live league table and
bracket from their phone. Built as my AWS portfolio project.

[![CI](https://github.com/CyberCourtney/family-reunion-sports-day/actions/workflows/ci.yml/badge.svg)](https://github.com/CyberCourtney/family-reunion-sports-day/actions/workflows/ci.yml)
[![Deploy](https://github.com/CyberCourtney/family-reunion-sports-day/actions/workflows/deploy.yml/badge.svg)](https://github.com/CyberCourtney/family-reunion-sports-day/actions/workflows/deploy.yml)

**Live app:** https://d23lzmogmj156y.cloudfront.net/

![Architecture diagram: browser and GitHub Actions on the outside, an AWS Cloud boundary containing CloudFront and S3 for frontend delivery, API Gateway and Cognito for API and auth, Lambda for compute, and DynamoDB for data, with an IAM role and CloudFormation handling deploys](docs/images/architecture-diagram.svg)

**Stack:** CloudFront + S3 (frontend) · API Gateway + Cognito (API and
auth) · Lambda (Node.js) · DynamoDB (on-demand) · all defined in
CloudFormation and deployed by GitHub Actions over OIDC, with no stored
AWS keys.

## Why I built it

It started with rain. Halfway through the final of our family rounders
tournament, the sky opened, the paper scoresheet turned to mush, and
nobody could agree what the score actually was. We ended up tracking it
on a phone instead. That worked for one match, but a phone isn't a league
table, a match history, or something four different captains can update
from a soggy field next year.

So this is that, done properly. A serverless web app for the tournament:
four teams log in as captains, add players, and submit match results, and
everyone can see a live league table, match history, and tournament
bracket, from a phone, rain or shine.

**It's also my AWS portfolio project.** I'm switching into cloud/AWS work
and wanted to show real hands-on experience, not just a stack of
certificates. And honestly, the problem shape here is a good excuse for
proper cloud architecture: it has to work on a phone, for people who
aren't technical, one day a year, and it can't cost anything the other
364 days. That's basically why it's serverless with on-demand billing
(paying for a server to sit idle all year for one tournament makes no
sense), and why I used Cognito instead of building my own login system
(four captains needing a simple, secure login is exactly what it's for).
Everything's defined as code and deployed through a real CI/CD pipeline,
and I've kept the actual bugs I hit building this in here too, not just
the polished end result.

<p align="center">
  <img src="docs/images/screenshot-home.jpg" alt="Home page: countdown, teams, and tournament bracket" width="170">
  <img src="docs/images/screenshot-login.jpg" alt="Captain login" width="170">
  <img src="docs/images/screenshot-add-player.jpg" alt="Add Player form, captain-only" width="170">
  <img src="docs/images/screenshot-log-match.jpg" alt="Log Match form with stepper inputs, captain-only" width="170">
  <img src="docs/images/screenshot-results.jpg" alt="Results page: league standings and match history" width="170">
</p>

## Skills demonstrated

**AWS:** Lambda · API Gateway · DynamoDB · Cognito · S3 · CloudFront ·
IAM (least privilege, OIDC federation) · CloudFormation · CloudTrail ·
Budgets · CloudWatch · EventBridge · SNS

**Practices:** infrastructure as code, CI/CD, keyless deployment auth (no
long-lived AWS credentials in the pipeline), scoped IAM over
admin-everywhere, monitoring with automated remediation, tested backup
and restore, and root-causing real incidents with real tooling instead of
guessing.

**Frontend:** React, TypeScript, Vite, TanStack Query, Tailwind CSS.

## Architecture

The diagram at the top shows the whole system. It's fully serverless, so there are no servers to patch and I only pay
for what actually gets used. Everything above is defined as code in
[`cloudformation/template.yaml`](cloudformation/template.yaml).

## CI/CD

Two GitHub Actions workflows:

| Workflow | Runs when | What it does |
|---|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | A pull request into `main` | Lints and builds the frontend (which also type-checks it), syntax-checks every Lambda, and runs `cfn-lint` on the template. Has **no AWS credentials at all**, so nothing in a PR can touch the live account. |
| [`deploy.yml`](.github/workflows/deploy.yml) | A push to `main` (so, a merge) | Packages the template and Lambda code, deploys the CloudFormation stack, forces a fresh API Gateway stage deployment, builds the frontend, syncs it to S3, and invalidates the CloudFront cache. |

`main` is protected. Changes have to go through a pull request and the
three CI checks have to pass before it can merge, and that applies to me
too. A direct push gets rejected.

`deploy.yml` only runs if something under `cloudformation/`, `lambda/`,
`frontend/` or the workflow itself changed, so a docs-only change doesn't
redeploy anything.

### How the deploy logs in to AWS (OIDC)

There are no AWS access keys stored in GitHub. Each deploy gets
short-lived credentials instead:

1. The `deploy.yml` job has `id-token: write`, so GitHub issues it a
   signed OIDC token saying which repo and branch it's running for.
2. `aws-actions/configure-aws-credentials` sends that token to AWS STS
   (`AssumeRoleWithWebIdentity`) for the `sports-day-github-actions-deploy`
   role.
3. The role's [trust policy](bootstrap/deploy-role-trust-policy.json)
   only accepts tokens from GitHub's OIDC provider, with audience
   `sts.amazonaws.com`, for **this repo's `main` branch**. A pull request,
   another branch or a fork can't assume it.
4. STS returns credentials that expire after about an hour, so there's
   nothing long-lived to leak or rotate.
5. The role's [permissions](bootstrap/deploy-role-policy.json) are scoped
   to this project's resources, and it can't edit its own policy
   ([IAM.md](docs/IAM.md)).

The first two deploys failed at step 3, and CloudTrail showed why: GitHub
puts the owner's and repo's numeric IDs in the token's `sub` claim, so the
trust policy has to match that exact form (see the note in
[`deploy.yml`](.github/workflows/deploy.yml)).

CloudFormation keeps the state of the stack itself, so there's no state
file to store or lock. The few things that sit outside the stack on
purpose (the deploy role, the artifacts bucket and so on) are listed in
[`bootstrap/`](bootstrap/README.md).

## Want the details?

- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**: the full reference.
  Data model, API contract, auth mechanics, security considerations (what's
  enforced and what's deliberately left out), and what I'd do differently
  for a real production deployment.
- **[docs/IAM.md](docs/IAM.md)**, **[docs/security-review.md](docs/security-review.md)**:
  who can do what and why, and what I found when I reviewed it.
- **[docs/NETWORKING.md](docs/NETWORKING.md)**: how traffic flows, the
  caching and throttling choices, and why the Lambdas aren't in a VPC.
- **[docs/dr-runbook.md](docs/dr-runbook.md)**: how to restore the data
  if something goes wrong, tested on a real failure.
- **[docs/ENGINEERING-LOG.md](docs/ENGINEERING-LOG.md)**: the actual
  build process, in the order it happened, including three real production
  incidents I hit along the way and how I root-caused and fixed each one.

## What's not built yet

A custom domain (needs a registered domain, so it's on hold), player
statistics beyond a headcount, and a multi-year archive. See
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#whats-not-built-yet) for why.
