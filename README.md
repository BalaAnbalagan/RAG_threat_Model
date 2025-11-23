# RAG System Threat Model

Comprehensive threat model for a Retrieval-Augmented Generation (RAG) system using STRIDE, DREAD, and MITRE ATT&CK methodologies.

## Overview

This repository contains a complete threat model analysis for an enterprise RAG system that combines document retrieval with LLM processing.

### Threat Summary
- **Total Threats:** 35
- **Critical Severity:** 1
- **High Severity:** 13
- **Medium Severity:** 21

### Methodology
- **STRIDE** - Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege
- **DREAD** - Quantitative risk scoring (0-10 scale)
- **MITRE ATT&CK** - Enterprise ATT&CK + ATLAS for AI/ML threats

### Tool
- OWASP Threat Dragon v2.5.0

## Files

- **Complete-Threat-Model-Report.html** - Single comprehensive HTML report with embedded OWASP Threat Dragon PDF
- **threat-model.md** - Detailed threat model documentation
- **RAG System Threat Model.json** - OWASP Threat Dragon model file (importable)
- **OWASP Threat Dragon.pdf** - Visual threat model diagrams and report
- **rag-architecture-diagram.md** - System architecture diagram

## System Components

| Component | Type | Threats |
|-----------|------|---------|
| A1: End User | Actor | 4 |
| P1: Middleware | Process | 6 |
| P2: AI Search | Process | 3 |
| P3: Parser | Process | 3 |
| D1: Vector Store | Data Store | 3 |
| D2: Logs | Data Store | 2 |
| E1: LLM Service | External Service | 3 |
| E2: Source Docs | Data Store | 2 |
| Data Flows | 7 flows | 8 |

## Key Threats

### Critical
- **T17:** Prompt Injection Attack (DREAD: 8.2/10)

### High Priority
- T1: Credential Theft / Session Hijacking
- T6: Prompt Template Manipulation
- T14: Embedding Poisoning
- T17: Prompt Injection Attack
- T18: LLM Training Data Leakage
- T29: Malicious Document Upload

## Usage

### View the Report
Open `Complete-Threat-Model-Report.html` in your browser for the complete interactive report.

### Import into OWASP Threat Dragon
1. Install [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/)
2. Open the application
3. Import `RAG System Threat Model.json`
4. Edit and regenerate reports as needed

## Contributors

- **Owner:** Enterprise Security Team
- **Reviewer:** Bala Anbalagan
- **Contributors:** AI/ML Security Team, Application Security Team

## References

- [STRIDE Threat Modeling](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)
- [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/)
- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## License

This threat model is provided for educational and security assessment purposes.

---

**Date:** November 22, 2025  
**Version:** 1.0
