# MASAR AI | Scholarship Intelligence Platform

MASAR AI is a bilingual Streamlit prototype for exploring a scholarship catalog, reviewing eligibility evidence, comparing opportunities and organizing a student's preparation journey.

> **Trust notice:** The bundled catalog contains 20 synthetic demo records. They are not verified scholarship opportunities. The app does not submit applications, verify admission outcomes, or connect to a live scholarship provider.

## Capabilities

- Arabic and English interface with RTL/LTR-oriented styling.
- Distinctive responsive visual system: deep aubergine, violet and emerald/mint accents, refined surfaces and contemporary typography.
- Six-step academic profile wizard with profile validation; completing the final save redirects directly to the personalized scholarship matches page.
- Reliable dashboard shortcuts and scholarship-detail navigation in Arabic and English.
- Scholarship search with literal text matching and filters for country, study level, major, funding and deadline state.
- Eligibility-first rule engine with transparent passed, failed and missing checks.
- TF-IDF/cosine similarity as a secondary ranking signal only; it is not an admission probability.
- Arabic/English major aliases and safer phrase-boundary matching.
- GPA-scale checks without automatic conversion between grading systems.
- Test-specific score input limits for IELTS, TOEFL and Duolingo without cross-test conversion.
- Scholarship detail pages with source, update and verification metadata.
- Verified HTTPS-only official-link display gate; demo, unverified, HTTP and example.org links are blocked.
- Saved scholarships, comparison of up to four records, and CSV export for results and comparisons.
- Six-station student journey with working action buttons linked to the profile, discovery, comparison, scholarship details, document checklist and application-tracking controls. Profile completion and selected activities update progress automatically; unverifiable preparation tasks remain user-confirmed checkboxes.
- Bilingual local MASAR assistant with no API key, external model, or network call. It retrieves answers from a platform knowledge base, uses the current in-session profile and matching results, looks up scholarship records, and follows recent conversation context for common follow-ups. Guided starter prompts and contextual follow-up buttons help users continue without guessing what to ask.
- User-controlled JSON workspace backup and validated restore with payload size limits and allow-listed fields.
- Catalog validation/audit utility and a blank catalog schema template.

## Honest product boundaries

- The assistant is a local retrieval-and-rules component, not a large language model. It can answer supported questions about MASAR features and the current catalog, but it does not generate unrestricted answers about arbitrary topics. Unrelated questions are declined; MASAR-related features that are not implemented or documented are identified as unsupported rather than guessed.
- All bundled scholarship records are synthetic demo content.
- There is no login, authentication, persistent database, per-user cloud storage, or account deletion feature.
- Profile, favorites, comparison choices, assistant chat and journey progress remain in Streamlit session state and may be lost when the session resets. Export a workspace backup if you need to keep it.
- Do not enter passport numbers, government IDs, financial information, passwords or sensitive documents.
- Application tracking statuses are user-entered. MASAR does not submit applications or verify decisions.
- The SVG road is a visual overview; each station has a working Streamlit action button. Document/application detail stations include a return-to-journey action. Journey progress remains in the active Streamlit session unless exported as a workspace backup.

## Requirements

- Python 3.10 or newer
- Packages listed in `requirements.txt`

## Local MASAR assistant

The assistant runs inside the application process. It uses the existing `scikit-learn` dependency for bilingual character-level TF-IDF retrieval and reads the current session profile, match results, saved items, comparison selections, journey progress, and bundled scholarship catalog. It does not call Gemini, Groq, Ollama, or any other external service. No API key or model download is required.

Its scope is intentionally limited to questions about the MASAR prototype: navigation, profile fields, matching logic, eligibility statuses, catalog records, documents, deadlines, funding fields, saved scholarships, comparison, journey tracking, and workspace backup. It must not present the synthetic demo catalog as verified real opportunities.

To improve coverage, add alternative phrasings and reviewed answers to the bilingual knowledge base in `local_assistant.py`. Add tests for every new intent in `tests/test_local_assistant.py`.

## Run locally on Windows

Option A — automatic launcher:

```bat
run_masar.bat
```

Option B — manual setup:

```powershell
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run MASAR.py
```

Open the local URL printed by Streamlit (normally `http://localhost:8501`).

## Run tests

```powershell
python -m pytest -q
```

Run `python -m pytest -q` to verify the local assistant, catalog, validation, matching, and workspace tests.

## Audit the scholarship catalog

```powershell
python scripts/validate_catalog.py
```

Audit another CSV:

```powershell
python scripts/validate_catalog.py path/to/catalog.csv
```

Strict mode returns a non-zero exit code when any record lacks an explicitly verified HTTPS application link:

```powershell
python scripts/validate_catalog.py path/to/catalog.csv --strict
```

Use `data/scholarship_catalog_template.csv` as the column template. Follow `docs/DATA_GOVERNANCE.md`; never set `verification_status=Verified` unless a human has checked the named official source and recorded the review date.

## Streamlit Community Cloud demo deployment

1. Push the project contents to a GitHub repository.
2. Create an app in Streamlit Community Cloud from that repository.
3. Set the main file to `MASAR.py`.
4. Confirm `requirements.txt` is in the repository root.
5. Deploy and verify the app manually after deployment.

This is a **demo deployment path only**. Streamlit Community Cloud should not be used with this release to collect sensitive student records or claim durable private per-user storage.

## Project structure

```text
MASAR_AI_Premium/
├── MASAR.py
├── ai_engine.py
├── local_assistant.py
├── data_manager.py
├── matching_engine.py
├── workspace.py
├── validation.py
├── trust.py
├── requirements.txt
├── run_masar.bat
├── README.md
├── QA_REPORT.md
├── SECURITY.md
├── docs/
│   ├── DATA_GOVERNANCE.md
├── data/
│   ├── masar_scholarships_demo.csv
│   └── scholarship_catalog_template.csv
├── scripts/
│   └── validate_catalog.py
└── tests/
```

## Before real production use

Read `SECURITY.md` and `docs/DATA_GOVERNANCE.md`. A live multi-user service needs a real authentication provider, managed per-user database and access policies, consent/retention/deletion workflows, verified scholarship sources, operational monitoring, backups and security review. Those capabilities are not implemented in this release and must not be claimed as complete.


