## Summary
<!-- Briefly describe what this pull request changes. -->

## Reason for Change
<!-- Why is this change needed? Link related issue(s): Closes #123 -->

## Implementation Details
<!-- Outline the key technical changes, affected services/components, and any migrations or config updates. -->

## Testing Performed
<!-- List the exact checks executed and their results. -->
- [ ] Backend Maven tests: `mvn -f backend/vayro-backend/pom.xml test -B`
- [ ] Frontend production build: `npm --prefix frontend run build`
- [ ] Manual verification (describe steps if UI or API behavior changed)

## Screenshots / Recordings
<!-- Attach before/after screenshots or logs for UI or visual changes. Remove if not applicable. -->

## Security Impact
<!-- Confirm whether this change affects auth, RBAC, secrets, CORS, input validation, or external integrations. -->
- [ ] No secrets, tokens, `.env` files, or sensitive data added
- [ ] Security impact reviewed (describe any auth/data-access changes below, or state "None")

## Reviewer Checklist
- [ ] Changes are minimal, focused, and follow project conventions
- [ ] Commit messages follow Conventional Commits
- [ ] Documentation updated where necessary
- [ ] No unintended changes to unrelated files or production config
