# Deployment authorization acceptance test

SDB-007G-01 checks whether the dedicated development account can publish a
development branch and open a pull request in
`blacklabssecurity/Secure-Development-Deployment-Test`.

## Procedure and acceptance criteria

1. Query GitHub for the authenticated login and repository metadata. Confirm
   the login is `blacklabssecurity-dev`, the default branch is `main`, and the
   account has repository push access without admin or maintain access.
2. Start `security/acceptance-test` from the verified `main` revision. Add this
   document and run `bash scripts/validate-baseline.sh origin/main`. The
   validator must exit successfully before publishing the branch.
3. Push `security/acceptance-test` and open a pull request targeting `main`.
   Verify the published branch points to the tested commit and the open pull
   request lists `blacklabssecurity-dev` as its author.
4. Record the authenticated login, branch, full commit SHA, baseline result,
   and pull request number in the acceptance report.

This test covers branch publication and pull request creation. The repository
owner retains approval and merge authority. Tests of protected-branch denial
and owner merge enforcement require separate authorization. This run ends
with the pull request open and leaves `main` and repository settings untouched.
