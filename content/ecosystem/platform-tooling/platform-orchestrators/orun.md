+++
title="orun"
url="/platform-orchestrators/orun"
+++

# orun

**Claim:** Open-source platform orchestrator that runs from your repository, with no server or cluster

**Focus:** orun is a command-line platform orchestrator. Developers declare each component in a file next to its code. Platform teams declare the environments, their order, and what each type of component must pass. orun compiles both into one plan that can be reviewed in a pull request, then runs it.

**Website:** [orun.dev](https://orun.dev/)

**Docs:** [orun.dev/docs](https://orun.dev/docs/learn/platform-orchestrator/)

### Details

| Details                    |                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| DevOps Knowledge Required? | For the platform team, yes. Developers write one short YAML file per component                                   |
| Self-hosted                | Yes. It is a single binary that runs in a shell or in your CI                                                    |
| Orchestrator               | Anything a step can call: Terraform, Helm, Cloudflare Workers, scripts                                           |
| Integration Concept        | Steps run in a shell, in Docker or on GitHub Actions. Rules are versioned and can be shared as OCI artifacts     |
| Setup time first app       | One service with two environments takes six short YAML files                                                   |
| Source                     | Open (MIT)                                                                                                       |
| Use Case                   | Teams that keep services and infrastructure in Git and want changes planned and ordered across environments      |
| Total Cost of Ownership    | Free. An optional hosted service, [Orunbase](https://orunbase.com/pricing/), adds shared state and live runs     |
| Adoption                   | Early. In production at Sourceplane, which maintains it, and for its product Orunbase                             |

{{< button href="https://orun.dev/" target="_blank" >}}
-> orun
{{< /button >}}

### What is orun?

orun is a platform orchestrator, not a complete Internal Developer Platform. It covers the step between what a developer declares and what runs in each environment. A portal can sit above it, and tools such as Terraform and Helm do the work below it.

It resolves configuration ahead of time. For each change, orun reads the component files and the platform's rules, fills in the values for every environment, and writes a plan. The same inputs give the same plan, so a team can review it before anything runs.

### Where it fits, and where it doesn't

orun suits teams whose platform already lives in Git and CI. It has no API for requesting resources on demand and no resource-matching engine, and it does not read Score files. Teams that want those should look at the other tools on this page.

### A brief history of orun

orun is developed by [Sourceplane](https://sourceplane.ai/), a company in Kerala, India. The public repository dates from February 2026 and is released under the MIT license.

### Core features of orun

- **Component declarations:** One YAML file next to the code says what a component is, which environments it runs in, and its parameters.
- **Rules by type:** Platform teams define a schema and a job for each type of component. A component that does not match its schema is refused when the plan is made.
- **Environment order:** Production can be made to wait for staging, and a failed job stops the jobs that depend on it.
- **Reviewable plans:** The plan lists every job, command and dependency with its values filled in.
- **Changed-only planning:** In a monorepo, orun can plan only the components that a commit touched.
- **Agent access:** An MCP server lets coding agents read the same component catalog and rules.
