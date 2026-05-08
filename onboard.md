---
description: Onboard a new client after a sales call — pull Fathom transcript, generate signed contract PDF, draft personalized email with attachment, save to Gmail
---

# Client Onboarding Workflow

**Trigger:** User says `/onboard [person name]` or `"onboard [name], payment link: [url]"`

## Steps

1. **Find the Fathom meeting**
   ```bash
   node onboarding/onboard-client.mjs find "Person Name"
   ```
   Returns: meeting title, `recording_id`, invitee email, date.
   If not found, try the recording ID directly from Fathom.

2. **Pull the full transcript**
   ```bash
   node onboarding/onboard-client.mjs transcript <recording_id>
   ```
   Saves to `transcripts/onboarding_transcript.json`.

3. **Read and analyze the transcript**
   - Extract: package/price agreed, pilot duration, appointment target, ICP description, any promises made
   - Note their first name, company name, and email (from the Fathom `invitees` output)

4. **Generate the signed contract PDF**
   ```bash
   node onboarding/onboard-client.mjs contract \
     "Client Name" "Company Name" "$500" "1 week" 21 \
     "Heads of TA, VPs of HR, and CHROs" \
     "$3,000 for 120 appointments over 60 business days"
   ```
   - Fills `onboarding/contract-template.html` with client-specific data
   - Embeds `signature.png` as base64 in the XLLR Media signature block
   - Renders to PDF using Chrome headless (no extra dependencies)
   - Saves to `contracts/contract_<ClientName>.pdf`
   - Open with `open "contracts/contract_<ClientName>.pdf"` to verify

5. **Save the Gmail draft** (with contract attached)
   ```bash
   node onboarding/onboard-client.mjs draft \
     "client@email.com" "Client Name" \
     "contracts/contract_Client_Name.pdf" \
     "https://dashboard.skydo.com/pay/xxx"
   ```
   - Builds multipart MIME with inline signature image in email body
   - Attaches the signed contract PDF
   - Saves to Gmail Drafts (NOT sent automatically)
   - User reviews and sends manually from Gmail

   **Or use the one-shot pipeline:**
   ```bash
   node onboarding/onboard-client.mjs onboard \
     "Client Name" "Company" "email@co.com" "https://pay.link" \
     "$500" "1 week" 21 \
     "ICP description" "Full package description"
   ```
   Steps 4 and 5 combined — generates contract + saves draft in one command.

6. **Verify the draft**
   - Open Gmail → Drafts
   - Confirm: correct recipient, PDF attached, signature visible in email, all 3 steps (form, contract, payment) present
   - User sends manually

## Static Links & Paths
- **Onboarding Form:** https://forms.gle/RfV5WCRbthhxzHL48
- **From Address:** sam1@xllrmedia.com (Gmail OAuth)
- **Contract Template:** `onboarding/contract-template.html`
- **Signature File:** `signature.png` (root of project)
- **Token File:** `google-integration/google_token.json`

## Important Notes
- The payment link changes every deal — user always provides it
- Always show/open the PDF before saving the draft — let the user verify
- Never auto-send the email — only save to Gmail Drafts
- ICP and full package description are optional args; defaults are used if omitted
- If you need to re-authorize Gmail (e.g. auth expired): `node google-integration/google-auth-setup.mjs`
