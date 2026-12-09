# MediFlow UAE — Full-stack starter (web + mobile PWA)

This is a working local starter for a multi-stakeholder healthcare coordination prototype.

## Proposal-grounded scope
The presentation text explicitly states the vision: **Less paperwork. Less uncertainty. More time for care.** It seeks a government innovation review and feasibility discussion with:
- one public healthcare provider
- relevant payer stakeholders
- approved transport partners

The role workspaces in this starter demonstrate those stakeholders plus patient and pilot-operations views. Additional workflow detail is a prototype design assumption to validate with the stakeholders; it is not claimed as a specification from the presentation.

## Run locally
Requires Python 3.10+.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```
Open http://127.0.0.1:8000

## Enable live AI responses
1. Copy `.env.example` to `.env`.
2. Add your OpenAI API key.
3. Keep the key on the server only; never put it in browser JavaScript.
4. Restart the server.

The backend uses the OpenAI Responses API. If no key is configured, role-specific demo fallback responses are used. The default model is configurable using `OPENAI_MODEL`. See the official [Responses API documentation](https://developers.openai.com/api/docs/guides/migrate-to-responses).

## Mobile
The interface is responsive and includes a basic PWA manifest and service worker. On a supported mobile browser, use **Add to Home Screen** / **Install app**. This is not a native App Store / Play Store app.

## Included
- Patient, hospital, payer, transport/pharmacy and government/pilot operations workspaces
- Role-specific AI assistant endpoints
- OpenAI Responses API integration (optional; API key required)
- Demo workflow actions for authorisation, transport, check-in and pharmacy status
- Local synthetic in-memory data
- Responsive desktop and mobile navigation

## Not included / production blockers
- No live hospital, insurer, pharmacy, transport, government, UAE Pass, EHR or FHIR integrations
- No production database, identity provider, audit-grade event store, consent service or encryption/key management
- No real patient/insurance/clinical data should be entered
- Demo approval is not a payer decision; AI cannot make clinical, coverage or dispatch decisions
- The prototype's in-memory data resets when the server restarts

## Before a real UAE pilot
Agree the exact scope with the public provider, payer stakeholders and approved transport partners. Conduct legal, privacy, security, clinical safety, data residency, interoperability and procurement reviews. Define identity, consent, access control, audit, retention, incident response and integration requirements with the relevant authorities and participating organisations.
