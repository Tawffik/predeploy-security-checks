# Pre-deploy security checks (Zero Track Sec, Ep12)

A free GitHub Actions file that runs three checks on every push:

1. Secret scan with Gitleaks
2. Dependency check with OWASP Dependency-Check (fails on CVSS 7 or higher)
3. A guard that fails the build if `.env`, `.sql`, `.bak` or `.pem` files are tracked

Copy `.github/workflows/predeploy-checks.yml` into your own project. See `CHECKLIST.md` for the one-page checklist.

Tested on throwaway branches: a planted token-shaped string failed the Gitleaks step, a pinned vulnerable lodash failed the dependency step, and a planted `.env.backup` failed the guard. A clean project passed.

Limits: automation catches repeated mistakes, not business logic or permission design. Those need a human review. Educational use. Run it only on your own projects. The Ep12 audio is AI-generated.

Notes:
- The Dependency-Check step is pinned to a commit, not `@main`, so a change upstream cannot alter your build. Update the pin on purpose.
- `.env.example`, `.env.sample` and `.env.template` are allowed by the guard. Anything else starting with `.env` fails it.
- The `.pem` rule also blocks public certificates. Remove it from the pattern if you track those.
- The Gitleaks action is free for personal accounts. Organisation accounts need a Gitleaks licence key.
