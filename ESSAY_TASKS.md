# ESSAY_TASKS.md: Key Evaluation Tasks for security-maintenance-risk-test2

This document describes the three core tasks that the **security-maintenance-risk-test2** function must perform. Each task evaluates one of the three fundamental pillars identified in ESSAY.md. Together, these tasks produce a comprehensive risk assessment that is then composed into a final 0-1 score.

---

## Task 1: Supply Chain Security Assessment

**Purpose**: Evaluate the library's supply chain integrity and trustworthiness based on verifiable security practices, maintainer governance, and vulnerability management.

**What This Task Evaluates**:

This task must assess whether the library can be trusted as a genuine, uncompromised artifact from verified maintainers. It examines the infrastructure and practices that protect the library from supply chain attacks — the most critical attack surface in modern software.

**Key Signals to Evaluate**:

1. **Cryptographic Release Signing**
   - Are releases cryptographically signed (GPG, Sigstore/cosign, platform-native)?
   - Can users verify artifact integrity and provenance?
   - Is signing infrastructure mentioned or documented?

2. **Maintainer Identity and Governance**
   - Are maintainers identifiable and verified (real names, GitHub verified accounts, organizational affiliations)?
   - Is there multi-maintainer governance, or is this a single-person project?
   - Is the project backed by a foundation or organization (Apache, Linux Foundation, CNCF, major corporation)?
   - Is there evidence of succession planning or organizational resilience?

3. **Security Policy and Vulnerability Handling**
   - Does the library have a published SECURITY.md or equivalent security policy?
   - Is there a documented responsible disclosure process?
   - How were past security issues handled (transparently, promptly, or poorly)?
   - Does the library participate in coordinated disclosure or bug bounty programs?

4. **Dependency Hygiene**
   - How deep and broad is the library's dependency tree?
   - Do dependencies themselves follow good security practices?
   - Are dependencies pinned or loosely versioned?
   - Are there known vulnerabilities in transitive dependencies?
   - Does the project use automated dependency management (Dependabot, Renovate)?

5. **Reproducible Builds and Provenance**
   - Can releases be independently reproduced from source?
   - Are build environments documented and hermetic?
   - Are build provenance attestations provided (SLSA framework)?

6. **Historical Security Track Record**
   - Has the library suffered supply chain compromises (hijacking, account takeovers, malicious releases)?
   - If so, were dramatic security improvements made afterward?

**Context Sensitivity**:

This task must modulate its assessment based on the project context provided:

- **Hobby/personal projects**: Supply chain issues are concerning but may not disqualify a library if other signals are strong.
- **Commercial/startup products**: Supply chain issues are significant red flags that should substantially lower the score.
- **Regulated industries (healthcare, finance, government)**: Weak supply chain practices (unsigned releases, single maintainer, no security policy) can be disqualifying regardless of other strengths.

**Output**:

The task must produce a LOW (0) or HIGH (1) assessment:

- **LOW (0)**: The library exhibits dangerous supply chain practices that make it untrustworthy for the given project context. Examples: unsigned releases in a regulated context, anonymous single maintainer with no succession plan, history of supply chain incidents without remediation, no security policy in a high-security environment.

- **HIGH (1)**: The library demonstrates robust supply chain practices appropriate for the project context. Examples: signed releases, multi-maintainer governance, published security policy, clean dependency tree, organizational backing, or at minimum, practices that are adequate for a lower-risk context.

---

## Task 2: Obsolescence Risk Assessment

**Purpose**: Evaluate whether the library will remain viable and maintainable over the project's expected lifetime, or whether it is built on dying platforms, deprecated APIs, and declining paradigms that will strand adopters.

**What This Task Evaluates**:

This task must assess whether the library is tracking forward with its ecosystem or falling behind. Obsolescence is the silent killer — unlike security incidents, it creeps in gradually until migration becomes an expensive emergency. The task evaluates platform currency, maintenance vitality, and ecosystem alignment.

**Key Signals to Evaluate**:

1. **Platform Currency**
   - Does the library support current, supported runtime versions (Python 3.11+, Node 18+, Java 17+, .NET 8+)?
   - Does it *only* support end-of-life platforms (Python 2, Node 12, deprecated JVMs)?
   - Does it test against upcoming/beta platform versions (forward compatibility signals)?
   - Does it actively drop EOL platform support (a sign of health)?

2. **API and Ecosystem Currency**
   - Does the library use current APIs, or does it rely on deprecated/removed interfaces?
   - Does it follow current ecosystem patterns (async/await vs. callbacks, modern bundlers vs. legacy build systems)?
   - Does it integrate with current tooling (modern test frameworks, contemporary CI systems)?

3. **Maintenance Cadence and Vitality**
   - Is the library actively developed (regular commits, frequent releases, responsive issue triage)?
   - Is it stable/mature (infrequent commits but responsive when issues arise)?
   - Is it abandoned (no commits in months/years, unanswered issues, rotting PRs)?
   - Is it a "zombie" (occasional cosmetic updates but no substantive maintenance)?
   - **Critical distinction**: The task must differentiate between a mature, complete library that doesn't need constant updates and an abandoned library that has been neglected.

4. **Paradigm Health**
   - Is the library's architectural approach aligned with current best practices?
   - Is the ecosystem moving toward or away from the library's paradigm?
   - Do modern alternatives exist with better ecosystem alignment?
   - Is the library's approach idiomatic or increasingly alien to its ecosystem?

5. **Migration Indicators**
   - If targeting an older platform, is there evidence of migration work toward current versions?
   - Are there clear upgrade paths, or is the library stuck?
   - Is the community discussing migration away from this library?

**Context Sensitivity**:

Obsolescence risk scales dramatically with project lifetime:

- **6-month MVP**: Obsolescence risk is minimal. Even libraries on older platforms will likely work fine short-term.
- **3-year product**: Obsolescence risk is moderate. Libraries should target current platforms but don't need to be bleeding-edge.
- **10-year infrastructure**: Obsolescence risk is critical. Libraries must demonstrate active platform tracking, regular maintenance, and alignment with durable paradigms.

**Output**:

The task must produce a LOW (0) or HIGH (1) assessment:

- **LOW (0)**: The library exhibits high obsolescence risk inappropriate for the project's timeline. Examples: EOL platform support only with no migration path in a long-lived project, abandoned maintenance with piling issues, reliance on deprecated APIs, zombie maintenance patterns, paradigm misalignment in a context requiring longevity.

- **HIGH (1)**: The library demonstrates low obsolescence risk appropriate for the project context. Examples: current platform support, active or appropriately-mature maintenance, forward compatibility testing, ecosystem-aligned approaches, or at minimum, practices that are adequate for a short-lived project.

---

## Task 3: API Stability and Evolution Assessment

**Purpose**: Evaluate how predictable and manageable the library's evolution will be — whether adopters can expect stable, well-communicated changes or will face constant churn and breaking changes.

**What This Task Evaluates**:

This task must assess the ongoing maintenance cost of depending on this library. Every breaking change is a tax on downstream adopters. The task evaluates versioning discipline, deprecation practices, backward compatibility commitment, and the clarity of the library's evolution contract.

**Key Signals to Evaluate**:

1. **Semantic Versioning (SemVer) Compliance**
   - Does the library explicitly commit to SemVer?
   - Is its version history consistent with SemVer (no breaking changes in patch/minor releases)?
   - Does it bump major versions appropriately when breaking changes occur?
   - Is the current version 1.0+ (stability commitment) or 0.x (instability by convention)?

2. **Pre-1.0 Risk Assessment**
   - If pre-1.0, is the instability justified (genuinely experimental, rapidly evolving)?
   - Or is it neglect (stable in practice but never formally released as 1.0)?
   - What is the frequency and severity of breaking changes in the version history?
   - Is there a roadmap or timeline to 1.0 stability?

3. **Deprecation Discipline**
   - Are deprecated features marked with warnings before removal?
   - Is there a documented deprecation policy (e.g., "6 months warning, removed in next major")?
   - Are migration guides provided for breaking changes?
   - Is the deprecation timeline respected, or do features vanish suddenly?

4. **Long-Term Support (LTS) Strategy**
   - Does the library offer LTS releases for slow-moving adopters?
   - What is the LTS support duration (1 year, 2 years, 5 years)?
   - Do LTS releases receive critical security patches?
   - Is the LTS policy clearly documented?

5. **Changelog Discipline**
   - Does a meaningful CHANGELOG.md exist?
   - Are breaking changes documented prominently?
   - Are features, fixes, and breaking changes distinguished?
   - Does every release have a changelog entry (no silent releases)?
   - Is the changelog useful for upgrade decisions (vs. raw commit logs)?

6. **Backward Compatibility Culture**
   - Does documentation discuss backward compatibility commitments?
   - Are compatibility shims or adapters provided during transitions?
   - Does the community perceive the library as stable (forums, blogs, adoption patterns)?
   - Are there backward compatibility tests?

7. **Breaking Change Patterns**
   - What is the historical frequency of breaking changes?
   - Are breaking changes well-justified and documented?
   - Do breaking changes come with upgrade automation or clear guides?

**Context Sensitivity**:

API stability requirements depend on the adopting team's release cadence and risk tolerance:

- **Daily deployers**: Can absorb minor instability; strict SemVer compliance matters but LTS is less critical.
- **Quarterly releasers**: Need strong SemVer compliance and clear deprecation policies; LTS is valuable.
- **Regulated/audited systems**: Need LTS releases, formal backward compatibility commitments, thorough changelogs for audit trails.

**Output**:

The task must produce a LOW (0) or HIGH (1) assessment:

- **LOW (0)**: The library exhibits unstable API evolution inappropriate for the project context. Examples: pre-1.0 with frequent breaking changes in a stability-critical project, poor SemVer compliance, sudden breaking changes without deprecation warnings, no LTS strategy when required by context, missing or poor changelogs.

- **HIGH (1)**: The library demonstrates disciplined API evolution appropriate for the project context. Examples: strict SemVer adherence, clear deprecation policies, LTS releases when appropriate, thorough changelogs, backward compatibility culture, or at minimum, practices adequate for a fault-tolerant context.

---

## Composition and Holistic Scoring

These three tasks are not evaluated in isolation. The final score is composed from their outputs, with the composition logic accounting for:

1. **Interplay of dimensions**: Supply chain security and maintenance cadence are linked (abandoned libraries can't respond to vulnerabilities). Obsolescence and API stability compound (chasing a moving target on sinking ground).

2. **Context-driven weighting**: In high-security, long-lived contexts, supply chain dominates. In short-lived, rapidly-iterating contexts, API stability may matter more.

3. **Disqualifying patterns**: Certain combinations (unsigned releases + single maintainer in regulated context, EOL platforms + no migration path in long-lived project, pre-1.0 + frequent breaking changes) should drive scores toward zero.

4. **Safe patterns**: Strong supply chain + active platform tracking + SemVer adherence deserves elevated scoring.

5. **Holistic assessment**: Patterns that individual tasks might miss (foundation backing providing implicit guarantees, "checkbox compliance" across all dimensions suggesting shallow commitment) must be captured.

The final score between 0 and 1 represents the library's overall trustworthiness and viability for the specific project context provided.
