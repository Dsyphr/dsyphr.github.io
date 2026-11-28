# Placeholders to fill before publishing

This draft deliberately contains placeholders so the legal pages are not
published with invented details. Replace every token below, then run
`grep -RIn --include='*.html' '\[\[' .` and confirm it returns nothing.

| Placeholder | What to enter | Used in |
|---|---|---|
| `[[LEGAL_ENTITY]]` | The person or registered company that operates Dsyphr (for example, `Dsyphr` or a registered company name). | Privacy, Terms, Support |
| `[[COUNTRY]]` | The operator's country / jurisdiction (for example, `India`). | Privacy, Terms, Support |
| `[[CONTACT_EMAIL]]` | A working privacy/support mailbox (for example, `privacy@dsyphr.example`). It must be monitored; it is used for privacy requests, account deletion, abuse and security reports. | Privacy, Terms, Support, Delete account |

Before merging, also confirm:

- [ ] The operator details match the Google Play developer listing.
- [ ] `[[CONTACT_EMAIL]]` receives mail and you are willing to publish it.
- [ ] The effective date is still accurate (currently **28 November 2026**).
- [ ] The account-deletion page matches the shipped app build (Settings → Delete account).
- [ ] The Data Safety answers in the Play Console match `docs/play-data-safety.md` in the app repository.
- [ ] The privacy policy URL is added to the Play Console listing.

The `Placeholder check` GitHub Actions workflow fails while any `[[...]]`
token remains in an HTML file. That failure is intentional; delete the workflow
after the tokens are filled if you prefer manual checks.
