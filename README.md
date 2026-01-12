# Clinical RAG Test Documents

A synthetic dataset of ~1,230 clinical documents designed to test RAG (Retrieval-Augmented Generation) systems for healthcare applications.

## Purpose

This repository contains mock clinical documentation representing what a hospital might upload to a clinical knowledge system. It's designed to challenge RAG retrieval with:

- **Semantic overlap** - Multiple documents about the same topic from different angles
- **Hierarchical relationships** - Parent/child document structures
- **Cross-references** - Documents linking to related content
- **Role-based variance** - Same clinical topic written for different professions
- **Realistic clinical content** - Guidelines, protocols, drug information

## Dataset Overview

| Category | Count | Description |
|----------|-------|-------------|
| `drug-information/` | 460 | Drug monographs with indications, dosing, interactions |
| `clinical-guidelines/` | 252 | Condition-specific management guidance |
| `nursing-protocols/` | 149 | Nursing procedures and care protocols |
| `lab-references/` | 145 | Laboratory reference ranges and interpretation |
| `specialty-guidelines/` | 50 | Specialty-specific pathways (cardio, neuro, etc.) |
| `emergency-protocols/` | 45 | Time-critical emergency management |
| `clinical-procedures/` | 45 | Procedural guides (LP, chest tube, etc.) |
| `patient-safety/` | 30 | Safety protocols and checklists |
| `infection-control/` | 30 | Infection prevention guidelines |
| `role-specific/` | 9 | Profession-specific guides (OT, PT, SW, pharmacy) |
| `bundles/` | 7 | Care bundles (sepsis, trauma, deteriorating patient) |
| `forms-checklists/` | 3 | Clinical screening tools |
| `hospital-policies/` | 2 | Master navigation documents |
| `department-specific/` | 1 | Department protocols (ICU) |
| `quick-references/` | 1 | Bedside quick reference cards |
| `orientation/` | 1 | Intern orientation manual |

**Total: ~1,230 documents**

## Key Features for RAG Testing

### 1. Parent-Child Hierarchies

The sepsis bundle demonstrates document hierarchy:

```
bundles/sepsis/
├── sepsis-master.md              # Parent document
├── sepsis-nursing-protocol.md    # Child - nursing specific
├── sepsis-medical-protocol.md    # Child - medical officer specific
├── sepsis-antibiotic-selection.md # Child - antibiotic guidance
```

Each child references the parent: `**Parent Document**: Sepsis Master Protocol (SVMH-SEP-001)`

### 2. Intentional Content Overlap

To test retrieval precision:

- **Drug in multiple contexts**: Gentamicin appears in:
  - `drug-information/gentamicin-detailed.md` (full monograph)
  - `bundles/sepsis/sepsis-antibiotic-selection.md` (as treatment option)
  - `role-specific/pharmacists/clinical-review.md` (TDM guidance)

- **Same condition, different audiences**:
  - `bundles/sepsis/sepsis-master.md` (overview)
  - `bundles/sepsis/sepsis-nursing-protocol.md` (nursing actions)
  - `bundles/sepsis/sepsis-medical-protocol.md` (prescribing)
  - `role-specific/interns-residents/common-calls.md` (intern perspective)

### 3. Cross-References

Documents contain explicit cross-references:
```markdown
→ See: `/bundles/sepsis/sepsis-master.md`
→ Drug: `/drug-information/gentamicin.md`
→ Related: `/nursing-protocols/blood-culture-collection.md`
```

### 4. Role-Based Content

Same clinical knowledge written for different professions:

| Role | Example Documents |
|------|------------------|
| Medical Officers | `sepsis-medical-protocol.md`, `prescribing-guide.md` |
| Nursing | `sepsis-nursing-protocol.md`, `escalation-pathways.md` |
| Interns/Residents | `common-calls.md`, `intern-orientation.md` |
| Pharmacists | `clinical-review.md`, `antimicrobial-stewardship.md` |
| Physiotherapy | `physiotherapy-protocols.md` |
| Occupational Therapy | `ot-assessment-guide.md` |
| Social Work | `social-work-guide.md` |
| Dietetics | `dietetics-guide.md` |
| Speech Pathology | `speech-pathology-guide.md` |

### 5. Hospital Context

Documents are written as if from "St. Vincent's Metropolitan Hospital":
- Consistent document IDs (e.g., `SVMH-SEP-001`)
- Extension numbers and contacts
- Department references
- Navigation guide (`hospital-policies/where-to-find.md`)

## Test Scenarios

### Retrieval Precision Tests

| Query | Expected Behavior |
|-------|------------------|
| "gentamicin dosing" | Primary: drug monograph. Should not return sepsis protocol as primary. |
| "sepsis antibiotics" | Primary: sepsis-antibiotic-selection.md, not individual drug monographs |
| "nurse sepsis management" | Should prefer nursing protocol over medical protocol |
| "intern fever management" | Should return common-calls.md over detailed sepsis bundle |

### Hierarchical Understanding

| Query | Expected Behavior |
|-------|------------------|
| "sepsis overview" | Return master document, potentially with children |
| "sepsis Hour-1 bundle" | Could return master or nursing/medical protocol |

### Cross-Reference Following

| Query | Expected Behavior |
|-------|------------------|
| "blood cultures in sepsis" | May need sepsis doc + blood culture collection protocol |

## File Format

All documents are **Markdown** (`.md`) with consistent structure:

```markdown
# Document Title

## Section
Content with clinical detail...

### Subsection
More specific content...

## Related Documents
- Link to related doc 1
- Link to related doc 2

---
Document ID: SVMH-XXX-001
Version: X.X
```

## Usage

```bash
# Clone the repository
git clone https://github.com/[org]/clinical-rag-documents.git

# Documents are plain markdown - ready for embedding
find . -name "*.md" | wc -l  # Count documents
```

## Disclaimer

**This is synthetic/mock data for testing purposes only.**

- Not for clinical use
- Not medical advice
- Content is illustrative, not evidence-based clinical guidance
- Drug doses and recommendations may be inaccurate

## License

MIT License - free to use for testing and development.
