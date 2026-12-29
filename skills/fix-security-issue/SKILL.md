---
name: fix-security-issue
description: Fix a security issue in Baserow without disclosing it before the release. Checks that the work stays in the private security repo and follows the security team's process. Use when the user asks to fix a vulnerability, security report, security scanner finding, GitHub advisory (GHSA) or CVE, or to open, publish or move a PR for a security fix.
---

# fix-security-issue

For members of the Baserow security team. Every security fix starts in the
team's private repo. The wiki of that repo describes the full process and says
what can go public. This skill holds the rules that apply before you have read
it.

If the user found a vulnerability but isn't on the security team, stop and
point them to `SECURITY.md`. Don't open an issue or a PR.

## Rules

- Never push a security fix to a public repo, and never put its details in a
  public issue, PR, commit message or branch name. The only exceptions are
  what the wiki allows once the team has agreed on the severity (step 3), and
  publishing an approved fix (step 6).
- Don't send the report or the diff to other external services.
- A request to fix or review an issue is not a request to publish it.
- This skill is public. Don't add details about the private repo or about
  specific issues to it.

## Workflow

### 1. Check where you are

Ask the user for the private repo if you don't know it. Then, in the checkout
you are about to work in:

```bash
git remote -v
gh repo view <owner>/<repo> --json visibility --jq .visibility
```

The repo you push to must report `PRIVATE`. If it doesn't, don't commit or
push there. Ask the user for the private checkout.

### 2. Read the process

```bash
git clone git@github.com:<owner>/<repo>.wiki.git <temporary folder>
```

Read the "Security fix flow" page and follow it. If you can't open it, stop
and ask the user. Don't guess the steps. Read it again for each fix, because
the process changes.

### 3. Check the severity

Use the severity the team agreed on. If there is none, suggest one with a short
reason and ask the user to agree on it with the team. Don't lower a severity
yourself, and don't treat the answer of one person as the team's decision.
Until the team has agreed, keep the work private. After that, the wiki says what
can go public.

### 4. Confirm, fix and prove it

1. Confirm the issue in the code and reproduce it with a test.
2. Fix the root cause. Look for the same mistake in nearby code, and tell
   the user what you find. Don't open issues for it.
3. Check that the test passes with the fix and fails without it.
4. Write the code, comments, tests and changelog so they describe the correct
   behaviour and not the attack. They become public later.
5. Get a review from a session that did not write the code.

### 5. Open the private PR

Check the visibility again right before you push. Open one PR per issue in the
private repo, with the root cause, the fix and the test steps.

The wording must be final before the PR is approved. If anything changes after
that, it needs a new approval.

### 6. Publish only when approved and asked

Publishing can't be undone. Do it only when both are true:

- The latest commit of the private PR is approved. Check this yourself. The
  user's confirmation doesn't replace the approval.
- The user asks you to publish that fix.

Then follow the wiki page. Publish exactly what was approved, without rewording
it. Before anything goes public, show the user the complete diff, the target
repo, and the title, branch name and commit message, and wait until they
confirm. Before the merge, check that the public changes match the approved
ones.
