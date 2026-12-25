# Anthony McAniff

**Infrastructure and Platform Engineering Lead.** New York City.

I have 20 years running large enterprise distributed systems where downtime costs money. Twelve years were spent on Wall Street, at Fidessa and Tradeweb, keeping trading platforms and client FIX connectivity up. Since 2019, at IBM and Kyndryl, the work has been hybrid cloud for large regulated clients: OpenShift, OpenStack and automation across on-prem data centers, AWS, Azure and Google Cloud.

I build and test solutions in my own secure infrastructure sandbox before deploying them to the enterprise: the Blue Sail Technologies hybrid cloud / AI frontier sandbox and enterprise testing environment. I founded Blue Sail Technologies, an AI-native company that has been hybrid cloud from the start: a distributed Kubernetes cluster spanning on-prem to AWS, Azure and Google Cloud. The write-up is at **[theclamlife.com](https://theclamlife.com)**.

## Start here

| Page | What it is |
|---|---|
| [Experience](https://theclamlife.com/experience/) | Twenty years of enterprise work, story by story: the problem, what I built, the result and the stack |
| [Hybrid cloud](https://theclamlife.com/hybrid-cloud/) | Client data centers joined to AWS, Azure and Google Cloud, and a pilot-light disaster-recovery site on AWS that I failed over and back live |
| [The platform](https://theclamlife.com/platform/) | A distributed cluster run like production, layer by layer: what ran, why, and what broke |
| [AI serving](https://theclamlife.com/ai-serving/) | One GPU node, nineteen tenants, and the outage that produced a gateway |
| [AI engineering](https://theclamlife.com/ai-engineering/) | An open-weight model changed under measurement: an adapter trained overnight behind a gate, one behavior removed from its weights, steering at run time, with the vector database and speech input beside it |
| [Operators](https://theclamlife.com/operators/) | A Kubernetes operator written by AI coding agents working to my plan, my review and written rules |
| [How this site runs](https://theclamlife.com/how-this-site-runs/) | One small AWS server that configures itself from Git, with no stored keys |

## Code you can read

- **[aws-infra](https://github.com/mcman2017/aws-infra)**: the AWS infrastructure behind the site. CloudFormation, Terraform, Ansible, and GitHub Actions signing in with OIDC.
- **[theclamlife.com](https://github.com/mcman2017/theclamlife.com)**: the site itself. Every number on it comes from one file, and a checker fails the build on one that does not.
- **[eddie](https://github.com/mcman2017/eddie)**: a hackathon entry that turns a machine-checked proof into prose a person can read. Its spend governor kept 4,306 model calls under a $10 limit.
- **[murray](https://github.com/mcman2017/murray)**: one agent built from several models, evaluated out of sample against single models, with its failures written up.
- **[security-dashboard](https://github.com/mcman2017/security-dashboard)**: a Headlamp plugin and a small backend that run Trivy scans as cluster jobs.

Most of Blue Sail's code is in private repositories: the cluster, its secrets platform, its GitOps tree, the LLM gateway and the disaster-recovery site. The site describes them, and I am glad to walk through any of them on a call.

## How I work

I prove a technology on my own platform first, then deploy it in the enterprise. I plan, review and decide; AI coding agents write most of the code. They work read-only by default, under rules I wrote, and every change to a running system waits for my approval. Bash, Python, Perl, JavaScript and Ansible I write by hand.

## Background

- **Fidessa**, 2007 to 2015: production support and FIX connectivity for 50+ hosted trading firms, on Unix, with Tcl and Perl.
- **Tradeweb**, 2015 to 2019: production engineering on Linux. I built Spiderweb, a Node.js and React monitor that emailed clients when their FIX connection went down and took client connection uptime from 65% to 99%, and led a two-year program that moved client connections to SHA-256.
- **Axoni**, 2019: AWS only, at an early-stage blockchain company.
- **IBM and Kyndryl**, 2019 to now: hybrid cloud for financial-services, healthcare and government clients, with Red Hat Enterprise Linux, OpenShift, OpenStack, Kubernetes, Ansible and Terraform. Firmware automation across 2,000+ servers in 20 OpenStack clusters, and an OpenShift cluster delivered in about an hour where the process took six months or more.
- **Blue Sail Technologies**, 2025 to now: founder and principal engineer of an AI-native company, run alongside my role at Kyndryl.
- M.S. Computer Science, Stevens Institute of Technology.
- Six certifications in 2026: four from AWS and two from Google Cloud.

[LinkedIn](https://www.linkedin.com/in/anthony-mcaniff/) · [Resume](https://theclamlife.com/resume/)
