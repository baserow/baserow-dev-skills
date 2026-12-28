---
name: fix-security-issue
description: Fix a high or critical security issue in Baserow without disclosing it before the release. Checks that the work stays in the private security repo and follows the security team's process. Use when the user asks to fix a vulnerability, security report, security scanner finding, GitHub advisory (GHSA) or CVE, or to open, publish or move a PR for a security fix.
---

# fix-security-issue

For members of the Baserow security team, and only for **high** and
**critical** vulnerabilities. Low and medium ones are fixed with a normal PR in
the public repo.

High and critical fixes are prepared in the team's
private repo, and the full process is described in that repo's wiki. This
skill holds the rules that apply before you have read it.

If the user found a vulnerability but isn't on the security team, stop and
point them to `SECURITY.md`. Don't open an issue or a PR.

## Rules

These apply to high and critical issues, and to any issue without an agreed
severity.

- Never push a security fix to a public repo, and never put its details in a
  public issue, PR, commit message or branch name, unless the user explicitly
  asks to publish that fix.
- Don't send the report or the diff to other external services.
- A request to fix or review an issue is not a request to publish it.
- This skill is public. Don't add details about the private repo or about
  specific issues to it.

## Workflow

### 1. Check the severity

Use the severity from the advisory or report. If there is none, suggest one
with a short reason and ask the user to confirm it. Don't lower a severity
yourself.

If the user confirms it is low or medium, stop using this skill and make a
normal PR.

### 2. Check where you are

Ask the user for the private repo if you don't know it. Then, in the checkout
you are about to work in:

```bash
git remote -v
gh repo view <owner>/<repo> --json visibility --jq .visibility
```

The repo you push to must report `PRIVATE`. If it doesn't, don't commit or
push there. Ask the user for the private checkout.

### 3. Read the process

```bash
git clone git@github.com:<owner>/<repo>.wiki.git <temporary folder>
```

Read the "Security fix flow" page and follow it. If you can't open it, stop
and ask the user. Don't guess the steps.

### 4. Confirm, fix and prove it

1. Confirm the issue in the code and reproduce it with a test.
2. Fix the root cause. Look for the same mistake in nearby code, and report
   what you find as separate issues.
3. Check that the test passes with the fix and fails without it.
4. Get a review from a session that did not write the code.

### 5. Open the private PR

Check the visibility again right before you push. Open one PR per issue in the
private repo, with the root cause, the fix and the test steps.

### 6. Publish only when asked

Publishing can't be undone. Before you do it, show the user the complete diff,
the target repo, and the title, branch name and commit message. Continue once
they confirm, and follow the wiki page for the rest.
