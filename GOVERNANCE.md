# Governance

VirtualGPU is run by a small team. This file says who decides what, who does which job, and how the project keeps going if someone is away. It covers every repo in the [VirtualGPU](https://github.com/VirtualGPU) organization.

## Roles

| Role | Who | What they do |
| --- | --- | --- |
| Lead maintainer | [LukeGus](https://github.com/LukeGus) (Luke Gustafson) | Sets direction, has the final say, owns the repo settings and workflows, cuts releases, handles security reports. |
| Maintainers | [ZacharyZcR](https://github.com/ZacharyZcR) | Builds the model, runs the hardware evaluations, reviews and merges pull requests, triages issues and security reports. Admin on every repo. |
| Contributors | Anyone | Open issues and pull requests, measure and send GPU profiles, help others. |
| Bots | Dependabot | Keeps dependencies current. Acts only through pull requests the maintainers review. |

Tasks the roles must do:

- Answer security reports within the times in [SECURITY.md](SECURITY.md).
- Keep every change to `main` green on the required checks.
- Follow the evaluation rules: preregister, seal, freeze, then score, and publish the result either way.
- Follow and enforce the [Code of Conduct](CODE_OF_CONDUCT.md).

## How decisions are made

Most decisions happen in the open, in issues and pull requests. A maintainer can merge a change once its checks pass. When people disagree, the lead maintainer makes the call and says why.

Bigger changes get a public issue first: changing the verdict rule, the pass criteria of an evaluation, the profile format or the Kernel IR schema. The plan is in the [roadmap](https://github.com/VirtualGPU/VirtualGPU/blob/main/ROADMAP.md).

## If someone is away

Both maintainers are admins on every repo and can review, merge and release. If the lead maintainer stops answering for 30 days, the remaining maintainers decide who leads.

## Becoming a maintainer

Contributors who have made good changes and reviews over a few months can be invited by the lead maintainer, after talking with the other maintainers. Maintainers who step back keep their credit and lose their access.

## Changing this file

Changes to this file go through a pull request and need the lead maintainer's approval.
