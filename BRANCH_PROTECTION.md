Branch protection — how to apply (commands and curl examples)

The repository's default branch (e.g. "main") should have strict protection. Below are commands you can run locally (using GitHub CLI) or a curl example calling the GitHub API. You must run these from a machine where you have gh CLI installed or with a personal access token (PAT).

Recommended protections to apply for branch "main":
- Require pull request reviews before merging
- Require status checks to pass before merging (adjust contexts to your CI)
- Require code owner review
- Do not allow force pushes
- Do not allow branch deletion
- Enforce the rules for administrators (Include administrators = true)
- Restrict who can push (team or specific users)

1) Using GitHub CLI (gh) to set branch protection (example):

Replace OWNER and REPO and CI_CONTEXT with your repository values.

gh api --method PUT \
  -H "Accept: application/vnd.github+json" \
  /repos/OWNER/REPO/branches/main/protection \
  -f required_status_checks='{\"strict\":true,\"contexts\":[\"CI_CONTEXT\"]}' \
  -f enforce_admins=true \
  -f required_pull_request_reviews='{\"dismissal_restrictions\":{},\"dismiss_stale_reviews\":true,\"require_code_owner_reviews\":true}' \
  -f restrictions='{"users":["ox5qmuteb-dotcom"],"teams":[]}'

Notes:
- Adjust contexts list to match your CI checks names (e.g. "ci/test").
- The `restrictions` field restricts who can push; include the users/teams that should be allowed.

2) Using curl with a personal access token (PAT):

curl -X PUT \
  -H "Authorization: token YOUR_PAT" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/OWNER/REPO/branches/main/protection \
  -d '{
    "required_status_checks": {
      "strict": true,
      "contexts": ["CI_CONTEXT"]
    },
    "enforce_admins": true,
    "required_pull_request_reviews": {
      "dismissal_restrictions": {},
      "dismiss_stale_reviews": true,
      "require_code_owner_reviews": true
    },
    "restrictions": {
      "users": ["ox5qmuteb-dotcom"],
      "teams": []
    }
  }'

3) After applying protection, ensure you have a CODEOWNERS file (already added in this branch) to enforce code-owner reviews on specific paths.

4) Additional recommendations:
- In repository Settings → Actions, set "Workflow permissions" to minimal (read-only) and disable "Allow GitHub Actions to create or approve pull requests" if not needed.
- Enable Dependabot, code scanning, and secret scanning in Settings → Code security and analysis.

If you want, I can:
- Provide the exact command with OWNER=ox5qmuteb-dotcom and REPO=1 and your CI context filled in (tell me the CI context name), ready for you to run.
- Or, if you grant explicit permission and provide a PAT (not recommended to paste here), I can attempt to call the API on your behalf. For security, I recommend you run the gh or curl command locally.
