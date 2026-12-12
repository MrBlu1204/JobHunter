
# Contributing to JobHunter

Thank you for your interest in contributing to JobHunter!

JobHunter is an open-source project focused on making the job search process more organised and accessible.

Contributions of all sizes are welcome, including bug reports, documentation improvements, feature suggestions, and code contributions.

## Getting Started

1. Fork the repository.
2. Clone your fork locally.
3. Set up the required development environment.
4. Create a feature branch.
5. Make your changes and add relevant tests.
6. Submit a pull request against the `main` branch.

## Development Environment

The current backend requires:

- Java 17
- Maven
- Docker
- MySQL 8.4

Refer to the README for environment setup and execution instructions.

## Branch Naming

Use descriptive branch names:

- `feature/` for new functionality.
- `fix/` for bug fixes.
- `docs/` for documentation.
- `refactor/` for code improvements.
- `test/` for test-related changes.

Examples:

- `feature/resume-profile`
- `fix/authentication-error`
- `docs/api-setup`

## Coding Guidelines

- Follow existing project conventions.
- Prefer readable and maintainable code.
- Keep changes focused and independently testable.
- Avoid introducing unnecessary dependencies.
- Never commit secrets, credentials, or personal data.
- Keep configuration externalized.

## Testing

Before submitting a pull request, run the backend test suite:

```bash
cd jobhunter-api
./mvnw test
```

Ensure relevant unit and integration tests pass.

Docker should be available for Testcontainers-based tests.

## Pull Requests

When submitting a pull request:

- Provide a clear and descriptive title.
- Explain the problem being addressed.
- Describe the changes made.
- Include relevant test results.
- Link any related issues.
- Keep the pull request focused on one logical change.

Pull requests are reviewed before being merged into `main`.

## Bug Reports and Feature Requests

Please use GitHub Issues to report bugs or suggest improvements.

Include sufficient context, reproduction steps where applicable, and expected behaviour.

## Security

Do not publish credentials, access tokens, private keys, or sensitive personal information in issues or pull requests.

## Code of Conduct

Be respectful and constructive when interacting with other contributors.

Thank you for helping improve JobHunter!
