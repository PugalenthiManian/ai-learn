# Project Memo: MedSync AI
AI-Driven Clinical Documentation & Patient Safety Monitor
## Project Overview
**MedSync AI** is a healthcare-focused web application designed to reduce clinician burnout and prevent medical errors. It serves as an intelligent bridge between verbal patient consultations and Electronic Health Records (EHR).<br/><br/> 
**The Core Problem:** Doctors spend over 15 hours a week on clinical documentation. Manual entry often leads to "copy-paste errors" where outdated patient info is carried over, potentially leading to dangerous medication interactions.<br/><br/>
## Use Case & Workflow
The system streamlines Post-Visit Summarization and Safety Checks:
* **Transcription**: AI captures the verbal consultation (ambient listening).
* **Extraction**: Structured Output identifies new prescriptions and dosage changes.
* **Verification (RAG)**: The AI cross-references the new plan with the patient's historical records and the FDA Drug Database.
* **Human-in-the-Loop (HITL)**: The physician is presented with a "Safety Flags" dashboard. They must manually resolve any interaction warnings before the data is committed to the EHR.
## AI Features to be implemented
### Structured Outputs (Pydantic/Zod)
The AI converts natural conversation into an FHIR (Fast Healthcare Interoperability Resources) compliant JSON format. This ensures seamless integration with hospital systems like Epic or Cerner.
### Retrieval-Augmented Generation (RAG)
A vector database contains the patient’s entire multi-year medical history plus current clinical guidelines. When a doctor suggests a treatment, the RAG system retrieves relevant past allergic reactions or contraindications.
### Evaluation Frameworks
We use G-Eval with a "Medical Expert" prompt to rate AI summaries on Clinical Accuracy and Omission Rate (ensuring the AI didn't forget a critical symptom mentioned by the patient).
## Technical Approach
* **Models**: Whisper V3 for transcription; GPT-4o-med or Med-PaLM 2 for clinical reasoning.
* **Security**: HIPAA-compliant encryption; local vector storage using ChromaDB.
* **Observability**: HoneyHive to monitor for "hallucinated" medical terms or dosages.
## Example Prompts & Outputs
**System Prompt**: Analyze the transcript and extract all medications. Flag any that conflict with the retrieved patient history: [Sulfa Allergy]. Output in FHIR format.
```
{
"resourceType": "MedicationRequest",
"status": "active",
"medication": "Septra DS",
"safety_flag": "HIGH",
"warning_reason": "Patient has documented Sulfa allergy in 2019 records.",
"suggested_alternative": "Ciprofloxacin"
}
```
## Evaluation Startegy
**Medication Error Rate**: How many contraindications were missed by AI vs. identified by a pharmacist?<br/>
**NER Precision**: Accuracy of identifying specific medical entities (drugs, symptoms, dosages).
## Observability Plan
Using LangSmith to track the "Chain of Thought" for safety warnings.
* **Grounding Checks**: We will trace every "Safety Warning" back to a specific document in the RAG store to ensure the AI isn't hallucinating risks.
* **Feedback Loop**: Every time a doctor dismisses a safety flag, the "Reason for Dismissal" is logged to retune the Evaluation Framework.
