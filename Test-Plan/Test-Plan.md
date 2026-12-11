# Test Plan – My Demo App (Android)

| Item | Details |
|---|---|
| Project | Manual testing of Sauce Labs My Demo App |
| Prepared by | Aya Tolaib |
| Version | 1.0 |
| Date | To be confirmed |

## 1. Introduction

This document describes the approach for manually testing the My Demo App on Android. The goal is to verify core user flows, find defects, and document the results.

## 2. Objectives

- Verify that core features work as expected.
- Identify functional, UI, and usability defects.
- Apply Equivalence Partitioning and Boundary Value Analysis on input fields.
- Verify fixes and run regression checks on core flows.

## 3. Scope

### In Scope

- Login
- Product catalog and sorting
- Product details
- Shopping cart
- Checkout
- UI and navigation

### Out of Scope

- Performance testing
- Security testing
- Test automation
- iOS version

## 4. Test Approach

| Technique | Description |
|---|---|
| Functional testing | Each feature is verified against expected behavior |
| Positive and negative testing | Valid and invalid inputs |
| Equivalence Partitioning | Input groups that should behave the same |
| Boundary Value Analysis | Values at and around the limits of input fields |
| Exploratory testing | Free-form sessions to discover unexpected issues |
| Smoke testing | Quick check that core flows work after installing a build |
| Regression testing | Re-test core flows after fixes |

## 5. Test Environment

| Item | Details |
|---|---|
| Device | Android Emulator (To be confirmed) |
| OS | To be confirmed |
| App version | To be confirmed |
| Host machine | MacBook (Apple M4) |
| Tools | Android Studio, Jira, GitHub |

## 6. Entry and Exit Criteria

**Entry criteria**
- App installed and launches successfully.
- Test cases prepared.

**Exit criteria**
- All planned test cases executed.
- All identified defects reported.
- Fixed defects retested where applicable.
- Results documented in the summary report.

## 7. Defect Management

Each defect is logged with: ID, title, steps to reproduce, expected and actual result, severity, priority, environment, and evidence (screenshot or video).

### Severity Classification

| Severity | Meaning |
|---|---|
| Critical | App crashes or a core flow is blocked |
| High | Major feature fails with no workaround |
| Medium | Feature issue with a workaround |
| Low | Cosmetic or minor issue |

### Priority Classification

| Priority | Meaning |
|---|---|
| High | Must be fixed as soon as possible |
| Medium | Should be fixed in the upcoming release |
| Low | Can be fixed when time allows |

## 8. Deliverables

- Test plan
- Test scenarios
- Test cases
- Bug reports
- Regression checklist
- Test summary report

## 9. Risks and Assumptions

- Emulator behavior may differ from a real device.
- Only one device and OS version will be tested initially.
- Test accounts and credentials will be verified during the initial testing phase.
