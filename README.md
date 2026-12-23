# Anthony McAniff

**Enterprise platform architect, builder and operator.** New York City.

I spent twelve years keeping trading systems up on Wall Street, at Fidessa and Tradeweb, and seven more delivering OpenShift and OpenStack platforms for large regulated clients at IBM and Kyndryl. Then I built the Blue Sail Technologies hybrid cloud / AI frontier sandbox and enterprise testing environment, from bare metal: nine nodes of Kubernetes, with a GPU node serving local models.

On 13 December 2026 a fire destroyed it. Everything in Git survived. The write-up, and the first workload rebuilt on AWS, are at **[theclamlife.com](https://theclamlife.com)**.

## Start here

| Page | What it is |
|---|---|
| [The fire](https://theclamlife.com/fire/) | A post-incident review of my own system: what survived, what did not, and what I had not designed for |
| [The platform](https://theclamlife.com/platform/) | Nine nodes, layer by layer: what ran, why, and what broke |
| [AI serving](https://theclamlife.com/ai-serving/) | One GPU, nineteen tenants, and the outage that produced a gateway |
| [Operators](https://theclamlife.com/operators/) | A Kubernetes operator written by AI coding agents working to my plan, my review and written rules |
| [How this site runs](https://theclamlife.com/how-this-site-runs/) | One small AWS server that rebuilds itself from Git, with no stored keys |

## Code you can read

- **[aws-infra](https://github.com/mcman2017/aws-infra)**: the AWS infrastructure behind the site. CloudFormation, Terraform, Ansible, and GitHub Actions signing in with OIDC.
- **[theclamlife.com](https://github.com/mcman2017/theclamlife.com)**: the site itself. Every number on it comes from one file, and a checker fails the build on one that does not.
- **[eddie](https://github.com/mcman2017/eddie)**: a hackathon entry that turns a machine-checked proof into prose a person can read. Its spend governor kept 4,306 model calls under a $10 limit.
- **[murray](https://github.com/mcman2017/murray)**: one agent built from several models, evaluated out of sample against single models, with its failures written up.
- **[security-dashboard](https://github.com/mcman2017/security-dashboard)**: a Headlamp plugin and a small backend that run Trivy scans as cluster jobs.

Most of the Blue Sail Technologies code is in private repositories: the cluster, its secrets platform, its GitOps tree and the LLM gateway. The site describes them, and I am glad to walk through any of them on a call.

## How I work

I plan, review and decide; AI coding agents write most of the code. They work read-only by default, under rules I wrote, and every change to a running system waits for my approval. Bash, Python, Perl, JavaScript and Ansible I write by hand.

## Background

- **Fidessa**, 2007 to 2015: production support and FIX connectivity for hosted trading firms.
- **Tradeweb**, 2015 to 2019: production engineering. I built a real-time monitor of client FIX feeds and led a two-year programme that moved client connections to modern cryptography.
- **IBM and Kyndryl**, 2019 to now: OpenShift, OpenStack and automation platforms for financial-services, healthcare and government clients.
- M.S. Computer Science, Stevens Institute of Technology.
- Six certifications in 2026: four from AWS and two from Google Cloud.

[LinkedIn](https://www.linkedin.com/in/anthony-mcaniff/) · [Resume](https://theclamlife.com/resume/)
