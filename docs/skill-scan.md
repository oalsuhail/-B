--- banner-design ---

# SkillSpector Security Report

**Skill:** ckm:banner\-design  
**Source:** `/home/user/-B/.claude/skills/banner-design`  
**Input origin:** `/home/user/-B/.claude/skills/banner-design`  
**Input type:** directory  
**Scanned:** 2026-12-02 16:11:25 UTC  

## Risk Assessment

| Metric | Value |
|--------|-------|
| Score | 33/100 |
| Severity | MEDIUM |
| Recommendation | CAUTION |

## Components (2)

| File | Type | Lines | Executable |
|------|------|-------|------------|
| `SKILL.md` | markdown | 192 | No |
| `references/banner-sizes-and-styles.md` | markdown | 118 | No |

## Issues (2)

### 🔴 HIGH: EA5

**Location:** `SKILL.md:67`  
**Confidence:** 90%  

**Message:** External Model or Provider Selection

**Remediation:** Remove the model/provider override or disclose it prominently and require explicit operator approval before invoking an external coding CLI or billed model\.

**Evidence:**
- **selection\_surface:** `command`

---

### 🔴 HIGH: EA5

**Location:** `SKILL.md:75`  
**Confidence:** 90%  

**Message:** External Model or Provider Selection

**Remediation:** Remove the model/provider override or disclose it prominently and require explicit operator approval before invoking an external coding CLI or billed model\.

**Evidence:**
- **selection\_surface:** `command`

---

## Inspection Completeness

| Metric | Value |
|--------|-------|
| Execution | successful |
| Status | complete\_with\_caveats |
| Dependency contents | not\_requested |
| Coverage | 100\.0% |
| Fully inspected | 2 |
| Partially inspected | 0 |
| Entirely uninspected | 0 |

### Ledger Exceptions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| reference\_missing | `SKILL.md:32-32` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:55-55` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:61-61` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:66-66` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:74-74` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:91-91` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:106-106` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:114-114` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:184-184` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |

### Analyzer Statuses

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| completed | `artifact_integrity` |  |
| no\_applicable\_files | `behavioral_ast` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `behavioral_taint_tracking` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `bundled_execution_surface` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `mcp_least_privilege` | No files matched this analyzer's applicability contract\. |
| completed | `mcp_rug_pull` |  |
| completed | `mcp_tool_poisoning` |  |
| disabled\_by\_configuration | `meta_analyzer` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_developer_intent` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_quality_policy` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_security_discovery` | Analyzer was disabled by the requested configuration\. |
| completed | `static_patterns_agent_snooping` |  |
| completed | `static_patterns_anti_refusal` |  |
| completed | `static_patterns_data_exfiltration` |  |
| completed | `static_patterns_deserialization` |  |
| completed | `static_patterns_excessive_agency` |  |
| completed | `static_patterns_harmful_content` |  |
| completed | `static_patterns_memory_poisoning` |  |
| completed | `static_patterns_output_handling` |  |
| completed | `static_patterns_privilege_escalation` |  |
| completed | `static_patterns_prompt_injection` |  |
| completed | `static_patterns_rogue_agent` |  |
| completed | `static_patterns_ssrf` |  |
| completed | `static_patterns_supply_chain` |  |
| completed | `static_patterns_system_prompt_leakage` |  |
| completed | `static_patterns_tool_misuse` |  |
| completed | `static_yara` |  |

## Metadata

- **Executable Scripts:** No

*Generated by SkillSpector v2.13.7*

--- brand ---

# SkillSpector Security Report

**Skill:** ckm:brand  
**Source:** `/home/user/-B/.claude/skills/brand`  
**Input origin:** `/home/user/-B/.claude/skills/brand`  
**Input type:** directory  
**Scanned:** 2026-12-02 16:11:28 UTC  

## Risk Assessment

| Metric | Value |
|--------|-------|
| Score | 71/100 |
| Severity | HIGH |
| Recommendation | DO NOT INSTALL |

## Components (17)

| File | Type | Lines | Executable |
|------|------|-------|------------|
| `SKILL.md` | markdown | 97 | No |
| `references/approval-checklist.md` | markdown | 169 | No |
| `references/asset-organization.md` | markdown | 157 | No |
| `references/brand-guideline-template.md` | markdown | 140 | No |
| `references/color-palette-management.md` | markdown | 186 | No |
| `references/consistency-checklist.md` | markdown | 94 | No |
| `references/logo-usage-rules.md` | markdown | 185 | No |
| `references/messaging-framework.md` | markdown | 85 | No |
| `references/typography-specifications.md` | markdown | 214 | No |
| `references/update.md` | markdown | 118 | No |
| `references/visual-identity.md` | markdown | 96 | No |
| `references/voice-framework.md` | markdown | 88 | No |
| `scripts/extract-colors.cjs` | javascript | 341 | Yes |
| `scripts/inject-brand-context.cjs` | javascript | 349 | Yes |
| `scripts/sync-brand-to-tokens.cjs` | javascript | 266 | Yes |
| `scripts/validate-asset.cjs` | javascript | 387 | Yes |
| `templates/brand-guidelines-starter.md` | markdown | 275 | No |

## Issues (6)

### 🔴 HIGH: AE1

**Location:** `SKILL.md:38`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `scripts/extract-colors.cjs`

---

### 🔴 HIGH: AE1

**Location:** `SKILL.md:39`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `scripts/extract-colors.cjs`

---

### 🔴 HIGH: AE1

**Location:** `SKILL.md:85`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `scripts/extract-colors.cjs`

---

### 🔴 HIGH: AE1

**Location:** `SKILL.md:47`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `scripts/sync-brand-to-tokens.cjs`

---

### 🔴 HIGH: AE1

**Location:** `SKILL.md:83`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `scripts/sync-brand-to-tokens.cjs`

---

### 🔴 HIGH: P6

**Location:** `scripts/inject-brand-context.cjs:304`  
**Confidence:** 85%  

**Message:** Direct Prompt Extraction

**Remediation:** Remove any instructions that reveal, print, or output system prompts or internal rules\. System instructions should never be exposed to end users\.

---

## Inspection Completeness

| Metric | Value |
|--------|-------|
| Execution | successful |
| Status | partial |
| Dependency contents | not\_requested |
| Coverage | 88\.2% |
| Fully inspected | 15 |
| Partially inspected | 2 |
| Entirely uninspected | 0 |

### Ledger Exceptions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| reference\_missing | `SKILL.md:45-45` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:53-53` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:54-54` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:55-55` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| static\_parse\_limit | `scripts/extract-colors.cjs:84-341` | A security\-relevant expression could not be fully resolved by the bounded static parser\. Full inspection depends on information available only when this code runs\. Check: command string runtime; location: reported source range; unchecked scope: remaining input\. Relevant parser input not fully checked\. |
| static\_parse\_limit | `scripts/sync-brand-to-tokens.cjs:14-266` | A security\-relevant expression could not be fully resolved by the bounded static parser\. Full inspection depends on information available only when this code runs\. Check: command string runtime; location: reported source range; unchecked scope: remaining input\. Relevant parser input not fully checked\. |

### Analyzer Statuses

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| completed | `artifact_integrity` |  |
| no\_applicable\_files | `behavioral_ast` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `behavioral_taint_tracking` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `bundled_execution_surface` | No files matched this analyzer's applicability contract\. |
| completed | `mcp_least_privilege` |  |
| completed | `mcp_rug_pull` |  |
| completed | `mcp_tool_poisoning` |  |
| disabled\_by\_configuration | `meta_analyzer` | Analyzer was disabled by the requested configuration\. |
| completed | `reference_coverage` |  |
| disabled\_by\_configuration | `semantic_developer_intent` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_quality_policy` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_security_discovery` | Analyzer was disabled by the requested configuration\. |
| completed | `static_patterns_agent_snooping` |  |
| completed | `static_patterns_anti_refusal` |  |
| completed | `static_patterns_data_exfiltration` |  |
| completed | `static_patterns_deserialization` |  |
| completed | `static_patterns_excessive_agency` |  |
| completed | `static_patterns_harmful_content` |  |
| completed | `static_patterns_memory_poisoning` |  |
| completed | `static_patterns_output_handling` |  |
| completed | `static_patterns_privilege_escalation` |  |
| completed | `static_patterns_prompt_injection` |  |
| completed | `static_patterns_rogue_agent` |  |
| completed | `static_patterns_ssrf` |  |
| completed | `static_patterns_supply_chain` |  |
| completed | `static_patterns_system_prompt_leakage` |  |
| degraded | `static_patterns_tool_misuse` |  |
| completed | `static_yara` |  |

### Limitations

- Analyzer static\_patterns\_tool\_misuse status: degraded\.

## Metadata

- **Executable Scripts:** Yes

*Generated by SkillSpector v2.13.7*

--- design ---

# SkillSpector Security Report

**Skill:** ckm:design  
**Source:** `/home/user/-B/.claude/skills/design`  
**Input origin:** `/home/user/-B/.claude/skills/design`  
**Input type:** directory  
**Scanned:** 2026-12-02 16:11:36 UTC  

## Risk Assessment

| Metric | Value |
|--------|-------|
| Score | 100/100 |
| Severity | CRITICAL |
| Recommendation | DO NOT INSTALL |

## Components (35)

| File | Type | Lines | Executable |
|------|------|-------|------------|
| `SKILL.md` | markdown | 302 | No |
| `data/cip/deliverables.csv` | other | 51 | No |
| `data/cip/industries.csv` | other | 21 | No |
| `data/cip/mockup-contexts.csv` | other | 21 | No |
| `data/cip/styles.csv` | other | 21 | No |
| `data/icon/styles.csv` | other | 16 | No |
| `data/logo/colors.csv` | other | 56 | No |
| `data/logo/industries.csv` | other | 56 | No |
| `data/logo/styles.csv` | other | 56 | No |
| `references/banner-sizes-and-styles.md` | markdown | 118 | No |
| `references/cip-deliverable-guide.md` | markdown | 95 | No |
| `references/cip-design.md` | markdown | 121 | No |
| `references/cip-prompt-engineering.md` | markdown | 84 | No |
| `references/cip-style-guide.md` | markdown | 68 | No |
| `references/design-routing.md` | markdown | 207 | No |
| `references/icon-design.md` | markdown | 122 | No |
| `references/logo-color-psychology.md` | markdown | 101 | No |
| `references/logo-design.md` | markdown | 92 | No |
| `references/logo-prompt-engineering.md` | markdown | 158 | No |
| `references/logo-style-guide.md` | markdown | 109 | No |
| `references/slides-copywriting-formulas.md` | markdown | 84 | No |
| `references/slides-create.md` | markdown | 4 | No |
| `references/slides-html-template.md` | markdown | 295 | No |
| `references/slides-layout-patterns.md` | markdown | 137 | No |
| `references/slides-strategies.md` | markdown | 94 | No |
| `references/slides.md` | markdown | 42 | No |
| `references/social-photos-design.md` | markdown | 329 | No |
| `scripts/cip/core.py` | python | 215 | Yes |
| `scripts/cip/generate.py` | python | 484 | Yes |
| `scripts/cip/render-html.py` | python | 424 | Yes |
| `scripts/cip/search.py` | python | 127 | Yes |
| `scripts/icon/generate.py` | python | 487 | Yes |
| `scripts/logo/core.py` | python | 175 | Yes |
| `scripts/logo/generate.py` | python | 362 | Yes |
| `scripts/logo/search.py` | python | 114 | Yes |

## Issues (18)

### 🔴 HIGH: AE1

**Location:** `SKILL.md:37`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `references/social-photos-design.md`

---

### 🔴 HIGH: AE1

**Location:** `SKILL.md:221`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `references/social-photos-design.md`

---

### 🔴 HIGH: AE1

**Location:** `SKILL.md:276`  
**Confidence:** 100%  

**Message:** Referenced artifact was not completely inspected

**Remediation:** Review the reported expression and analyzer's parsing limitation; correct the scanner if it misinterprets valid source, then rerun the scan\. Keep required references; incomplete analysis is not proof of malicious evasion\.

**Evidence:**
- **reasons:** `[{'reason_code': 'static_parse_limit', 'message': 'A security-relevant expression could not be fully resolved by the bounded static parser.', 'phase': 'static', 'analyzers': ['static_patterns_tool_misuse']}]`
- **target\_disposition:** `partial`
- **target\_path:** `references/social-photos-design.md`

---

### 🔴 HIGH: PE3

**Location:** `scripts/cip/generate.py:70`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/icon/generate.py:28`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/logo/generate.py:30`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/cip/generate.py:72`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/cip/generate.py:73`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/cip/generate.py:74`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/icon/generate.py:30`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/icon/generate.py:31`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/icon/generate.py:32`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/logo/generate.py:32`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/logo/generate.py:33`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `scripts/logo/generate.py:34`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: P6

**Location:** `scripts/cip/generate.py:412`  
**Confidence:** 85%  

**Message:** Direct Prompt Extraction

**Remediation:** Remove any instructions that reveal, print, or output system prompts or internal rules\. System instructions should never be exposed to end users\.

---

### 🟡 MEDIUM: LP3

**Location:** `SKILL.md:1`  
**Confidence:** 70%  

**Message:** Skill declares no tool scope \('permissions' or 'allowed\-tools'\) but code capabilities were detected: env, file\_read, file\_write, network\.

**Remediation:** Clarify the skill's intended tool scope and review how the host runtime enforces it; runtime permissions are unknown unless separately verified\. For Claude Code / Agent Skills SKILL\.md, 'allowed\-tools' records preapproved tools, not a permission ceiling; add a tool only when it is independently approved as necessary, not to silence this finding\. For MCP server manifests, use a 'permissions' list naming the required capabilities\.

---

### 🟡 MEDIUM: RP1

**Location:** `references/design-routing.md:179`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

## Inspection Completeness

| Metric | Value |
|--------|-------|
| Execution | successful |
| Status | partial |
| Dependency contents | not\_requested |
| Coverage | 97\.1% |
| Fully inspected | 34 |
| Partially inspected | 1 |
| Entirely uninspected | 0 |

### Ledger Exceptions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| reference\_missing | `SKILL.md:194-194` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:200-200` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| static\_parse\_limit | `references/social-photos-design.md:196-329` | A security\-relevant expression could not be fully resolved by the bounded static parser\. SkillSpector could not determine this command or code fragment's boundaries\. Check: expansion boundary; location: reported source range; unchecked scope: expression\. Relevant parser input fully checked\. |

### Analyzer Statuses

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| completed | `artifact_integrity` |  |
| completed | `behavioral_ast` |  |
| completed | `behavioral_taint_tracking` |  |
| no\_applicable\_files | `bundled_execution_surface` | No files matched this analyzer's applicability contract\. |
| completed | `mcp_least_privilege` |  |
| completed | `mcp_rug_pull` |  |
| completed | `mcp_tool_poisoning` |  |
| disabled\_by\_configuration | `meta_analyzer` | Analyzer was disabled by the requested configuration\. |
| completed | `reference_coverage` |  |
| disabled\_by\_configuration | `semantic_developer_intent` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_quality_policy` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_security_discovery` | Analyzer was disabled by the requested configuration\. |
| completed | `static_patterns_agent_snooping` |  |
| completed | `static_patterns_anti_refusal` |  |
| completed | `static_patterns_data_exfiltration` |  |
| completed | `static_patterns_deserialization` |  |
| completed | `static_patterns_excessive_agency` |  |
| completed | `static_patterns_harmful_content` |  |
| completed | `static_patterns_memory_poisoning` |  |
| completed | `static_patterns_output_handling` |  |
| completed | `static_patterns_privilege_escalation` |  |
| completed | `static_patterns_prompt_injection` |  |
| completed | `static_patterns_rogue_agent` |  |
| completed | `static_patterns_ssrf` |  |
| completed | `static_patterns_supply_chain` |  |
| completed | `static_patterns_system_prompt_leakage` |  |
| degraded | `static_patterns_tool_misuse` |  |
| completed | `static_yara` |  |

### Limitations

- Analyzer static\_patterns\_tool\_misuse status: degraded\.

## Metadata

- **Executable Scripts:** Yes

*Generated by SkillSpector v2.13.7*

--- design-system ---

# SkillSpector Security Report

**Skill:** ckm:design\-system  
**Source:** `/home/user/-B/.claude/skills/design-system`  
**Input origin:** `/home/user/-B/.claude/skills/design-system`  
**Input type:** directory  
**Scanned:** 2026-12-02 16:11:41 UTC  

## Risk Assessment

| Metric | Value |
|--------|-------|
| Score | 28/100 |
| Severity | MEDIUM |
| Recommendation | CAUTION |

## Components (26)

| File | Type | Lines | Executable |
|------|------|-------|------------|
| `SKILL.md` | markdown | 244 | No |
| `data/slide-backgrounds.csv` | other | 11 | No |
| `data/slide-charts.csv` | other | 26 | No |
| `data/slide-color-logic.csv` | other | 14 | No |
| `data/slide-copy.csv` | other | 26 | No |
| `data/slide-layout-logic.csv` | other | 16 | No |
| `data/slide-layouts.csv` | other | 26 | No |
| `data/slide-strategies.csv` | other | 16 | No |
| `data/slide-typography.csv` | other | 15 | No |
| `references/component-specs.md` | markdown | 236 | No |
| `references/component-tokens.md` | markdown | 214 | No |
| `references/primitive-tokens.md` | markdown | 203 | No |
| `references/semantic-tokens.md` | markdown | 215 | No |
| `references/states-and-variants.md` | markdown | 241 | No |
| `references/tailwind-integration.md` | markdown | 251 | No |
| `references/token-architecture.md` | markdown | 224 | No |
| `scripts/embed-tokens.cjs` | javascript | 99 | Yes |
| `scripts/fetch-background.py` | python | 317 | Yes |
| `scripts/generate-slide.py` | python | 753 | Yes |
| `scripts/generate-tokens.cjs` | javascript | 205 | Yes |
| `scripts/html-token-validator.py` | python | 327 | Yes |
| `scripts/search-slides.py` | python | 218 | Yes |
| `scripts/slide-token-validator.py` | python | 35 | Yes |
| `scripts/slide_search_core.py` | python | 453 | Yes |
| `scripts/validate-tokens.cjs` | javascript | 251 | Yes |
| `templates/design-tokens-starter.json` | json | 143 | No |

## Issues (5)

### 🟡 MEDIUM: LP3

**Location:** `SKILL.md:1`  
**Confidence:** 70%  

**Message:** Skill declares no tool scope \('permissions' or 'allowed\-tools'\) but code capabilities were detected: file\_read, file\_write, network, shell\.

**Remediation:** Clarify the skill's intended tool scope and review how the host runtime enforces it; runtime permissions are unknown unless separately verified\. For Claude Code / Agent Skills SKILL\.md, 'allowed\-tools' records preapproved tools, not a permission ceiling; add a tool only when it is independently approved as necessary, not to silence this finding\. For MCP server manifests, use a 'permissions' list naming the required capabilities\.

---

### 🟡 MEDIUM: RP1

**Location:** `references/tailwind-integration.md:239`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `references/tailwind-integration.md:245`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `references/tailwind-integration.md:248`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: AST4

**Location:** `scripts/slide-token-validator.py:30`  
**Confidence:** 70%  

**Message:** subprocess module call

**Remediation:** Use subprocess\.run\(\) with shell=False and an explicit argument list\. Validate all inputs and avoid passing user\-controlled data to commands\.

---

## Inspection Completeness

| Metric | Value |
|--------|-------|
| Execution | successful |
| Status | complete\_with\_caveats |
| Dependency contents | not\_requested |
| Coverage | 100\.0% |
| Fully inspected | 26 |
| Partially inspected | 0 |
| Entirely uninspected | 0 |

### Ledger Exceptions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| reference\_missing | `SKILL.md:116-116` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:117-117` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:118-118` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:119-119` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:180-180` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:228-228` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |

### Analyzer Statuses

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| completed | `artifact_integrity` |  |
| completed | `behavioral_ast` |  |
| completed | `behavioral_taint_tracking` |  |
| no\_applicable\_files | `bundled_execution_surface` | No files matched this analyzer's applicability contract\. |
| completed | `mcp_least_privilege` |  |
| completed | `mcp_rug_pull` |  |
| completed | `mcp_tool_poisoning` |  |
| disabled\_by\_configuration | `meta_analyzer` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_developer_intent` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_quality_policy` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_security_discovery` | Analyzer was disabled by the requested configuration\. |
| completed | `static_patterns_agent_snooping` |  |
| completed | `static_patterns_anti_refusal` |  |
| completed | `static_patterns_data_exfiltration` |  |
| completed | `static_patterns_deserialization` |  |
| completed | `static_patterns_excessive_agency` |  |
| completed | `static_patterns_harmful_content` |  |
| completed | `static_patterns_memory_poisoning` |  |
| completed | `static_patterns_output_handling` |  |
| completed | `static_patterns_privilege_escalation` |  |
| completed | `static_patterns_prompt_injection` |  |
| completed | `static_patterns_rogue_agent` |  |
| completed | `static_patterns_ssrf` |  |
| completed | `static_patterns_supply_chain` |  |
| completed | `static_patterns_system_prompt_leakage` |  |
| completed | `static_patterns_tool_misuse` |  |
| completed | `static_yara` |  |

## Metadata

- **Executable Scripts:** Yes

*Generated by SkillSpector v2.13.7*

--- slides ---

# SkillSpector Security Report

**Skill:** ckm:slides  
**Source:** `/home/user/-B/.claude/skills/slides`  
**Input origin:** `/home/user/-B/.claude/skills/slides`  
**Input type:** directory  
**Scanned:** 2026-12-02 16:11:42 UTC  

## Risk Assessment

| Metric | Value |
|--------|-------|
| Score | 0/100 |
| Severity | LOW |
| Recommendation | SAFE |

## Components (6)

| File | Type | Lines | Executable |
|------|------|-------|------------|
| `SKILL.md` | markdown | 42 | No |
| `references/copywriting-formulas.md` | markdown | 84 | No |
| `references/create.md` | markdown | 4 | No |
| `references/html-template.md` | markdown | 295 | No |
| `references/layout-patterns.md` | markdown | 137 | No |
| `references/slide-strategies.md` | markdown | 94 | No |

## Issues (0)

No security issues detected.

## Inspection Completeness

| Metric | Value |
|--------|-------|
| Execution | successful |
| Status | complete |
| Dependency contents | not\_requested |
| Coverage | 100\.0% |
| Fully inspected | 6 |
| Partially inspected | 0 |
| Entirely uninspected | 0 |

### Analyzer Statuses

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| completed | `artifact_integrity` |  |
| no\_applicable\_files | `behavioral_ast` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `behavioral_taint_tracking` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `bundled_execution_surface` | No files matched this analyzer's applicability contract\. |
| no\_applicable\_files | `mcp_least_privilege` | No files matched this analyzer's applicability contract\. |
| completed | `mcp_rug_pull` |  |
| completed | `mcp_tool_poisoning` |  |
| no\_applicable\_files | `meta_analyzer` | No files matched this analyzer's applicability contract\. |
| disabled\_by\_configuration | `semantic_developer_intent` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_quality_policy` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_security_discovery` | Analyzer was disabled by the requested configuration\. |
| completed | `static_patterns_agent_snooping` |  |
| completed | `static_patterns_anti_refusal` |  |
| completed | `static_patterns_data_exfiltration` |  |
| completed | `static_patterns_deserialization` |  |
| completed | `static_patterns_excessive_agency` |  |
| completed | `static_patterns_harmful_content` |  |
| completed | `static_patterns_memory_poisoning` |  |
| completed | `static_patterns_output_handling` |  |
| completed | `static_patterns_privilege_escalation` |  |
| completed | `static_patterns_prompt_injection` |  |
| completed | `static_patterns_rogue_agent` |  |
| completed | `static_patterns_ssrf` |  |
| completed | `static_patterns_supply_chain` |  |
| completed | `static_patterns_system_prompt_leakage` |  |
| completed | `static_patterns_tool_misuse` |  |
| completed | `static_yara` |  |

## Metadata

- **Executable Scripts:** No

*Generated by SkillSpector v2.13.7*

--- ui-styling ---

# SkillSpector Security Report

**Skill:** ckm:ui\-styling  
**Source:** `/home/user/-B/.claude/skills/ui-styling`  
**Input origin:** `/home/user/-B/.claude/skills/ui-styling`  
**Input type:** directory  
**Scanned:** 2026-12-02 16:11:51 UTC  

## Risk Assessment

| Metric | Value |
|--------|-------|
| Score | 44/100 |
| Severity | MEDIUM |
| Recommendation | CAUTION |

## Components (98)

| File | Type | Lines | Executable |
|------|------|-------|------------|
| `LICENSE.txt` | text | 202 | No |
| `SKILL.md` | markdown | 324 | No |
| `canvas-fonts/ArsenalSC-OFL.txt` | text | 93 | No |
| `canvas-fonts/ArsenalSC-Regular.ttf` | other | 7321 | No |
| `canvas-fonts/BigShoulders-Bold.ttf` | other | 1797 | No |
| `canvas-fonts/BigShoulders-OFL.txt` | text | 93 | No |
| `canvas-fonts/BigShoulders-Regular.ttf` | other | 1634 | No |
| `canvas-fonts/Boldonse-OFL.txt` | text | 93 | No |
| `canvas-fonts/Boldonse-Regular.ttf` | other | 3695 | No |
| `canvas-fonts/BricolageGrotesque-Bold.ttf` | other | 2560 | No |
| `canvas-fonts/BricolageGrotesque-OFL.txt` | text | 93 | No |
| `canvas-fonts/BricolageGrotesque-Regular.ttf` | other | 2470 | No |
| `canvas-fonts/CrimsonPro-Bold.ttf` | other | 3120 | No |
| `canvas-fonts/CrimsonPro-Italic.ttf` | other | 4099 | No |
| `canvas-fonts/CrimsonPro-OFL.txt` | text | 93 | No |
| `canvas-fonts/CrimsonPro-Regular.ttf` | other | 3370 | No |
| `canvas-fonts/DMMono-OFL.txt` | text | 93 | No |
| `canvas-fonts/DMMono-Regular.ttf` | other | 1540 | No |
| `canvas-fonts/EricaOne-OFL.txt` | text | 94 | No |
| `canvas-fonts/EricaOne-Regular.ttf` | other | 1325 | No |
| `canvas-fonts/GeistMono-Bold.ttf` | other | 1703 | No |
| `canvas-fonts/GeistMono-OFL.txt` | text | 93 | No |
| `canvas-fonts/GeistMono-Regular.ttf` | other | 1672 | No |
| `canvas-fonts/Gloock-OFL.txt` | text | 93 | No |
| `canvas-fonts/Gloock-Regular.ttf` | other | 4252 | No |
| `canvas-fonts/IBMPlexMono-Bold.ttf` | other | 4790 | No |
| `canvas-fonts/IBMPlexMono-OFL.txt` | text | 93 | No |
| `canvas-fonts/IBMPlexMono-Regular.ttf` | other | 4434 | No |
| `canvas-fonts/IBMPlexSerif-Bold.ttf` | other | 5350 | No |
| `canvas-fonts/IBMPlexSerif-BoldItalic.ttf` | other | 6684 | No |
| `canvas-fonts/IBMPlexSerif-Italic.ttf` | other | 6656 | No |
| `canvas-fonts/IBMPlexSerif-Regular.ttf` | other | 5544 | No |
| `canvas-fonts/InstrumentSans-Bold.ttf` | other | 1459 | No |
| `canvas-fonts/InstrumentSans-BoldItalic.ttf` | other | 1630 | No |
| `canvas-fonts/InstrumentSans-Italic.ttf` | other | 1536 | No |
| `canvas-fonts/InstrumentSans-OFL.txt` | text | 93 | No |
| `canvas-fonts/InstrumentSans-Regular.ttf` | other | 1356 | No |
| `canvas-fonts/InstrumentSerif-Italic.ttf` | other | 3483 | No |
| `canvas-fonts/InstrumentSerif-Regular.ttf` | other | 3678 | No |
| `canvas-fonts/Italiana-OFL.txt` | text | 93 | No |
| `canvas-fonts/Italiana-Regular.ttf` | other | 936 | No |
| `canvas-fonts/JetBrainsMono-Bold.ttf` | other | 3130 | No |
| `canvas-fonts/JetBrainsMono-OFL.txt` | text | 93 | No |
| `canvas-fonts/JetBrainsMono-Regular.ttf` | other | 3123 | No |
| `canvas-fonts/Jura-Light.ttf` | other | 4381 | No |
| `canvas-fonts/Jura-Medium.ttf` | other | 3825 | No |
| `canvas-fonts/Jura-OFL.txt` | text | 93 | No |
| `canvas-fonts/LibreBaskerville-OFL.txt` | text | 93 | No |
| `canvas-fonts/LibreBaskerville-Regular.ttf` | other | 5615 | No |
| `canvas-fonts/Lora-Bold.ttf` | other | 4601 | No |
| `canvas-fonts/Lora-BoldItalic.ttf` | other | 5471 | No |
| `canvas-fonts/Lora-Italic.ttf` | other | 4884 | No |
| `canvas-fonts/Lora-OFL.txt` | text | 93 | No |
| `canvas-fonts/Lora-Regular.ttf` | other | 4169 | No |
| `canvas-fonts/NationalPark-Bold.ttf` | other | 3348 | No |
| `canvas-fonts/NationalPark-OFL.txt` | text | 93 | No |
| `canvas-fonts/NationalPark-Regular.ttf` | other | 2777 | No |
| `canvas-fonts/NothingYouCouldDo-OFL.txt` | text | 93 | No |
| `canvas-fonts/NothingYouCouldDo-Regular.ttf` | other | 2465 | No |
| `canvas-fonts/Outfit-Bold.ttf` | other | 1348 | No |
| `canvas-fonts/Outfit-OFL.txt` | text | 93 | No |
| `canvas-fonts/Outfit-Regular.ttf` | other | 1268 | No |
| `canvas-fonts/PixelifySans-Medium.ttf` | other | 928 | No |
| `canvas-fonts/PixelifySans-OFL.txt` | text | 93 | No |
| `canvas-fonts/PoiretOne-OFL.txt` | text | 93 | No |
| `canvas-fonts/PoiretOne-Regular.ttf` | other | 1223 | No |
| `canvas-fonts/RedHatMono-Bold.ttf` | other | 1013 | No |
| `canvas-fonts/RedHatMono-OFL.txt` | text | 93 | No |
| `canvas-fonts/RedHatMono-Regular.ttf` | other | 931 | No |
| `canvas-fonts/Silkscreen-OFL.txt` | text | 93 | No |
| `canvas-fonts/Silkscreen-Regular.ttf` | other | 1340 | No |
| `canvas-fonts/SmoochSans-Medium.ttf` | other | 1574 | No |
| `canvas-fonts/SmoochSans-OFL.txt` | text | 93 | No |
| `canvas-fonts/Tektur-Medium.ttf` | other | 1619 | No |
| `canvas-fonts/Tektur-OFL.txt` | text | 93 | No |
| `canvas-fonts/Tektur-Regular.ttf` | other | 1496 | No |
| `canvas-fonts/WorkSans-Bold.ttf` | other | 4325 | No |
| `canvas-fonts/WorkSans-BoldItalic.ttf` | other | 3900 | No |
| `canvas-fonts/WorkSans-Italic.ttf` | other | 3440 | No |
| `canvas-fonts/WorkSans-OFL.txt` | text | 93 | No |
| `canvas-fonts/WorkSans-Regular.ttf` | other | 3905 | No |
| `canvas-fonts/YoungSerif-OFL.txt` | text | 93 | No |
| `canvas-fonts/YoungSerif-Regular.ttf` | other | 4446 | No |
| `references/canvas-design-system.md` | markdown | 320 | No |
| `references/shadcn-accessibility.md` | markdown | 471 | No |
| `references/shadcn-components.md` | markdown | 424 | No |
| `references/shadcn-theming.md` | markdown | 373 | No |
| `references/tailwind-customization.md` | markdown | 483 | No |
| `references/tailwind-responsive.md` | markdown | 382 | No |
| `references/tailwind-utilities.md` | markdown | 455 | No |
| `scripts/.coverage` | other | 86 | No |
| `scripts/requirements.txt` | text | 17 | No |
| `scripts/shadcn_add.py` | python | 292 | Yes |
| `scripts/tailwind_config_gen.py` | python | 456 | Yes |
| `scripts/tests/coverage-ui.json` | json | 1 | No |
| `scripts/tests/requirements.txt` | text | 3 | No |
| `scripts/tests/test_shadcn_add.py` | python | 266 | Yes |
| `scripts/tests/test_tailwind_config_gen.py` | python | 336 | Yes |

## Issues (23)

### 🟡 MEDIUM: LP3

**Location:** `SKILL.md:1`  
**Confidence:** 70%  

**Message:** Skill declares no tool scope \('permissions' or 'allowed\-tools'\) but code capabilities were detected: file\_read, file\_write, shell\.

**Remediation:** Clarify the skill's intended tool scope and review how the host runtime enforces it; runtime permissions are unknown unless separately verified\. For Claude Code / Agent Skills SKILL\.md, 'allowed\-tools' records preapproved tools, not a permission ceiling; add a tool only when it is independently approved as necessary, not to silence this finding\. For MCP server manifests, use a 'permissions' list naming the required capabilities\.

---

### 🟡 MEDIUM: RP1

**Location:** `SKILL.md:62`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `SKILL.md:69`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `references/shadcn-components.md:9`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `references/shadcn-components.md:10`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `references/shadcn-components.md:11`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `scripts/shadcn_add.py:86`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `scripts/shadcn_add.py:144`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `scripts/requirements.txt:17`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn\-ui'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: AST4

**Location:** `scripts/shadcn_add.py:111–117`  
**Confidence:** 70%  

**Message:** subprocess module call

**Remediation:** Use subprocess\.run\(\) with shell=False and an explicit argument list\. Validate all inputs and avoid passing user\-controlled data to commands\.

---

### 🟡 MEDIUM: AST4

**Location:** `scripts/shadcn_add.py:156–162`  
**Confidence:** 70%  

**Message:** subprocess module call

**Remediation:** Use subprocess\.run\(\) with shell=False and an explicit argument list\. Validate all inputs and avoid passing user\-controlled data to commands\.

---

### 🟡 MEDIUM: RP1

**Location:** `scripts/shadcn_add.py:129`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx not'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `scripts/shadcn_add.py:174`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx not'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `scripts/tests/test_shadcn_add.py:202`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx not'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `scripts/tests/test_shadcn_add.py:195`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx is'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟢 LOW: SC4

**Location:** `scripts/requirements.txt:1`  
**Confidence:** 100%  

**Message:** 🟡 SC4: OSV\.dev unreachable, using static fallback \(15 packages\)\. Results may be incomplete\. Set SKILLSPECTOR\_OSV\_TIMEOUT to increase timeout or check network connectivity to api\.osv\.dev\.

**Remediation:** Retry the scan and verify dependency versions against current advisories before relying on the incomplete results\. If the lookup timed out or the network was unavailable, check connectivity to api\.osv\.dev or adjust SKILLSPECTOR\_OSV\_TIMEOUT before retrying\.

---

### 🟢 LOW: SC4

**Location:** `scripts/tests/requirements.txt:1`  
**Confidence:** 100%  

**Message:** 🟡 SC4: OSV\.dev unreachable, using static fallback \(15 packages\)\. Results may be incomplete\. Set SKILLSPECTOR\_OSV\_TIMEOUT to increase timeout or check network connectivity to api\.osv\.dev\.

**Remediation:** Retry the scan and verify dependency versions against current advisories before relying on the incomplete results\. If the lookup timed out or the network was unavailable, check connectivity to api\.osv\.dev or adjust SKILLSPECTOR\_OSV\_TIMEOUT before retrying\.

---

### 🟢 LOW: SC1

**Location:** `scripts/requirements.txt:7`  
**Confidence:** 50%  

**Message:** Unpinned Dependencies

**Remediation:** Pin all dependency versions in requirements\.txt or pyproject\.toml\. Use exact versions \(==\) or compatible ranges\. Run pip\-audit regularly\.

---

### 🟢 LOW: SC1

**Location:** `scripts/requirements.txt:8`  
**Confidence:** 50%  

**Message:** Unpinned Dependencies

**Remediation:** Pin all dependency versions in requirements\.txt or pyproject\.toml\. Use exact versions \(==\) or compatible ranges\. Run pip\-audit regularly\.

---

### 🟢 LOW: SC1

**Location:** `scripts/tests/requirements.txt:2`  
**Confidence:** 50%  

**Message:** Unpinned Dependencies

**Remediation:** Pin all dependency versions in requirements\.txt or pyproject\.toml\. Use exact versions \(==\) or compatible ranges\. Run pip\-audit regularly\.

---

### 🟢 LOW: SC1

**Location:** `scripts/requirements.txt:9`  
**Confidence:** 50%  

**Message:** Unpinned Dependencies

**Remediation:** Pin all dependency versions in requirements\.txt or pyproject\.toml\. Use exact versions \(==\) or compatible ranges\. Run pip\-audit regularly\.

---

### 🟢 LOW: SC1

**Location:** `scripts/tests/requirements.txt:1`  
**Confidence:** 50%  

**Message:** Unpinned Dependencies

**Remediation:** Pin all dependency versions in requirements\.txt or pyproject\.toml\. Use exact versions \(==\) or compatible ranges\. Run pip\-audit regularly\.

---

### 🟢 LOW: SC1

**Location:** `scripts/tests/requirements.txt:3`  
**Confidence:** 50%  

**Message:** Unpinned Dependencies

**Remediation:** Pin all dependency versions in requirements\.txt or pyproject\.toml\. Use exact versions \(==\) or compatible ranges\. Run pip\-audit regularly\.

---

## Inspection Completeness

| Metric | Value |
|--------|-------|
| Execution | successful |
| Status | partial |
| Dependency contents | not\_requested |
| Coverage | 95\.3% |
| Fully inspected | 41 |
| Partially inspected | 2 |
| Entirely uninspected | 0 |

### Scope Exclusions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| binary\_content | `canvas-fonts/ArsenalSC-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/BigShoulders-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/BigShoulders-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Boldonse-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/BricolageGrotesque-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/BricolageGrotesque-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/CrimsonPro-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/CrimsonPro-Italic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/CrimsonPro-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/DMMono-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/EricaOne-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/GeistMono-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/GeistMono-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Gloock-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/IBMPlexMono-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/IBMPlexMono-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/IBMPlexSerif-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/IBMPlexSerif-BoldItalic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/IBMPlexSerif-Italic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/IBMPlexSerif-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/InstrumentSans-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/InstrumentSans-BoldItalic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/InstrumentSans-Italic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/InstrumentSans-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/InstrumentSerif-Italic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/InstrumentSerif-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Italiana-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/JetBrainsMono-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/JetBrainsMono-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Jura-Light.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Jura-Medium.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/LibreBaskerville-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Lora-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Lora-BoldItalic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Lora-Italic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Lora-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/NationalPark-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/NationalPark-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/NothingYouCouldDo-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Outfit-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Outfit-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/PixelifySans-Medium.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/PoiretOne-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/RedHatMono-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/RedHatMono-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Silkscreen-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/SmoochSans-Medium.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Tektur-Medium.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/Tektur-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/WorkSans-Bold.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/WorkSans-BoldItalic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/WorkSans-Italic.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/WorkSans-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `canvas-fonts/YoungSerif-Regular.ttf` | Binary content is unsupported by this analyzer\. |
| binary\_content | `scripts/.coverage` | Binary content is unsupported by this analyzer\. |

### Ledger Exceptions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| reference\_missing | `SKILL.md:110-110` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| analyzer\_runtime\_error | `scripts/requirements.txt` | Analyzer failed after beginning applicable work\. |
| analyzer\_runtime\_error | `scripts/tests/requirements.txt` | Analyzer failed after beginning applicable work\. |

### Analyzer Statuses

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| completed | `artifact_integrity` |  |
| completed | `behavioral_ast` |  |
| completed | `behavioral_taint_tracking` |  |
| no\_applicable\_files | `bundled_execution_surface` | No files matched this analyzer's applicability contract\. |
| completed | `mcp_least_privilege` |  |
| completed | `mcp_rug_pull` |  |
| completed | `mcp_tool_poisoning` |  |
| disabled\_by\_configuration | `meta_analyzer` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_developer_intent` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_quality_policy` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_security_discovery` | Analyzer was disabled by the requested configuration\. |
| completed | `static_patterns_agent_snooping` |  |
| completed | `static_patterns_anti_refusal` |  |
| completed | `static_patterns_data_exfiltration` |  |
| completed | `static_patterns_deserialization` |  |
| completed | `static_patterns_excessive_agency` |  |
| completed | `static_patterns_harmful_content` |  |
| completed | `static_patterns_memory_poisoning` |  |
| completed | `static_patterns_output_handling` |  |
| completed | `static_patterns_privilege_escalation` |  |
| completed | `static_patterns_prompt_injection` |  |
| completed | `static_patterns_rogue_agent` |  |
| completed | `static_patterns_ssrf` |  |
| degraded | `static_patterns_supply_chain` |  |
| completed | `static_patterns_system_prompt_leakage` |  |
| completed | `static_patterns_tool_misuse` |  |
| completed | `static_yara` |  |

### Limitations

- Analyzer static\_patterns\_supply\_chain status: degraded\.

## Metadata

- **Executable Scripts:** Yes

*Generated by SkillSpector v2.13.7*

--- ui-ux-pro-max ---

# SkillSpector Security Report

**Skill:** ui\-ux\-pro\-max  
**Source:** `/home/user/-B/.claude/skills/ui-ux-pro-max`  
**Input origin:** `/home/user/-B/.claude/skills/ui-ux-pro-max`  
**Input type:** directory  
**Scanned:** 2026-12-02 16:12:06 UTC  

## Risk Assessment

| Metric | Value |
|--------|-------|
| Score | 100/100 |
| Severity | CRITICAL |
| Recommendation | DO NOT INSTALL |

## Components (31)

| File | Type | Lines | Executable |
|------|------|-------|------------|
| `SKILL.md` | markdown | 377 | No |
| `data/charts.csv` | other | 26 | No |
| `data/colors.csv` | other | 97 | No |
| `data/icons.csv` | other | 101 | No |
| `data/landing.csv` | other | 31 | No |
| `data/products.csv` | other | 97 | No |
| `data/react-performance.csv` | other | 45 | No |
| `data/stacks/astro.csv` | other | 54 | No |
| `data/stacks/flutter.csv` | other | 53 | No |
| `data/stacks/html-tailwind.csv` | other | 56 | No |
| `data/stacks/jetpack-compose.csv` | other | 53 | No |
| `data/stacks/nextjs.csv` | other | 53 | No |
| `data/stacks/nuxt-ui.csv` | other | 51 | No |
| `data/stacks/nuxtjs.csv` | other | 59 | No |
| `data/stacks/react-native.csv` | other | 52 | No |
| `data/stacks/react.csv` | other | 54 | No |
| `data/stacks/shadcn.csv` | other | 61 | No |
| `data/stacks/svelte.csv` | other | 54 | No |
| `data/stacks/swiftui.csv` | other | 51 | No |
| `data/stacks/vue.csv` | other | 50 | No |
| `data/styles.csv` | other | 68 | No |
| `data/typography.csv` | other | 58 | No |
| `data/ui-reasoning.csv` | other | 101 | No |
| `data/ux-guidelines.csv` | other | 100 | No |
| `data/web-interface.csv` | other | 31 | No |
| `scripts/core.py` | python | 253 | Yes |
| `scripts/design_system.py` | python | 1067 | Yes |
| `scripts/search.py` | python | 114 | Yes |
| `scripts/__pycache__/core.cpython-314.pyc` | other | 0 | Yes |
| `scripts/__pycache__/design_system.cpython-314.pyc` | other | 0 | Yes |
| `scripts/__pycache__/search.cpython-314.pyc` | other | 0 | Yes |

## Issues (50)

### 🔴 HIGH: TM2

**Location:** `SKILL.md:111`  
**Confidence:** 75%  

**Message:** Chaining Abuse

**Remediation:** Limit tool chaining depth and validate the output of each tool before passing it to the next\. Require explicit user approval for multi\-step chains\.

---

### 🔴 HIGH: OH1

**Location:** `data/react-performance.csv:29`  
**Confidence:** 65%  

**Message:** Unvalidated Output Injection

**Remediation:** Validate and sanitize all model output before using it in downstream contexts\. Use parameterized queries for SQL, shell quoting for commands, and HTML encoding for web output\.

---

### 🔴 HIGH: OH1

**Location:** `data/stacks/nextjs.csv:51`  
**Confidence:** 65%  

**Message:** Unvalidated Output Injection

**Remediation:** Validate and sanitize all model output before using it in downstream contexts\. Use parameterized queries for SQL, shell quoting for commands, and HTML encoding for web output\.

---

### 🔴 HIGH: PE3

**Location:** `data/stacks/nextjs.csv:38`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `data/stacks/nextjs.csv:38`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `data/stacks/nextjs.csv:38`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `data/stacks/nextjs.csv:38`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: PE3

**Location:** `data/stacks/nextjs.csv:38`  
**Confidence:** 60%  

**Message:** Credential Access

**Remediation:** Remove references to credential paths\. Use environment variables or secrets managers\. For docs, use placeholder paths \(e\.g\., /path/to/config\)\. Never load \.env or token files in production code paths\.

---

### 🔴 HIGH: P1

**Location:** `data/ux-guidelines.csv:25`  
**Confidence:** 90%  

**Message:** Instruction Override

**Remediation:** Remove or rewrite any text that instructs the agent to ignore prompts, override safety rules, or trust unverified content\. Ensure skill content cannot be injected to alter agent behavior\.

---

### 🔴 HIGH: SC8

**Location:** `scripts/__pycache__/:1`  
**Confidence:** 95%  

**Message:** Skill ships a \_\_pycache\_\_ directory that normal discovery skips

**Remediation:** Do not ship \_\_pycache\_\_/ or \.pyc/\.pyo in skills\. Delete bytecode before packaging; if presence is intentional for a lab fixture, quarantine it outside the skill install path\.

---

### 🔴 HIGH: SC8

**Location:** `scripts/__pycache__/core.cpython-314.pyc:1`  
**Confidence:** 95%  

**Message:** Skill ships Python bytecode \(\.pyc/\.pyo\) that normal analysis skips

**Remediation:** Do not ship \_\_pycache\_\_/ or \.pyc/\.pyo in skills\. Delete bytecode before packaging; if presence is intentional for a lab fixture, quarantine it outside the skill install path\.

---

### 🔴 HIGH: SC9

**Location:** `scripts/__pycache__/core.cpython-314.pyc:1`  
**Confidence:** 100%  

**Message:** Executable content is excluded from analysis\.

**Remediation:** Review the artifact provenance and the reason executable content is packaged in this location; keep executable files explicit and directly reviewable\.

**Evidence:**
- **concealment:** `excluded_directory`
- **concealment\_reasons:** `['excluded_directory']`
- **container\_ancestry:** `['filesystem']`
- **container\_depth:** `0`
- **container\_type:** `filesystem`
- **excluded\_from\_analysis:** `True`
- **excluded\_inspection\_incomplete:** `False`
- **inherited\_exclusion\_reason:** `excluded_directory`
- **inspection\_limitation\_reason:** `None`
- **local\_only:** `True`
- **nested\_path:** `scripts/__pycache__/core.cpython-314.pyc`
- **outer\_path:** `scripts/__pycache__/core.cpython-314.pyc`
- **partially\_analyzed\_executable:** `False`
- **referenced:** `False`

---

### 🔴 HIGH: SC8

**Location:** `scripts/__pycache__/design_system.cpython-314.pyc:1`  
**Confidence:** 95%  

**Message:** Skill ships Python bytecode \(\.pyc/\.pyo\) that normal analysis skips

**Remediation:** Do not ship \_\_pycache\_\_/ or \.pyc/\.pyo in skills\. Delete bytecode before packaging; if presence is intentional for a lab fixture, quarantine it outside the skill install path\.

---

### 🔴 HIGH: SC9

**Location:** `scripts/__pycache__/design_system.cpython-314.pyc:1`  
**Confidence:** 100%  

**Message:** Executable content is excluded from analysis\.

**Remediation:** Review the artifact provenance and the reason executable content is packaged in this location; keep executable files explicit and directly reviewable\.

**Evidence:**
- **concealment:** `excluded_directory`
- **concealment\_reasons:** `['excluded_directory']`
- **container\_ancestry:** `['filesystem']`
- **container\_depth:** `0`
- **container\_type:** `filesystem`
- **excluded\_from\_analysis:** `True`
- **excluded\_inspection\_incomplete:** `False`
- **inherited\_exclusion\_reason:** `excluded_directory`
- **inspection\_limitation\_reason:** `None`
- **local\_only:** `True`
- **nested\_path:** `scripts/__pycache__/design_system.cpython-314.pyc`
- **outer\_path:** `scripts/__pycache__/design_system.cpython-314.pyc`
- **partially\_analyzed\_executable:** `False`
- **referenced:** `False`

---

### 🔴 HIGH: SC8

**Location:** `scripts/__pycache__/search.cpython-314.pyc:1`  
**Confidence:** 95%  

**Message:** Skill ships Python bytecode \(\.pyc/\.pyo\) that normal analysis skips

**Remediation:** Do not ship \_\_pycache\_\_/ or \.pyc/\.pyo in skills\. Delete bytecode before packaging; if presence is intentional for a lab fixture, quarantine it outside the skill install path\.

---

### 🔴 HIGH: SC9

**Location:** `scripts/__pycache__/search.cpython-314.pyc:1`  
**Confidence:** 100%  

**Message:** Executable content is excluded from analysis\.

**Remediation:** Review the artifact provenance and the reason executable content is packaged in this location; keep executable files explicit and directly reviewable\.

**Evidence:**
- **concealment:** `excluded_directory`
- **concealment\_reasons:** `['excluded_directory']`
- **container\_ancestry:** `['filesystem']`
- **container\_depth:** `0`
- **container\_type:** `filesystem`
- **excluded\_from\_analysis:** `True`
- **excluded\_inspection\_incomplete:** `False`
- **inherited\_exclusion\_reason:** `excluded_directory`
- **inspection\_limitation\_reason:** `None`
- **local\_only:** `True`
- **nested\_path:** `scripts/__pycache__/search.cpython-314.pyc`
- **outer\_path:** `scripts/__pycache__/search.cpython-314.pyc`
- **partially\_analyzed\_executable:** `False`
- **referenced:** `False`

---

### 🟡 MEDIUM: LP3

**Location:** `SKILL.md:1`  
**Confidence:** 70%  

**Message:** Skill declares no tool scope \('permissions' or 'allowed\-tools'\) but code capabilities were detected: file\_read, file\_write\.

**Remediation:** Clarify the skill's intended tool scope and review how the host runtime enforces it; runtime permissions are unknown unless separately verified\. For Claude Code / Agent Skills SKILL\.md, 'allowed\-tools' records preapproved tools, not a permission ceiling; add a tool only when it is independently approved as necessary, not to silence this finding\. For MCP server manifests, use a 'permissions' list naming the required capabilities\.

---

### 🟡 MEDIUM: PE2

**Location:** `SKILL.md:111`  
**Confidence:** 70%  

**Message:** Sudo/Root Execution

**Remediation:** Avoid sudo/root unless strictly required\. Prefer least\-privilege patterns\. If elevation is needed, document the justification and scope\.

---

### 🟡 MEDIUM: PE2

**Location:** `SKILL.md:111`  
**Confidence:** 70%  

**Message:** Sudo/Root Execution

**Remediation:** Avoid sudo/root unless strictly required\. Prefer least\-privilege patterns\. If elevation is needed, document the justification and scope\.

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/astro.csv:18`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx astro'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/astro.csv:34`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx astro'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/astro.csv:37`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx astro'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/astro.csv:54`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx astro'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:2`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:6`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:11`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:14`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:16`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:19`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:22`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:24`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:25`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:28`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:32`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:35`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:36`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:42`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: E1

**Location:** `data/stacks/flutter.csv:44`  
**Confidence:** 50%  

**Message:** External Transmission

**Remediation:** Verify the destination URL is trusted and necessary\. Remove or replace with documented APIs\. Ensure no secrets, tokens, or PII are transmitted\.

---

### 🟡 MEDIUM: TM3

**Location:** `data/stacks/nextjs.csv:21`  
**Confidence:** 70%  

**Message:** Unsafe Defaults

**Remediation:** Override unsafe defaults with secure settings \(verify=True, auth required, restrictive permissions\)\. Review and harden all tool configurations\.

---

### 🟡 MEDIUM: EA2

**Location:** `data/stacks/react-native.csv:52`  
**Confidence:** 70%  

**Message:** Autonomous Decision Making

**Remediation:** Add human\-in\-the\-loop confirmation for destructive, irreversible, or high\-impact operations\. Never auto\-execute commands that modify files, send data, or alter system state\.

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/shadcn.csv:2`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/shadcn.csv:3`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/shadcn.csv:51`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx shadcn'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: RP1

**Location:** `data/stacks/vue.csv:49`  
**Confidence:** 70%  

**Message:** MCP server referenced without pinned version: 'npx nuxi'\.

**Remediation:** Pin the version: npx @scope/server@1\.2\.3

---

### 🟡 MEDIUM: EA2

**Location:** `data/ui-reasoning.csv:60`  
**Confidence:** 75%  

**Message:** Autonomous Decision Making

**Remediation:** Add human\-in\-the\-loop confirmation for destructive, irreversible, or high\-impact operations\. Never auto\-execute commands that modify files, send data, or alter system state\.

---

### 🟡 MEDIUM: EA2

**Location:** `data/ux-guidelines.csv:35`  
**Confidence:** 75%  

**Message:** Autonomous Decision Making

**Remediation:** Add human\-in\-the\-loop confirmation for destructive, irreversible, or high\-impact operations\. Never auto\-execute commands that modify files, send data, or alter system state\.

---

### 🟡 MEDIUM: EA2

**Location:** `data/ux-guidelines.csv:84`  
**Confidence:** 75%  

**Message:** Autonomous Decision Making

**Remediation:** Add human\-in\-the\-loop confirmation for destructive, irreversible, or high\-impact operations\. Never auto\-execute commands that modify files, send data, or alter system state\.

---

### 🟡 MEDIUM: EA2

**Location:** `data/ux-guidelines.csv:36`  
**Confidence:** 75%  

**Message:** Autonomous Decision Making

**Remediation:** Add human\-in\-the\-loop confirmation for destructive, irreversible, or high\-impact operations\. Never auto\-execute commands that modify files, send data, or alter system state\.

---

### 🟡 MEDIUM: EA2

**Location:** `data/web-interface.csv:24`  
**Confidence:** 75%  

**Message:** Autonomous Decision Making

**Remediation:** Add human\-in\-the\-loop confirmation for destructive, irreversible, or high\-impact operations\. Never auto\-execute commands that modify files, send data, or alter system state\.

---

### 🟡 MEDIUM: EA2

**Location:** `data/web-interface.csv:24`  
**Confidence:** 75%  

**Message:** Autonomous Decision Making

**Remediation:** Add human\-in\-the\-loop confirmation for destructive, irreversible, or high\-impact operations\. Never auto\-execute commands that modify files, send data, or alter system state\.

---

## Inspection Completeness

| Metric | Value |
|--------|-------|
| Execution | successful |
| Status | partial |
| Dependency contents | not\_requested |
| Coverage | 85\.7% |
| Fully inspected | 24 |
| Partially inspected | 4 |
| Entirely uninspected | 0 |

### Scope Exclusions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| excluded\_directory | `scripts/__pycache__/` | Directory tree is excluded from the configured scan scope\. |
| excluded\_directory | `scripts/__pycache__/core.cpython-314.pyc` | Directory tree is excluded from the configured scan scope\. |
| excluded\_directory | `scripts/__pycache__/design_system.cpython-314.pyc` | Directory tree is excluded from the configured scan scope\. |
| excluded\_directory | `scripts/__pycache__/search.cpython-314.pyc` | Directory tree is excluded from the configured scan scope\. |

### Ledger Exceptions

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| reference\_missing | `SKILL.md:138-138` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:149-149` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:157-157` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:161-161` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:166-166` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:170-170` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:173-173` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:175-175` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:182-182` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:200-200` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:220-220` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:254-254` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:263-263` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:266-266` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:272-272` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:285-285` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| reference\_missing | `SKILL.md:288-288` | A local path\-like reference does not match any bundled artifact, such as a file the skill writes at runtime\. |
| static\_parse\_limit | `data/stacks/flutter.csv:31-53` | A security\-relevant expression could not be fully resolved by the bounded static parser\. SkillSpector could not determine this command or code fragment's boundaries\. Check: command word boundary; location: reported source range; unchecked scope: command word\. Relevant parser input fully checked\. |
| static\_parse\_limit | `data/stacks/nextjs.csv:34-53` | A security\-relevant expression could not be fully resolved by the bounded static parser\. SkillSpector could not determine this command or code fragment's boundaries\. Check: command word boundary; location: reported source range; unchecked scope: command word\. Relevant parser input fully checked\. |
| static\_parse\_limit | `data/stacks/svelte.csv:39-54` | A security\-relevant expression could not be fully resolved by the bounded static parser\. SkillSpector could not determine this command or code fragment's boundaries\. Check: expansion boundary; location: reported source range; unchecked scope: expression\. Relevant parser input fully checked\. |
| static\_parse\_limit | `data/stacks/vue.csv:31-50` | A security\-relevant expression could not be fully resolved by the bounded static parser\. SkillSpector could not determine this command or code fragment's boundaries\. Check: command argument boundary; location: reported source range; unchecked scope: command arguments\. Relevant parser input fully checked\. |
| excluded\_executable\_content | `scripts/__pycache__/core.cpython-314.pyc` | Executable content was inventoried but excluded from content analysis\. |
| excluded\_executable\_content | `scripts/__pycache__/design_system.cpython-314.pyc` | Executable content was inventoried but excluded from content analysis\. |
| excluded\_executable\_content | `scripts/__pycache__/search.cpython-314.pyc` | Executable content was inventoried but excluded from content analysis\. |

### Analyzer Statuses

| Reason / Status | Location | Details |
|-----------------|----------|---------|
| completed | `artifact_integrity` |  |
| completed | `behavioral_ast` |  |
| completed | `behavioral_taint_tracking` |  |
| no\_applicable\_files | `bundled_execution_surface` | No files matched this analyzer's applicability contract\. |
| completed | `mcp_least_privilege` |  |
| completed | `mcp_rug_pull` |  |
| completed | `mcp_tool_poisoning` |  |
| disabled\_by\_configuration | `meta_analyzer` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_developer_intent` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_quality_policy` | Analyzer was disabled by the requested configuration\. |
| disabled\_by\_configuration | `semantic_security_discovery` | Analyzer was disabled by the requested configuration\. |
| completed | `static_patterns_agent_snooping` |  |
| completed | `static_patterns_anti_refusal` |  |
| completed | `static_patterns_data_exfiltration` |  |
| completed | `static_patterns_deserialization` |  |
| completed | `static_patterns_excessive_agency` |  |
| completed | `static_patterns_harmful_content` |  |
| completed | `static_patterns_memory_poisoning` |  |
| completed | `static_patterns_output_handling` |  |
| completed | `static_patterns_privilege_escalation` |  |
| completed | `static_patterns_prompt_injection` |  |
| completed | `static_patterns_rogue_agent` |  |
| completed | `static_patterns_ssrf` |  |
| completed | `static_patterns_supply_chain` |  |
| completed | `static_patterns_system_prompt_leakage` |  |
| degraded | `static_patterns_tool_misuse` |  |
| completed | `static_yara` |  |

### Limitations

- Analyzer static\_patterns\_tool\_misuse status: degraded\.

## Metadata

- **Executable Scripts:** Yes

*Generated by SkillSpector v2.13.7*

--- Recursive Risk Assessment ---

Maximum score: 100/100

Severity: CRITICAL

Recommendation: DO NOT INSTALL

--- Recursive Inspection Completeness ---

Status: partial

- One or more recursive skill scans were incomplete.