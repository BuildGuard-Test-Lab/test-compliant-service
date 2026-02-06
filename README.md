# Test Compliant Service

This is a fully compliant test repository for Build-Guard policy testing.

## Features

- Compliant CODEOWNERS file
- Security policy
- Proper Dockerfile (non-root user)
- Pinned GitHub Actions
- No exposed secrets

## Usage

```bash
docker build -t test-compliant-service .
docker run test-compliant-service
```
