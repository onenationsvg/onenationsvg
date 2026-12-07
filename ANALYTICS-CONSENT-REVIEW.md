# Analytics consent implementation — review checklist

This change adds one optional-analytics choice across all public HTML pages.

## Behaviour
- Google Analytics, Microsoft Clarity and the Metricool website tracker do not load until a visitor accepts optional analytics.
- Rejecting stores the choice for up to 180 days and prevents those scripts from loading on subsequent page views.
- A persistent “Privacy choices” control in each page footer lets visitors reopen the banner and withdraw consent.
- Google Consent Mode keeps advertising storage, ad user data and ad personalization denied. Only analytics storage is granted after acceptance.
- Clarity receives the Consent V2 signal before its tag is loaded. Balanced masking remains enabled.
- Global Privacy Control and Do Not Track signals suppress optional analytics.
- The saved preference is stored in localStorage; it is not an analytics cookie.

## Required Clarity dashboard check before merge
1. Open the One Nation SVG project in Microsoft Clarity.
2. Go to Settings → Setup → Advanced settings.
3. Turn the Cookies setting OFF so Clarity waits for consent before setting cookies, as described in Microsoft's Consent Mode instructions.
4. Keep Masking mode set to Balanced.
5. Do not enable advertising integrations.

## Manual test plan after deployment
1. Clear site data or use a fresh private browser session. Confirm the banner appears and no requests are made to Google Analytics, Clarity or Metricool before a choice.
2. Choose Reject optional analytics. Navigate to two pages and confirm those three tracker scripts are not loaded.
3. Reopen Privacy choices from the footer, choose Accept optional analytics, and confirm all three trackers load.
4. Confirm Clarity receives Consent V2 with analytics granted and ad storage denied.
5. Reopen Privacy choices and reject. Confirm the page reloads and optional trackers do not load on the next page.
6. Repeat with Global Privacy Control or Do Not Track enabled; optional analytics should remain disabled.
7. Check mobile layout, keyboard focus and Privacy Policy links.

This checklist is an implementation review, not a legal-compliance certification. The policy wording should be reviewed against the business's actual data practices before merging.
