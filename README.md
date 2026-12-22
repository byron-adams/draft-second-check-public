# draft-second-check

A second check of repeat drafts (data-broker opt-out letters, lead outreach) before you review them.
It runs fixed text checks, then asks a local LM Studio model running locally (http://localhost:1234) to review the draft against a checklist.
It returns PASS, FLAG, or UNVERIFIED with reasons. It never sends email and never approves sending: a human still reviews and presses Send.

## Setup

- Python 3 standard library only; no packages to install.
- LM Studio running locally with its server on port 1234 (`lms server status`). The model loads on the first request.
- Model choice: uses `google/gemma-4-e4b` when available. You can optionally customize `BLOCKED_FAMILIES` in `draft_second_check.py` to filter out model families you prefer not to run.
- No secrets, tokens, or keys are used or stored. Keep real drafts and source files out of this repo; `.gitignore` excludes `drafts/` and `out/`.

## Usage

    # Broker opt-out letter: compare with the approved template; only the broker name may change
    python3 draft_second_check.py --draft drafts/letter.txt --checklist checklists/broker-opt-out.json \
        --template samples/broker-template.txt --source samples/broker-template.txt --expect-name "ExamplePeopleSearch"

    # Lead outreach: compare facts with the approved source facts
    python3 draft_second_check.py --draft drafts/lead.txt --checklist checklists/lead-outreach.json \
        --source samples/lead-source.txt

    # Fixed checks only (no model)
    python3 draft_second_check.py --draft drafts/lead.txt --checklist checklists/lead-outreach.json --no-model

Exit codes: 0 PASS, 1 FLAG, 2 UNVERIFIED (LM Studio down, model missing, or answer unreadable), 3 bad input.

## What it checks

Fixed checks (no model): typed sign-off or typed name at the end, unfilled placeholders, sensitive data patterns (SSN, card/account numbers, date of birth, driver's license, phone numbers not on the checklist's allowed list), indemnity/guarantee/commitment wording, banned phrases from the checklist, dollar or percent figures that are not in the source, body or subject differing from the approved template, and a greeting that names a different recipient.

Model checks: the checklist's `model_checks` list (facts match source, no sensitive data, tone, recipient name, no indemnity or legal commitments, no typed sign-off, disclosure rules).

If LM Studio cannot be reached, the verdict is UNVERIFIED, never PASS.

## Tests run (Dec 15, 2026)

Fictional sample drafts in `samples/`, tested locally with `google/gemma-4-e4b`:

| Sample | Expected | Result |
|---|---|---|
| broker-good | PASS | PASS |
| broker-bad (indemnity line, wrong greeting name, typed sign-off) | FLAG | FLAG, both fixed checks and model |
| lead-good | PASS | PASS |
| lead-bad ("guaranteed", "exclusive offer", $1,200, typed sign-off) | FLAG | FLAG, both fixed checks and model |
| LM Studio unreachable (wrong port) | UNVERIFIED | UNVERIFIED, exit 2 |

Known limits: the first run with max_tokens 900 returned cut-off JSON because the model spends tokens on reasoning; max_tokens is now 4000. The model once called a typed sign-off "correctly formatted", so the fixed sign-off check is the reliable one. Small-model judgments on tone are advisory.

## Configuration

Copy `.env.example` to `.env` (or export environment variables) to set `LMSTUDIO_URL` and optional `SENDER_NAME_PATTERN`.

## License

Licensed under the [MIT License](LICENSE).
