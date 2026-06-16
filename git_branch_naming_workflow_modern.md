# Git Branch Naming & Workflow Guide

> A compact standard for clear, searchable, automation-friendly Git branch names across GitHub, GitLab, Azure DevOps, and Bitbucket.

---

## 1. Branch Strategy

```text
main
├── feature/*
├── bugfix/*
├── hotfix/*
├── release/*
├── refactor/*
├── chore/*
├── docs/*
├── test/*
├── experiment/*
└── spike/*
```

---

## 2. Main Branches

### `main`

Production-ready source code.

**Rules**

- Protected branch
- Pull Request required
- CI/CD required
- No direct commits

### `develop` Optional

Use only when following Git Flow or when the team needs a shared integration branch before release.

**Contains**

- Completed features
- Integration testing
- Pre-release work

Small teams may skip `develop` and merge approved work directly into `main`.

---

## 3. Branch Types

| Type | Purpose | Pattern | Example |
|---|---|---|---|
| `feature` | New functionality or enhancement | `feature/<ticket>-<description>` | `feature/SUN-101-user-login` |
| `bugfix` | QA, UAT, or normal defect fix | `bugfix/<ticket>-<description>` | `bugfix/SUN-201-login-timeout` |
| `hotfix` | Production emergency | `hotfix/<ticket>-<description>` | `hotfix/SUN-301-payment-failure` |
| `release` | Release preparation | `release/<version>` | `release/v1.0.0` |
| `refactor` | Code cleanup without business logic change | `refactor/<description>` | `refactor/user-service-cleanup` |
| `chore` | Build, config, dependency, tooling | `chore/<description>` | `chore/update-dotnet8` |
| `docs` | Documentation updates | `docs/<description>` | `docs/deployment-guide` |
| `test` | Test setup or automated testing | `test/<description>` | `test/add-unit-tests` |
| `experiment` | Temporary POC or research | `experiment/<description>` | `experiment/new-ui-framework` |
| `spike` | Research when requirements are unclear | `spike/<description>` | `spike/sap-integration` |

---

## 4. Recommended Patterns

### With Ticket System

```text
feature/SUN-101-add-dashboard
bugfix/SUN-102-fix-export
hotfix/SUN-103-security-patch
```

### Without Ticket System

```text
feature/add-login
bugfix/fix-upload-error
refactor/clean-validation-service
```

### Release Branches

```text
release/v1.0.0
release/v1.1.0
release/v2.0.0
```

---

## 5. Naming Rules

| Rule | Good | Avoid |
|---|---|---|
| Use lowercase descriptions | `feature/add-login` | `Feature/AddLogin` |
| Use hyphens | `feature/customer-export` | `feature/customer_export` |
| Keep names short | `feature/add-login` | `feature/add-login-screen-with-email-validation-and-password-reset-support` |
| Describe work, not people | `feature/SUN-101-user-login` | `feature/john-user-login` |

---

## 6. Developer Names in Branches

### Recommendation

Do **not** add developer names to normal work branches.

Use:

```text
feature/SUN-101-user-login
```

Avoid:

```text
feature/sunfix-user-login
feature/john-user-login
```

Git already tracks:

- Author
- Committer
- Pull Request owner
- Reviewer

Branch names should identify the work, not the person.

### Exceptions

Developer names are acceptable for personal or temporary branches.

```text
sandbox/sunfix-testing
training/sunfix-git-practice
experiment/sunfix-ai-research
```

---

## 7. Enterprise Examples

### ERP Project

```text
feature/ERP-101-material-master-import
feature/ERP-102-vendor-master-upload
bugfix/ERP-201-stock-report-error
release/v2.5.0
```

### SAP Project

```text
feature/SAP-101-mm-material-migration
feature/SAP-102-functional-location-upload
bugfix/SAP-201-equipment-mapping
```

### ASP.NET Core Project

```text
feature/add-role-management
feature/add-jwt-authentication
bugfix/fix-model-validation
refactor/service-layer-cleanup
```

---

## 8. Standard Git Workflow

### Create Branch

```bash
git checkout main
git pull
git checkout -b feature/SUN-101-user-login
```

### Push Branch

```bash
git push -u origin feature/SUN-101-user-login
```

### Pull Request Flow

```text
feature/SUN-101-user-login
        ↓
Pull Request
        ↓
Code Review
        ↓
Merge to main
```

### Delete Branch

```bash
git branch -d feature/SUN-101-user-login
git push origin --delete feature/SUN-101-user-login
```

---

## 9. Pull Request Naming

Pattern:

```text
[TICKET] Short Description
```

Examples:

```text
[SUN-101] Add User Login
[SUN-102] Material Import Module
[SUN-103] Fix Tax Calculation
```

---

## 10. Professional Team Standard

Use this as the default branch naming policy:

```text
feature/<ticket>-<description>
bugfix/<ticket>-<description>
hotfix/<ticket>-<description>
release/<version>
refactor/<description>
chore/<description>
docs/<description>
test/<description>
experiment/<description>
spike/<description>
```

Examples:

```text
feature/MPT-101-material-master-upload
feature/MPT-102-storage-location-import
bugfix/MPT-201-functional-location-mapping
hotfix/MPT-301-production-login-error
release/v1.0.0
refactor/clean-validation-service
```

---

## Final Rule

A branch name should answer:

> What work is being done?

Not:

> Who is doing it?

Good:

```text
feature/SUN-101-add-dashboard
```

Bad:

```text
sunfix-dashboard-work
john-fix
my-branch
final-final-v2
```

**Consistency is more important than perfection.**
