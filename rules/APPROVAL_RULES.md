# Approval Rules

External and live actions require explicit approval before execution.

## Requires Approval

- ✋ Sending emails or messages
- ✋ Publishing code to GitHub (push, merge, release)
- ✋ Changing CRM records (GHL, Salesforce, etc.)
- ✋ Processing payments or modifying billing
- ✋ Deleting files or data
- ✋ Modifying connected platforms (Stripe, social media, etc.)
- ✋ Making public announcements or publishing content
- ✋ Scheduling external workflows or integrations
- ✋ Creating client deliverables that will be sent

## Does NOT Require Approval

- ✓ Reading files and data
- ✓ Internal analysis and research
- ✓ Creating drafts and internal documents
- ✓ Running local scripts and testing
- ✓ Organizing files and workspace
- ✓ Planning and strategizing

## Approval Format

When you need approval, be explicit:

**Request:**
- What action you want to take
- Why it's necessary
- Exact details (email recipients, file names, git branch, etc.)
- Any risks or side effects

**Response:**
- Clear approval: "yes, do it" / "approved"
- Conditional approval: "approved, but change X"
- Rejection: "no, don't do that"

## If Rejected

- Stop immediately
- Do not retry or work around the rejection
- Ask for clarification if you need it
- Continue with non-blocked work

## If Approval Is Stale

If circumstances change or approval no longer applies, ask again.

Do not assume old approvals cover new actions.
