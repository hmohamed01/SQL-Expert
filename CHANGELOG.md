# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- **Live Verification** - MUST/SHOULD/Skip verification tiers in SKILL.md are now a bulleted list; as consecutive lines without blank lines between them, GitHub rendered them as one run-on paragraph

## [1.3.1] - 2026-12-05

### Security

- **Pre-commit hook** - Refuses to pack symlinks staged under `sql-expert/`. `zip` follows symlinks, so a staged link would have packed its target's contents (possibly a file outside the repository) into the committed, published archive

## [1.3.0] - 2026-12-05

### Added

- **Skill package** - `sql-expert.skill` archive at the repository root for installing without cloning; extracts to a top-level `sql-expert/` folder matching the skill's `name` field
- **Package installation** - README instructions for extracting the package at user and project level on macOS/Linux and Windows, including a fallback for Windows PowerShell 5.1
- **Pre-commit hook** - `.githooks/pre-commit` repacks `sql-expert.skill` whenever anything under `sql-expert/` is staged, keeping the committed archive in sync with its sources. Packs from the git index rather than the working tree, so the archive matches the commit even under partial staging (`git add -p`). Skips commits that touch no skill files, drops the archive if the skill directory is removed, and warns instead of failing when `zip` is unavailable
- **Hook installer** - `.githooks/install.sh` sets `core.hooksPath` to the tracked hooks directory, since git does not clone `.git/hooks`

### Changed

- **Installation docs** - Folder-copy instructions moved under a "From source" subsection; the `.skill` package is now the recommended install method

## [1.2.0] - 2026-04-12

### Changed

- **Live Verification** - Rewrote verification section with clearer conditional tiers (MUST/SHOULD/Skip) to prevent over-verification of stable syntax
- **Documentation URL patterns** - Fixed raw GitHub URL patterns to include `-transact-sql.md` suffix matching Microsoft's actual file naming
- **Verification workflow** - Consolidated into a unified 3-step flow: WebFetch → WebSearch fallback → state uncertainty
- **Result handling** - Added "What to Extract" guidance so verified docs are used consistently (syntax, parameters, return type, version, deprecations)

### Removed

- Invalid WebFetch "Prompt" parameter from tool usage instructions

## [1.1.0] - 2026-02-06

### Added

- **Live Verification** - WebFetch/WebSearch workflow for verifying T-SQL syntax against Microsoft's official GitHub documentation (`MicrosoftDocs/sql-docs`)
- **Documentation Sources** - Raw markdown URL patterns for T-SQL functions, statements, data types, and language elements
- **Verification guidance** - Decision matrix for when verification is required vs. optional
- **Structured Workflows** - Three guided workflows for query development, performance optimization, and security implementation
- **Key Patterns** - Inline quick-reference examples for pagination, running totals, and safe dynamic SQL
- **Documentation Resources** - Links to official SQL Server docs, T-SQL reference, and GitHub raw docs

## [1.0.0] - 2025-05-15

### Added

- Initial skill with SKILL.md and five reference documents
- Query patterns reference (CTEs, pagination, PIVOT, MERGE, window functions, APPLY)
- Performance tuning reference (execution plans, parameter sniffing, Query Store, wait statistics)
- Security reference (SQL injection prevention, dynamic SQL safety, permissions, data masking)
- Data types reference (type selection, collation, precision/scale, storage optimization)
- Transactions reference (isolation levels, deadlock prevention, distributed transactions, sagas)
- README with installation instructions for macOS/Linux/Windows
- Support for SQL Server 2016-2022
