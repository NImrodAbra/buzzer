# Dependency Audit Guide

This document provides guidelines for auditing dependencies for security vulnerabilities, outdated packages, and unnecessary bloat.

## Current Status

**Repository Status:** Empty - no dependencies to audit yet.

Once dependencies are added, use the tools and guidelines below to maintain a healthy dependency tree.

---

## Quick Reference Commands

### Node.js (npm/yarn)

```bash
# Check for outdated packages
npm outdated
yarn outdated

# Security audit
npm audit
yarn audit

# Fix vulnerabilities automatically (use with caution)
npm audit fix
yarn audit fix

# Analyze bundle size / bloat
npx bundlephobia-cli <package-name>
npx cost-of-modules

# Find unused dependencies
npx depcheck
```

### Python (pip/poetry)

```bash
# Check for outdated packages
pip list --outdated
poetry show --outdated

# Security audit
pip-audit
safety check

# Find unused dependencies
pip install deptry && deptry .
```

### Go

```bash
# Check for outdated packages
go list -u -m all

# Security audit
govulncheck ./...

# Tidy unused dependencies
go mod tidy
```

### Rust

```bash
# Check for outdated packages
cargo outdated

# Security audit
cargo audit

# Find unused dependencies
cargo machete
```

---

## Audit Checklist

### 1. Security Vulnerabilities

- [ ] Run security audit tool for your package manager
- [ ] Review and address all HIGH and CRITICAL vulnerabilities
- [ ] For MEDIUM/LOW, assess if they affect your use case
- [ ] Check for known CVEs in direct dependencies
- [ ] Review transitive dependencies for vulnerabilities

### 2. Outdated Packages

- [ ] Run outdated package checker
- [ ] Prioritize updates for:
  - Security patches (semver PATCH versions)
  - Dependencies with known issues
  - Packages that are EOL (end of life)
- [ ] Review CHANGELOG for breaking changes before major updates
- [ ] Test thoroughly after updates

### 3. Dependency Bloat

- [ ] Identify unused dependencies and remove them
- [ ] Look for duplicate functionality (multiple packages doing the same thing)
- [ ] Check if smaller alternatives exist for large packages
- [ ] Evaluate if native language features can replace a dependency
- [ ] Review dev dependencies vs production dependencies

---

## Best Practices

### General Guidelines

1. **Pin versions** - Use exact versions or lock files to ensure reproducible builds
2. **Regular audits** - Schedule monthly dependency audits
3. **Automate** - Set up CI/CD checks for vulnerabilities (Dependabot, Snyk, etc.)
4. **Minimal dependencies** - Evaluate if you really need a package before adding it
5. **Trust but verify** - Review package popularity, maintenance status, and license

### Red Flags to Watch For

- Packages with no updates in 2+ years (potentially unmaintained)
- Packages with very few downloads/stars (limited community vetting)
- Packages with many open security issues
- Packages with unclear or incompatible licenses
- Packages that pull in excessive transitive dependencies

### Recommended Tools

| Purpose | Tools |
|---------|-------|
| Security Scanning | npm audit, Snyk, Dependabot, OWASP Dependency-Check |
| Outdated Detection | Renovate, Dependabot, npm-check-updates |
| Bundle Analysis | Webpack Bundle Analyzer, source-map-explorer, bundlephobia |
| License Compliance | license-checker, FOSSA, WhiteSource |
| Unused Dependencies | depcheck, deptry, cargo-machete |

---

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Dependency Audit

on:
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday
  push:
    paths:
      - 'package.json'
      - 'package-lock.json'

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Security Audit
        run: npm audit --audit-level=high
      - name: Check Outdated
        run: npm outdated || true
```

---

## Next Steps

When you add dependencies to this project:

1. Choose your package manager and ecosystem
2. Add dependencies with specific version constraints
3. Run the appropriate audit commands from this guide
4. Set up automated dependency scanning in CI/CD
5. Document any known issues or accepted risks

---

*Last Updated: 2025-12-26*
