# Security Policy

VirtualGPU runs on developers' machines and in CI, imports the kernels you point it at, and ships wheels that people install. Thank you for helping keep that safe.

## Reporting a vulnerability

Please do not open a public issue or pull request for a security problem.

Report it privately with Report a vulnerability on the Security tab of the repo the problem is in. If you are not sure which repo, use https://github.com/VirtualGPU/VirtualGPU/security/advisories/new. Only you and the maintainers can see the report. You can also email mail@virtualgpu.site.

Please include:

- What is affected (Python package, CLI, Rust core, wheels, release workflow) and the version you tested
- Steps to reproduce, ideally a short proof of concept
- What an attacker gains, and what access they need first

## What happens next

| Step | Target |
| --- | --- |
| First reply | 3 days |
| Confirmed or declined, with a severity score | 7 days |
| Fix released for critical and high | 30 days |
| Fix released for medium and low | 60 days |
| Advisory published | When the fixed version is out |
| Latest you may go public | 90 days after the report, unless we agree on another date |

These are targets for a small team. If we are going to miss one, we tell you in the advisory. We ask GitHub for a CVE for every confirmed problem and publish the advisory once users can update. Please keep the details private until then.

## Scope

In scope:

- The `virtualgpu` Python package and CLI, and the Rust core (https://github.com/VirtualGPU/VirtualGPU)
- Parsing of GPU profiles, Kernel IR files, caches and reports: a crafted file doing more than failing to load is a bug
- The wheels and source archives on GitHub Releases, and the workflows that build and publish them
- The microbenchmark suite and the profile collector

Out of scope:

- Prediction accuracy. A wrong ranking is a bug, report it as an issue
- Running a kernel or module you chose to import. VirtualGPU imports the Triton module you name, like Python does
- Attacks that need write access to your machine, your virtual environment or the repo
- Denial of service by sheer input size, spam, and social engineering of maintainers or users
- Scanner or AI tool output that has not been checked by hand
- Problems only in releases older than the latest one

## Supported versions

Only the latest release gets security fixes. Please update before reporting.

## Safe harbor

If you act in good faith under this policy, we will not take legal action against you or report you to anyone for your research. Good faith means you:

- Only test against your own machines and accounts
- Stop as soon as you can show the problem, and do not read, change or delete other people's data
- Give us a fair chance to fix the problem before you share details

If something you want to try is not clearly covered, ask in the advisory first.

## Credit

You are credited in the GitHub advisory unless you ask not to be. Tell us in the report if you want a different name or link.

VirtualGPU is free and has no paid bug bounty.
