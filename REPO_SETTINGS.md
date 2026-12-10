# Repository settings

Security, protection, website and npm registry settings were read back on 2026-11-28. Earlier observations retain their read-back dates.

| Setting | Expected value | Read-back |
|---|---|---|
| Visibility | Public after owner approval of the flip | Public (read 2026-10-25) |
| About description | Background Mac computer control for AI agents: desk tools, a fresh runner subagent, retry guards and a transcript token meter, installed with one command | Matches, 153 characters (read 2026-10-25) |
| Website | https://lean-computer-use.aunysillyme.dev | Matches live GitHub About homepage (read 2026-11-28; 301-redirects to https://aunysillyme.dev/projects/lean-computer-use/) |
| Topics | agent-skills, claude-code, computer-use, native-apps, macos, cua-driver, cua, token-efficiency, subagents, accessibility, cli, developer-tools, ai-agents, macos-automation, mcp, claude-skills, coding-agents, desktop-automation, claude-code-hooks, gui-agent | 14 existing topics live on GitHub (read 2026-11-28); owner topic sync replaces generic `npm` and fills all 20 topic slots |
| Default branch | main | main (read 2026-10-25) |
| Required status | Repository checks | Required on main (read 2026-10-25); first run after the public flip, result recorded in the release log |
| Branch protection | Solo owner: required status check Repository checks; no force pushes; no deletions; no required pull-request reviews; admins may bypass | Read back 2026-11-10: force pushes and deletions blocked, admins exempt; checks Repository checks, pull-request reviews none (read 2026-10-25) |
| Private vulnerability reporting | Enabled | Enabled (read 2026-11-10) |
| Secret scanning and push protection | Enabled | Both enabled (read 2026-11-10) |
| Actions permissions | Read contents by default; publish identity only in publish job; require full-SHA action pins; do not allow Actions to approve pull requests | Default workflow token read-only; full-SHA pinning required; Actions cannot approve pull requests (read 2026-11-10); identity token held only by the publish job (`test/release-workflow.test.mjs`) |
| Release tag ruleset | Active `Protect release tags` ruleset on `refs/tags/v*`, blocking updates and deletions | Active and blocking updates and deletions (read 2026-11-10) |
| Release environment | Environment `release`: deployments from `v*` tags only, no required reviewer | Read back 2026-12-09: no reviewer, tag policy `v*` (2026-10-25: reviewer aunysillyme) |
| Dependabot alerts and security updates | Enabled | Both enabled (read 2026-11-10) |
| Code scanning | CodeQL default setup | Configured (read 2026-11-10) |
| npm Trusted Publisher | aunysillyme / lean-computer-use / release.yml / environment `release` | Verified on `0.1.5` (`npm view lean-computer-use dist.attestations` present, published 2026-11-13; read 2026-11-28) |
| npm package ownership | lean-computer-use | Published through `0.1.5` under Auny LLC (read 2026-11-28) |

The description and topics must match `package.json` and `.repo-build/facts.json`.
Record a date and actual observation after applying each setting.
The canonical sibling set is maintained outside this repository; its row update is an owner step.
