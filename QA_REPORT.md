# MASAR AI — Quality Assurance Report

**Release:** 2.5.1 — Assistant QA and conversational UX  
**QA date:** 2026-12-01  
**Automated test command:** `PYTHONPATH=. pytest -q`  
**Automated test result:** `72 passed`

## Current release checks

| Check | Result | Evidence |
|---|---|---|
| Python syntax compilation | PASS | All application and test modules compile successfully |
| Automated test suite | PASS | 72 tests passed (`PYTHONPATH=. pytest -q`) |
| Arabic and English assistant retrieval | PASS | Bilingual FAQ retrieval and user-language detection are covered by tests |
| Platform-only scope | PASS | Unrelated questions are declined even when the user mentions MASAR; unsupported MASAR features receive a distinct non-guessing response |
| Session-aware answers | PASS | Tests cover profile gaps, matching results, saved items, named scholarship details, and contextual follow-ups |
| Scholarship catalog retrieval | PASS | Search is grounded in actual catalog rows, applies requested filters together, and avoids cross-country subject/title collisions |
| Bundled catalog audit | PASS WITH DEMO LIMITS | 20 schema-valid records; all are marked `Demo`; 0 verified HTTPS application links |
| External AI/API dependency | NONE | No Gemini, Groq, Ollama, API key, remote model, or network call is used by `local_assistant.py` |
| Guided chat UX | PASS BY STATIC REVIEW | Starter prompts and contextual follow-up buttons are wired into the Streamlit chat flow; live browser interaction is pending |
| Streamlit browser launch | NOT RUN | Streamlit is not installed in this build environment |
| Live hosting / mobile browser test | NOT RUN | Requires deployment and a real browser/device smoke test |

## Assistant behavior

The assistant runs inside the MASAR application process. It uses the existing `scikit-learn` dependency for character-level TF-IDF retrieval over reviewed Arabic and English knowledge-base questions, plus deterministic rules for reading the active session and scholarship catalog. It does not generate unrestricted text like a general-purpose language model.

The assistant is intentionally limited to MASAR topics: platform navigation, the academic profile, catalog discovery, scholarship-record details, matching and eligibility statuses, saved records, comparison, journey progress, and workspace backup/restore. Queries unrelated to the platform receive a clear scope message, even if they mention the product name. A question about an unimplemented MASAR feature receives a separate “not documented in this prototype” response instead of being mislabeled as an external question.

The assistant does not call any external AI provider and does not need secrets or API configuration. Its answers must remain grounded in reviewed knowledge-base entries and in the data actually present in the current session/catalog.

## Prototype limitations

- The bundled scholarship catalog contains 20 synthetic demonstration records. They are not verified opportunities and must not be used to make real application decisions.
- The assistant is a retrieval-and-rules system, not an unrestricted generative model. New intents should be added through reviewed knowledge-base examples and tests.
- No login, authentication, persistent per-user database, account deletion workflow, or multi-user data isolation layer is implemented.
- Profile data, saved scholarships, comparison selections, assistant chat, and journey progress live in Streamlit session state and may be lost when a session resets. The user can export a JSON workspace backup.
- MASAR does not submit applications or independently verify admission outcomes or scholarship deadlines.
- The chat page now displays guided starter prompts on first use and context-aware follow-up buttons after each answer. The button behavior is wired in code but has not yet been verified in a live browser.
- Interactive visual/browser, accessibility, and mobile-device testing still need to be completed after deployment.

## Release recommendation

Suitable for a clearly labeled hackathon prototype/demo after a local or hosted browser smoke test. Not approved for collecting sensitive student records or operating as a production scholarship service.
