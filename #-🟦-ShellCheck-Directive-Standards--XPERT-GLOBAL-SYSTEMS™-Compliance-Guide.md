# 🟦 ShellCheck Directive Standards — XPERT GLOBAL SYSTEMS™ Compliance Guide

**Version:** 1.0  
**Maintainer:** XPERT GLOBAL SYSTEMS™ — Engineering & Automation  
**Purpose:** Establish deterministic, audit‑ready ShellCheck usage across all contributor workflows.

---

## 1. Purpose & Scope
This document defines how ShellCheck directives must be used within the XPERT GLOBAL SYSTEMS™ ecosystem.  
It ensures:
- Predictable linting behavior  
- Contributor consistency  
- Audit‑grade traceability  
- Zero ambiguity in script validation  

These standards apply to all shell scripts across Brokerage · Media · Automation · Trust.

---

## 2. Directive Application Model

### 🔷 Global Scope
A directive placed **after or replacing the shebang** applies to the *entire script*.

### 🔷 Local Scope
A directive placed elsewhere applies only to the **next complete command**, including:
- Functions  
- Loops  
- Case blocks  

### 🔷 Compliance Constraints
- Directives **cannot** precede `else` or case branches.  
- Scripts without a shebang must attach global directives to a dummy command (`true` or `:`).  
- All directives must be justified (see Section 3).

---

## 3. Documentation Requirements
Every directive must include a **clear justification**.

### Long-form rationale
Placed **above** the directive.

### Short-form rationale
Placed **inline** at the end of the directive line.

This ensures auditability and contributor clarity.

---

## 4. Configuration File Hierarchy
ShellCheck resolves configuration using a deterministic discovery model:

1. Script directory  
2. Parent directories  
3. User home directory  
4. XDG config directory  

Only the **first discovered** `.shellcheckrc` or `shellcheckrc` is used.

---

## 5. Approved Directives

### 🔹 disable
Suppress specific warnings or ranges.  
**Must include justification.**

### 🔹 enable
Activate optional checks required by XPERT coding standards.

### 🔹 external-sources
Control whether sourced files are loaded during linting.

### 🔹 source
Explicitly define the location of a sourced file.

### 🔹 source-path
Add deterministic search paths for sourced files.  
Supports `SCRIPTDIR` for script-relative paths.

### 🔹 shell
Enforce shell dialect consistency across scripts.

---

## 6. Contributor Workflow Checklist

Before committing a script, contributors must:

- [ ] Ensure directives follow global/local scope rules  
- [ ] Document every directive with rationale  
- [ ] Avoid undocumented suppression of warnings  
- [ ] Validate `.shellcheckrc` changes through review  
- [ ] Confirm deterministic linting behavior across environments  

---

## 7. Quick-Reference Cheat Sheet

### Directive Scope
- After shebang → **entire script**  
- Elsewhere → **next command only**  
- Cannot precede `else` or case branches  

### Common Directives


### `.shellcheckrc` Example



---

## 8. Appendix: Examples (Optional)
Add real-world examples from your repo to help contributors onboard faster.

---

**XPERT GLOBAL SYSTEMS™**  
Branded · Modular · Audit‑Ready · Contributor‑Focused
