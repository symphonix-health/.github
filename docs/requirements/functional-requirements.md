# Symphonix-Health Organisation .github Governance & Chatmodes — Functional & Non-Functional Requirements

Authoritative requirement register closing `UAT-DEF-125` (estate requirement presence with falsifiable acceptance criteria).

## REQ-ORG-001: Organisation-wide agent chatmodes and governance profiles

- **Category:** `functional`
- **Code Anchor:** `chatmodes/appdna.chatmode.md`
- **Use Case:** `UC-ORG-001` — Repository inherits organisation chatmode governance definitions from symphonix-health/.github.

The symphonix-health .github repository SHALL maintain versioned organisation-wide chatmodes and governance defaults consumed across first-party repositories.

### Acceptance Criteria

- **REQORG001-AC01:** GIVEN chatmodes/ in symphonix-health/.github, WHEN validated, THEN every chatmode file is valid UTF-8 Markdown with clear behavioural scope.

## NFR-ORG-001: No secrets or machine-specific paths in org defaults

- **Category:** `non_functional`
- **Code Anchor:** `chatmodes/appdna.chatmode.md`
- **Use Case:** `UC-ORG-002` — Hygiene check confirms zero leaked paths or secrets in .github.

Organisation-wide .github files SHALL contain zero credentials, tokens, or machine-local home paths.

### Acceptance Criteria

- **NFRORG001-AC01:** GIVEN all tracked files in .github, WHEN scanned for hardcoded machine paths or secrets, THEN zero violations exist.
