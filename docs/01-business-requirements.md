# Business Requirements
## Clinical Trial Patient Eligibility Assistant

### 1. Business Problem
Clinical research coordinators manually review patient information
against clinical trial inclusion and exclusion criteria. This process
can be time-consuming and may result in inconsistent assessments.

### 2. Proposed Solution
Build an AI-assisted application that evaluates synthetic patient
records against a clinical trial protocol and presents a structured,
evidence-based preliminary assessment.

### 3. Business Objectives
- Reduce manual effort involved in preliminary eligibility reviews.
- Improve consistency of criterion-level assessments.
- Make missing patient information visible.
- Provide traceability between protocol criteria and assessment evidence.
- Retain human control over final eligibility decisions.

### 4. Initial Scope
- One clinical trial protocol.
- Synthetic patient records only.
- Inclusion and exclusion criteria assessment.
- Criterion-level results: Met, Not Met, Insufficient Information.
- Supporting evidence and missing information.
- Human review of the preliminary assessment.

### 5. Out of Scope
- Real patient data.
- Autonomous patient enrolment decisions.
- Integration with production EHR or clinical trial management systems.
- Multiple trial protocols in the initial version.

### 6. Key Stakeholders
- Clinical Research Coordinator
- Clinical Operations Manager
- Clinical Data Manager
- Application Product Owner
- Engineering and AI Teams

### 7. Initial Risks
- Ambiguous or incomplete protocol criteria.
- Missing patient information.
- Incorrect interpretation by the AI model.
- Unsupported conclusions or fabricated evidence.
- Data privacy and security risks.

### 8. Key Principle
The application provides decision support only. A qualified human
reviewer must validate the evidence and make the final decision.

### 9. Open Questions
- What protocol document formats should be supported?
- What patient data fields are required?
- How should conflicting or missing information be handled?
- What level of evidence is required for each assessment?
- How will assessment accuracy be evaluated?
