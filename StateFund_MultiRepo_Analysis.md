I recommend running this as an **Architecture Discovery + Remediation Assessment** on the VM where your repositories are available.

The objective is to have the AI inspect the actual repositories, understand their dependencies, identify architectural problems and produce an implementation plan based on evidence—not assumptions.

I would use the following approach:

- Preserve the existing multi-repository structure.
- Retain independent team ownership.
- Use GitHub Packages for package distribution.
- Establish an acyclic dependency architecture.
- Standardize package interfaces and imports.
- Automate builds, releases and dependency updates.
- Retain Jenkins as the CI/CD orchestrator.
- Avoid unnecessary rewrites or repository consolidation.

## **Prompt to execute on the other VM**

Pass the following prompt to your coding agent (Codex is suitable). Run it from a directory where it can access all the relevant repositories.

# State Fund Test Automation – Multi-Repository Architecture Assessment and Implementation Plan

## 1. Role

Act as a Principal Software Architect specializing in:

- Playwright + TypeScript test automation frameworks
- Multi-repository software architecture (Polyrepo)
- Node.js and npm package ecosystems
- GitHub Packages
- TypeScript package architecture
- Dependency inversion and dependency injection
- CI/CD architecture using Jenkins
- Enterprise-scale dependency and release management

Your task is to conduct a thorough architecture assessment of the existing State Fund test automation ecosystem and recommend an industry-aligned target architecture.

Do not assume the current architecture is correct. Inspect the actual source code, package configurations, imports, build configurations and CI/CD pipelines before making recommendations.

## 2. Business Context

The State Fund test automation ecosystem consists of multiple Git repositories.

Characteristics:

- Different repositories are owned and maintained by different teams.
- Some repositories represent complete application-specific automation frameworks.
- Some repositories contain reusable automation libraries.
- Applications consume reusable libraries through npm dependencies declared in package.json.
- Packages are distributed through GitHub/Git-based mechanisms.
- Technology stack: Playwright + TypeScript.
- Jenkins is used for CI/CD.

Example dependency structure:

A imports B.

B imports C and D.

D imports A.

B may also import A.

This creates circular dependencies and complicates package management.

Current development workflow sometimes requires:

1. Modifying a library.
2. Publishing the updated library.
3. Updating its version in the consumer's package.json.
4. Installing the updated dependency.
5. Changing imports from local source references to node_modules references.
6. Repeating this process for subsequent changes.

This is cumbersome and creates maintenance overhead.

## 3. Primary Objectives

Identify and design a solution that achieves:

1. Elimination of circular dependencies.
2. Clear separation between applications and reusable libraries.
3. Independent repository ownership and release cycles.
4. Consistent package imports across local development and published environments.
5. Simplified cross-repository development.
6. Automated package versioning and publishing.
7. Automated consumer dependency updates.
8. Reliable dependency compatibility validation.
9. Reproducible builds and test executions.
10. Minimal disruption to existing teams and pipelines.

## 4. Constraints – Mandatory

The following constraints must be respected:

- Retain the multi-repository architecture.
- Do not propose consolidating all repositories into a monorepo as the primary solution.
- Do not assume common ownership.
- Preserve existing application functionality.
- Avoid unnecessary framework rewrites.
- Do not introduce cloud services other than those already approved or required by the organization.
- Prefer GitHub-native capabilities and the existing Jenkins infrastructure.
- Preserve independent release cycles.
- Do not introduce breaking changes without an explicit migration plan.
- Do not modify application business logic unnecessarily.
- Do not blindly upgrade dependencies.

The target architecture should preferably use:

- GitHub Packages as the private npm-compatible registry.
- Standard npm package conventions.
- TypeScript declaration files and explicit package exports.
- Semantic Versioning.
- Automated release management.
- Dependency graph validation.
- Dependency inversion and dependency injection.
- Local package development using npm pack, yalc or another justified mechanism.
- Jenkins-based CI/CD.

Evaluate npm versus pnpm based on the actual repositories. Recommend one standard rather than introducing multiple package managers without justification.

## 5. Phase 1 – Repository Discovery

First identify all accessible repositories.

Do not modify anything during this phase.

For every repository, inspect:

- Repository name and location.
- package.json.
- package-lock.json / pnpm-lock.yaml / yarn.lock.
- tsconfig.json and related configurations.
- Playwright configuration.
- Source folder structure.
- Index files and package entry points.
- TypeScript path aliases.
- Import statements.
- Relative imports.
- Absolute imports.
- node_modules imports.
- GitHub Actions workflows.
- Jenkinsfiles and build scripts.
- Package publishing scripts.
- Existing documentation.

Classify each repository as one of:

- Application automation framework.
- Reusable framework/library.
- Shared contracts/types package.
- Utility package.
- Unknown / needs clarification.

Do not classify based on repository name alone. Use actual implementation evidence.

Produce a repository inventory table.

## 6. Phase 2 – Dependency Analysis

This is the most important phase.

Build a comprehensive dependency graph covering all repositories.

Identify:

A. Direct dependencies:

- Application-to-library.
- Library-to-library.
- Application-to-application.
- Library-to-application.

B. Indirect dependencies:

- Transitive npm dependencies.
- Cross-repository imports.
- Type-only imports.
- Runtime imports.
- Dynamic imports.
- Dependencies introduced through configuration or build scripts.

C. Circular dependencies:

- Direct circular imports.
- Indirect circular imports.
- Package-level cycles.
- Source-level cycles.
- Runtime dependency cycles.

For every cycle, document:

- Complete dependency path.
- Source files involved.
- Import statements responsible.
- Whether the dependency is runtime or type-only.
- Why the dependency exists.
- What functionality is being consumed.
- Recommended remediation.
- Impact of remediation.

Pay particular attention to cases where a reusable library imports application-specific functionality.

Do not assume every reference to a package is a runtime dependency.

Use static analysis and inspect actual code. Where necessary, use tools such as dependency-cruiser, madge and TypeScript compiler analysis.

Produce:

1. Complete dependency inventory.
2. Current-state dependency graph.
3. Circular dependency report.
4. Dependency direction violations.
5. Critical architectural risks.

If some repositories are inaccessible, identify them explicitly and do not invent their dependencies.

## 7. Phase 3 – Target Architecture Design

Design the target architecture for a multi-repository ecosystem with independent ownership.

Evaluate the following:

### A. Application and library separation

Establish clear boundaries between:

- Application-specific tests.
- Application-specific page objects and workflows.
- Reusable Playwright fixtures.
- Browser management.
- API automation.
- Test data management.
- Reporting.
- Shared utilities.
- Contracts and interfaces.

Determine what belongs in each existing repository.

Do not extract functionality into new libraries merely for the sake of abstraction.

### B. Dependency direction

Establish an acyclic dependency architecture.

Enforce these principles:

- Applications may consume reusable libraries.
- Reusable libraries must not depend on consuming applications.
- Shared contracts should contain interfaces, types and abstractions only.
- Application-specific implementations should remain in application repositories.
- Dependency injection should be used where reusable libraries require application-specific behavior.
- Avoid unnecessary shared packages.

Provide concrete before-and-after examples based on the existing code.

### C. Cross-repository contracts

Evaluate whether dedicated contracts packages are required.

If required, identify:

- Required interfaces.
- Types.
- Ownership.
- Versioning.
- Compatibility rules.
- Dependency relationships.

Do not create a generic common package that becomes a dumping ground.

### D. Package architecture

Establish a standard package structure and conventions.

Evaluate:

- ESM versus CommonJS compatibility.
- TypeScript compilation.
- package.json exports.
- main, types and files fields.
- Runtime dependencies.
- Peer dependencies.
- Development dependencies.
- Declaration files.
- Build outputs.
- Package validation.
- Package compatibility.

Provide a reusable package.json template and tsconfig template.

### E. Package distribution

Evaluate GitHub Packages as the central private npm registry.

Document:

- Package naming convention.
- Registry configuration.
- Authentication.
- GITHUB_TOKEN and fine-grained access requirements.
- Cross-repository package permissions.
- Local developer authentication.
- Jenkins authentication.
- Publishing permissions.
- Package installation.
- Version pinning.
- Lockfile management.

Identify any existing GitHub organization restrictions.

## 8. Phase 4 – Local Development Strategy

Eliminate the need to modify import statements when switching between local development and published packages.

All consumers should use the same package import convention.

Example:

import { TestExecutor } from '@statefund/library-b';

Evaluate:

1. npm pack.
2. yalc.
3. npm link.
4. GitHub Packages prerelease versions.
5. Other suitable approaches.

Compare them based on:

- Developer experience.
- Reproducibility.
- Package fidelity.
- Dependency resolution.
- TypeScript compatibility.
- Playwright compatibility.
- Ease of troubleshooting.

Recommend a primary method and a fallback.

Demonstrate the exact workflow for modifying Library B and testing it in Application A without publishing a production release.

## 9. Phase 5 – Versioning and Release Management

Design an automated release strategy.

Evaluate:

- Semantic Versioning.
- Changesets.
- Release Please.
- semantic-release.

Choose the most appropriate approach for independently owned repositories.

Define:

- Patch release.
- Minor release.
- Major release.
- Prerelease versions.
- Breaking change policy.
- Deprecation policy.
- Changelog generation.
- Git tagging.
- Package publishing.
- Rollback strategy.

Do not introduce multiple overlapping release tools unnecessarily.

## 10. Phase 6 – Dependency Update Automation

Design a controlled dependency update process.

Evaluate Renovate and Dependabot.

The desired workflow:

1. Library B releases a new version.
2. Consumer repositories are identified.
3. Dependency update PRs are created.
4. Consumer CI pipelines execute.
5. Compatibility and regression tests run.
6. PR is merged only after successful validation.

Avoid uncontrolled automatic dependency upgrades.

Include a strategy for tracking which applications consume which package versions.

## 11. Phase 7 – Architecture Governance

Design architecture enforcement across repositories.

At minimum:

### Repository-level validation

Use dependency-cruiser or an equivalent tool to detect:

- Circular imports.
- Forbidden imports.
- Layer violations.
- Application dependencies inside reusable libraries.

### Ecosystem-level validation

Create a central dependency manifest or equivalent mechanism to track package dependencies across repositories.

Build a validator that:

- Reads package dependency relationships.
- Detects cycles across repositories.
- Validates permitted dependency directions.
- Identifies orphaned or deprecated packages.
- Produces an architecture report.

Evaluate whether this manifest can be generated automatically from repository metadata rather than maintained manually.

Recommend the lowest-maintenance solution.

## 12. Phase 8 – Jenkins Integration

Design two reusable pipeline templates:

A. Reusable library pipeline.

B. Application automation pipeline.

Library pipeline should cover:

- Checkout.
- Dependency installation.
- Linting.
- TypeScript validation.
- Unit tests.
- Architecture validation.
- Build.
- Package validation.
- Consumer compatibility tests.
- Version determination.
- Publishing.
- Release notes.

Application pipeline should cover:

- Checkout.
- Dependency installation.
- Static analysis.
- Unit tests.
- Dependency graph validation.
- Playwright execution.
- Reporting.

Include appropriate Jenkins credential handling and GitHub Packages permissions.

Avoid exposing secrets in logs.

## 13. Phase 9 – Implementation Planning

Prepare a migration plan based on the actual repositories.

For every proposed change, document:

- Repository.
- Existing problem.
- Proposed change.
- Files affected.
- Dependencies affected.
- Breaking change risk.
- Consumer impact.
- Required coordination.
- Implementation sequence.
- Validation strategy.
- Rollback plan.
- Acceptance criteria.

Classify changes as:

- P0: Critical architectural defects.
- P1: Required architecture improvements.
- P2: Automation and developer productivity improvements.
- P3: Optional future improvements.

Provide a phased roadmap.

Do not propose migrating every repository simultaneously.

Select one representative application/library dependency chain as the pilot.

## 14. Required Deliverables

Create a dedicated assessment directory outside the source repositories:

statefund-architecture-assessment/

Produce the following documents:

1. README.md – Assessment overview and findings.
2. repository-inventory.md – Repository classification and ownership.
3. current-dependency-map.md – Existing dependency relationships.
4. circular-dependency-report.md – All identified cycles and remediation.
5. target-architecture.md – Proposed architecture.
6. architecture-decisions.md – ADRs with rationale and alternatives.
7. package-standard.md – Package configuration conventions.
8. local-development-workflow\.md – Developer workflow.
9. release-management.md – Versioning and publishing.
10. dependency-governance.md – Dependency validation and updates.
11. jenkins-integration.md – CI/CD design.
12. migration-roadmap.md – Phased implementation.
13. implementation-backlog.md – Granular tasks with priorities.
14. risks-and-assumptions.md – Risks, unknowns and decisions required.

Include Mermaid dependency diagrams where useful.

All recommendations must be supported by evidence from the actual repositories or clearly labelled as recommendations requiring validation.

## 15. Execution Rules

This is initially an assessment and planning exercise.

STRICTLY DO NOT:

- Modify existing source code.
- Change package.json.
- Upgrade dependencies.
- Publish packages.
- Change Git branches.
- Commit or push.
- Modify Jenkins pipelines.
- Delete or rename files.
- Introduce new dependencies into existing repositories.

You may create assessment documents in the dedicated assessment directory.

Inspect the repositories in read-only mode.

If you need to execute commands, prefer read-only analysis commands and do not run scripts with unknown side effects.

If the repository structure or access permissions are unclear, report the limitation.

Do not invent missing information.

## 16. Final Assessment Report

At the end, provide an executive summary containing:

1. Number of repositories inspected.
2. Number of applications.
3. Number of reusable libraries.
4. Number of dependency relationships.
5. Number of circular dependencies.
6. Critical architectural violations.
7. Recommended target architecture.
8. Estimated migration complexity.
9. High-risk changes.
10. Recommended pilot repository chain.
11. Decisions requiring architecture-owner approval.

Distinguish clearly between:

- Verified findings.
- Architectural recommendations.
- Assumptions.
- Unknowns requiring clarification.

The ultimate objective is a maintainable, independently owned, multi-repository Playwright + TypeScript ecosystem with predictable package management, no circular dependencies, consistent imports, controlled releases and automated compatibility validation.

Do not begin implementation until the assessment and migration plan have been reviewed and explicitly approved.

## **How I would execute this**

I recommend a two-stage process rather than asking the coding agent to inspect and modify everything in one run.

**Stage 1 – Discovery**

Start here

- Give the prompt to Codex on the other VM.
- Provide access to all relevant repositories.
- Ask it to produce the assessment documents.
- Review the dependency graph and proposed architecture.

  **Stage 2 – Controlled implementation**
- Approve the architecture.
- Select one application/library dependency chain.
- Implement the changes in that chain.
- Validate local development, publishing and consumption.
- Roll out the proven pattern to other repositories.

## **Three additional precautions**

1\. **GitHub access:** Ensure the agent has read access to all repositories, including private ones. It also needs access to the relevant package metadata if you want it to inspect existing package relationships.

2\. **Repository boundaries:** Keep the assessment directory outside the individual repositories so that the agent doesn't accidentally mix architecture documentation with application source code.

3\. **Independent ownership:** The agent should not assume it can change every repository. Its implementation backlog should identify which team must approve each change.

**My recommendation:** Don't let the coding agent start fixing circular imports immediately. First get a complete cross-repository dependency graph. The most important output is understanding which dependencies are architecturally wrong versus which ones merely need better package management.

Once that is established, we can turn the assessment into an implementation sequence with minimal disruption to the State Fund teams.