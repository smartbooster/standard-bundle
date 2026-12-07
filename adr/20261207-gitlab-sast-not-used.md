# GitLab SAST not used

**Context** : GitLab SAST (Free tier, Semgrep) costs CI minutes on top of PHPStan and Psalm. On PHP it only has 9 rules : `eval`, `assert`,
`phpinfo`, command execution, backticks, weak crypto, `ftp_*`, `mcrypt_*` and file inclusion from user input.

**Goal** : drop the GitLab SAST job without losing a PHP check.

**Selected solution** : add the missing functions to PHPStan `disallowedFunctionCalls`. Backticks are already banned with `shell_exec`
(this corrects `20260709-php-security-audit-migration.md`, which says they cannot be banned by presence), and file inclusion is covered by
Psalm taint analysis. The JavaScript comparison is in `docs/sast.md` of smartbooster/standard-security.

**Impact** : projects no longer include the SAST template from Gitlab. A project using one of the newly banned functions fails PHPStan.
