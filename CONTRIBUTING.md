# Contributing to VERNT

Thank you for helping improve VERNT. These guidelines apply to repositories maintained by the organization, subject to repository-specific instructions and permissions.

## Development workflow

1. Check for an existing issue before starting work. Describe the goal and expected outcome.
2. Work only in a repository and branch for which you have explicit authorization. Use a separate feature or fix branch.
3. Keep changes focused. Prefer small, reviewable commits and follow the repository's existing conventions.
4. Test in an isolated development environment using approved test data and credentials. Do not connect experimental code to production services.
5. Open a pull request with a clear summary, test results and a linked issue when applicable.
6. Do not merge or deploy changes without the required maintainer review and applicable checks.

Suggested commit prefixes: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`.

## AI-assisted contributions

AI coding assistants may be used for authorized development tasks. The contributor remains responsible for every change.

- Review generated code and dependencies before committing.
- Do not provide AI tools with secrets, production credentials, private user data or code outside the authorized repository.
- Do not let an agent push to protected branches, deploy, change access controls or perform destructive operations without explicit maintainer approval.
- Disclose material AI assistance in your pull request and explain how you validated the output.
- Verify licenses and provenance; do not copy code or assets without permission.

## Security and privacy

Redact secrets and personal information from issues, commits, screenshots and logs. Report suspected vulnerabilities privately according to [SECURITY.md](./SECURITY.md).

Access to a private repository does not grant permission to disclose its contents or distribute the source. Follow the applicable repository license and contribution terms; not every VERNT component is open source.

## Respectful collaboration

Keep feedback constructive, focus on the work, and respect other contributors. Maintainers may close issues or decline changes that are out of scope, unsafe, or insufficiently documented.
