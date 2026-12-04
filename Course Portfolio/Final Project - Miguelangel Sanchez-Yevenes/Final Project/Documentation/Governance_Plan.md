# Iris Dataset — Governance Plan
Version 1.1 (documentation update) | December 2, 2026

## 1. Project and responsibilities
The project prepares historical flower measurements for education and basic analysis. It does not collect personal information or make decisions about people. The project was an individual assignment. Roles below are assigned to positions for this individual project.

| Role | Assigned person | Decision rights |
| Dataset owner and curator | Student author (Miguelangel Sanchez-Yevenes) | Approves scope, releases, corrections, and withdrawals. |
| Data quality lead | Same student author | Runs validation and can stop release when a required check fails. |
| License steward | Same student author | Checks attribution and can block sharing if license terms are unclear. |
| Independent reviewer | Course instructor or assigned peer (Professor: Anna Devarakonda) | May review evidence and request corrections before submission. |

One student holds several roles because this is an individual project. This limits independent oversight. The instructor or peer is not assumed to have approved the work.

## 2. Regulatory mapping
| Module 12 category | Application to this project |
| Sector-specific laws | No health, financial, or student records are in the flower dataset. Course submission records are separate. |
| State comprehensive privacy laws | Texas and other state personal-data rules are not expected to apply to the flower measurements because no people are identified. |
| International frameworks | No identifiable people or information about where people live are included. Personal-data rules are not expected to apply to these records. |
| AI-specific regulation | No automated decisions about people or deployed AI system are planned. A new use would need a fresh review. |
| Copyright and licensing (additional) | UCI lists CC BY 4.0. Keep attribution, license link, and notice of changes when sharing. |

The data is general scientific data. It contains no human subjects or minors. This is a scope assessment, not legal advice. Refer uncertain legal questions to a qualified reviewer. Course academic integrity and AI disclosure rules also apply.

## 3. Policies and security
The source and approved release should be read-only for other users. Only the curator may edit the working files. Keep a backup and use password-protected storage with encryption where available. Use secure transfer when sharing files. Record edits, releases, recipients when known, and incidents in a dated log. The public flower data does not need de-identification, differential privacy, federated processing, or synthetic substitution. Do not add personal data. Keep the approved portfolio version while it remains useful. Review it annually and remove obsolete working copies after the course unless required for an audit. These are proposed project policies, not evidence of controls already implemented.

## 4. Audit checkpoints across the lifecycle
| Stage | Evidence required | Decision |
| Appraise | Five checks, purpose, scope, license | Curator stops if rights or purpose are unclear. |
| Ingest | Source CSV, source version and sensitivity classification | Curator checks permission and source integrity. |
| Process | Notebook, row mapping, counts and exception log | Quality lead blocks failed checks or unresolved serious issues. |
| Preserve | Original copy, versioned output and backup | Curator checks that files can be restored and read. |
| Access | Data sheet, attribution, manual review and access rules | Owner approves release only after checks pass. |
| Reuse | Known recipients, issues and intended use | Owner reviews misuse reports and requests for new uses. |
| End of life | Retention decision and withdrawal record | Owner archives or removes obsolete versions. |

## 5. Incident response — first hour
1. **Contain (0–15 minutes):** Stop sharing the affected file. Disable any affected share link and preserve a copy of the evidence.
2. **Assess (15–30 minutes):** Identify the version, affected rows, recipients and possible impact. Check whether any unexpected personal data is involved.
3. **Notify (30–45 minutes):** Tell the instructor and known affected users. Escalate legal or privacy questions to a qualified person. Follow applicable reporting deadlines if required.
4. **Record (throughout the first hour):** Write down discovery time, actions, decisions and notifications as they happen.
5. **Recover (after containment):** Correct the issue, rerun the notebook and review the counts. Release a new version only after checks pass. Tell affected users what changed.

## 6. Gaps and exclusions
The original specimen identities and exact collection methods were not confirmed. Identical measurements cannot be proven to be duplicate flowers. Independent physical verification was not possible. Manual student review and reviewer assignment remain pending. A named independent reviewer and student contact are still needed. Advanced model training, new collection, synthetic data, image recognition, and production deployment are excluded. Any future use outside this scope needs a new review.
