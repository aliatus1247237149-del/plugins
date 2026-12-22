# Source and security scope

Upstream: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
Pinned source commit: 08bf7cb659675b8a5a7957904bc36315f0f798fe
License: MIT (see LICENSE.txt). The original catalogs, reference documents and four core Python modules are retained; SKILL.md is adapted for an offline and approval-gated workflow.

Audit observations:
- The selected Python modules search local CSVs, use a closed reasoning-rule grammar and standard-library imports; design_system.py can create local files on explicit persistence. No direct network calls or package dependency imports were observed in the selected modules. This is a static assessment, not a security guarantee or runtime test.
- The upstream npm installer has external dependencies (chalk, commander, ora, prompts), GitHub API/release downloads, optional GitHub-token access, archive extraction and filesystem modification. It is not installed or run.
- Upstream preview.py can generate external Google Fonts links. It is deliberately omitted; --preview must not be used. Related external font URLs in catalogs are reference text only.
- The repository also contains other skills and online logo generation integrations. Those are not included, and API providers must not be invoked by this skill.
- Direct source file reads do not authorize third-party script execution. Do not execute scripts without the user's separate explicit authorization. Do not use remote fonts, external APIs, CDNs, telemetry or network-dependent examples. Use synthetic descriptions when searching and never export confidential business data.
- No dynamic execution tests were performed on the upstream modules. Re-audit before updates; never silently download or update. 
