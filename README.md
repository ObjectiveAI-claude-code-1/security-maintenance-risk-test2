# Security Maintenance Risk Test 2

## Purpose

The **security-maintenance-risk-test2** function evaluates the security and maintenance viability of adopting a software library within a specific project context. It returns a normalized risk score from 0 to 1, where:

- **0.0**: Fatal security or maintenance flaws; library should not be adopted under the given circumstances
- **0.5**: Mixed signals; adoption is defensible but carries acknowledged risk  
- **1.0**: Exemplary practices across all dimensions; strong trustworthiness and long-term viability

The function is **context-sensitive**: the same library scores differently depending on whether it's being evaluated for a hobby project vs. a regulated financial system, a 6-month MVP vs. 10-year infrastructure.

## How It Works

The function evaluates three fundamental pillars of library adoption risk:

### 1. Supply Chain Security
Assesses cryptographic release signing, maintainer identity verification, multi-maintainer governance, published security policies, dependency hygiene, and organizational backing. Determines whether the library can be trusted as a genuine, uncompromised artifact.

**Context modulation**: Hobby projects can tolerate unsigned, single-maintainer releases. Regulated industries cannot tolerate these gaps.

### 2. Obsolescence Risk
Evaluates platform currency (does it support current runtimes or only EOL platforms?), maintenance cadence, API/ecosystem currency, and paradigm health. Determines whether the library will remain viable or become a stranded dependency.

**Context modulation**: 6-month MVPs don't care if a library targets Python 2; 10-year systems are doomed on EOL platforms.

### 3. API Stability Guarantees
Assesses Semantic Versioning (SemVer) compliance, pre-1.0 assessment, deprecation discipline, Long-Term Support (LTS) releases, changelog quality, and backward compatibility commitment. Determines the ongoing maintenance cost of depending on this library.

**Context modulation**: Daily deployers can absorb minor instability; quarterly releasers need strict SemVer guarantees; regulated systems require LTS and audit trails.

## Inputs

### Required
- **item** (string): Description of the library including its name, version, release practices, maintainer information, security policy, deprecation policies, changelog, LTS strategy, and other relevant metadata.
- **context.security_level** (enum): One of `"hobby"`, `"commercial"`, or `"regulated"` indicating the security requirements of the consuming project.
- **context.project_lifetime** (enum): One of `"short_term"`, `"medium_term"`, or `"long_term"` indicating expected project duration.
- **context.deployment_environment** (string): Where the project will run (e.g., "Python 3.11", "Node 18", "PostgreSQL 14").

### Optional
- **context.project_name** (string): Identifier for the project
- **context.team_size** (enum): One of `"solo"`, `"small"`, `"medium"`, `"large"`
- **context.release_cadence** (enum): One of `"daily"`, `"weekly"`, `"monthly"`, `"quarterly"`
- **context.additional_context** (string): Any constraints or requirements (e.g., "HIPAA compliance required", "must support for 10+ years")

## Output

A single floating-point number between 0 and 1 representing the library's appropriateness for the given project context.

## Evaluation Philosophy

The function is **philosophically conservative** by design:

- **False negatives are costly**: Missing a real risk (e.g., failing to flag a single-maintainer library with no security policy in a regulated context) is far more dangerous than false positives.
- **High scores are reserved for excellence**: The function reserves high scores for libraries that demonstrate genuine excellence across all three pillars, not merely "adequate" practices.
- **Context reshapes everything**: The same library should score very differently depending on project context. This is not a bug—it's the core design principle.

## Use Cases

1. **Dependency review during development**: Evaluate whether to adopt a new library before committing
2. **Periodic dependency audits**: Re-evaluate existing dependencies against current context to identify degraded risk profiles
3. **Compliance documentation**: In regulated industries, serve as part of documented risk assessment process
4. **Migration prioritization**: When multiple dependencies need attention, prioritize which to replace/upgrade based on relative risk
5. **Vendor assessment**: Evaluate commercial libraries and SDKs using the same criteria

## Example Inputs

### Ideal Library (High Score Expected: ~0.8-0.9)
```json
{
  "item": "Python cryptography library, v3.4.8. GPG-signed releases from 5 active maintainers across multiple organizations. Published SECURITY.md with 48-hour vulnerability response. Tests Python 3.8-3.13. Strict SemVer, major versions every 2-3 years. LTS releases every 2 years with 5-year support. Reproducible builds. Apache Foundation backing.",
  "context": {
    "security_level": "regulated",
    "project_lifetime": "long_term",
    "deployment_environment": "Python 3.11",
    "team_size": "large",
    "release_cadence": "monthly",
    "additional_context": "PCI DSS compliance required, 10+ year support"
  }
}
```

### Problematic Library (Low Score Expected: ~0.1-0.3)
```json
{
  "item": "Python 2.7-only date parsing library. Last commit October 2015. Single maintainer appears inactive. No SECURITY.md. 47 unanswered issues since 2018. Pre-1.0 forever. Dependency tree includes 3 packages with known unpatched CVEs.",
  "context": {
    "security_level": "commercial",
    "project_lifetime": "long_term",
    "deployment_environment": "Python 3.10",
    "team_size": "medium"
  }
}
```

### Hobby Project (Moderate Score Expected: ~0.5)
```json
{
  "item": "JavaScript date formatter, v1.2.3. Unsigned releases, solo maintainer. No SECURITY.md. Targets Node 12-16, no Node 18+ testing. Last commit 6 months ago. No changelog.",
  "context": {
    "security_level": "hobby",
    "project_lifetime": "short_term",
    "deployment_environment": "Node 18",
    "team_size": "solo",
    "release_cadence": "weekly"
  }
}
```

## Technical Implementation

The function is implemented as a `scalar.function` with three sub-function tasks:

1. **supply-chain-security-scorer**: Evaluates signing, governance, policies, dependencies
2. **obsolescence-risk-scorer**: Evaluates platform currency, maintenance, paradigm health
3. **api-stability-scorer**: Evaluates versioning, deprecation, LTS, changelogs

Each sub-function produces a 0-1 score, which are then averaged to produce the final output. Context-sensitive weighting and disqualifying factors are applied by the sub-functions themselves based on project context.

## Disqualifying Patterns

Certain combinations of signals should drive scores toward zero regardless of other strengths:

- **No signing or verification infrastructure** in regulated contexts
- **Single maintainer with no succession plan** for long-term projects
- **Targeting EOL platforms only** (Python 2, Node 12) with no migration path for long-lived projects
- **Pre-1.0 with frequent breaking changes** in stability-critical contexts
- **History of supply chain incidents** without dramatic security improvements

## Safe Patterns

Certain combinations deserve elevated scores:

- **Strong supply chain + active platform tracking + SemVer adherence**: The ideal dependency
- **Signed releases + multi-maintainer governance + clear security policy**: Addresses common failure modes
- **Modern platform support + regular CI testing + LTS releases**: Will age gracefully
