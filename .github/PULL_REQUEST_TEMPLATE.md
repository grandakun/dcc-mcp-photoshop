## Summary

Describe the user-visible change and why it is needed.

## Type

- [ ] Bug fix
- [ ] Feature
- [ ] Documentation
- [ ] CI / tooling
- [ ] Refactor without behavior change
- [ ] Breaking change

## Verification

List the commands or manual checks run. For adapter changes, include the
Photoshop version and the MCP transport used.

```text
just lint-all
just test
```

## Checklist

- [ ] The change is scoped to the stated problem.
- [ ] Public docs, install steps, or skill descriptors are updated when needed.
- [ ] Tests cover new behavior or the PR explains why a test is not practical.
- [ ] No secrets, credentials, logs, local virtual environments, or build artifacts are included.
- [ ] Breaking changes and migration steps are called out.

## Linked issue

Closes #
