+++
title="Zipline"
url="/ci-tools/zipline"
+++

# Zipline

Zipline is a hosted service that runs GitHub Actions jobs on Linux x86-64 virtual machines. It is an alternative to the runners of GitHub and to a runner fleet that the platform team operates itself. Workflows and secrets stay in GitHub.

{{< button href="https://zipline.fast/" target="_blank" >}}
-> Zipline
{{< /button >}}

- A job moves to Zipline with its `runs-on` label, so a platform team can set the runner once in a shared reusable workflow or template
- Nine sizes from 2 to 64 vCPU, with Ubuntu 24.04 or 26.04 and Docker
- Each job gets a new virtual machine, which is deleted when the job ends
- Costs can be ranked by run, job, repository or workflow, and exported as CSV
- Billed by the millisecond at $0.001 per vCPU-minute, with 12,000 vCPU-minutes free every month
- macOS, Windows, Arm and GPU jobs stay on other runners
