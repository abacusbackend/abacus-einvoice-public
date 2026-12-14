# Abacus E-Invoicing Customer Portal — Public Information

This repository contains the public-facing service information and policy pages for the Abacus E-Invoicing Customer Portal.

## Public pages
- [Portal information](index.html)
- [Privacy Policy](privacy-policy.html)
- [Terms of Use](terms-of-service.html)

The Portal supports business customer onboarding and administration related to electronic invoicing. It may process company, tax, registration, business-contact and supporting-document information.

Portal submission records and uploaded files are currently stored through Supabase services with access restrictions. Google Drive archiving is planned but is **not currently enabled**. The public policy must be updated before any Drive integration begins processing customer data.

## Google OAuth and API disclosures

No claim is made that Google Drive access is active, that a Google OAuth token is held, or that customer files are currently transferred to Google. Before enabling Google Drive OAuth, the implementation and consent-screen disclosures must match the actual scopes and behavior. Use the narrowest practical scopes; explain data access, use, storage, sharing and deletion; validate OAuth state and redirect handling; protect tokens server-side; and provide a revocation path.

These pages are operational disclosures, not legal advice or a guarantee of regulatory compliance. Confirm the formal legal entity name, official privacy contact, retention schedule, applicable jurisdictions and deployed technical configuration before relying on the pages as final legal notices or submitting an OAuth verification request.
