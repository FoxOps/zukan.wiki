## Interface language and theme

The web header and Settings offer English, French, German and Spanish. The signed-in language is stored on the account and influences localized card display. The login page can initially follow browser language. Missing translations fall back to English.

The light/dark theme is a browser preference. Card language, interface language and Android OCR script are separate settings.

## Catalog visibility

Choose which games and regional markets appear in the catalog. All selected corresponds to an unrestricted preference, so newly installed games can appear later. Hiding a game does not delete its catalog or your inventory and does not stop its worker jobs.

## Price sources

Keep at least one source enabled. When more than one is selected, choose the main source. These preferences are server account settings and are also used by Android. [Prices and valuation](Prices-and-valuation) explains fallback and currency behavior.

## Local accounts

Settings allows a local account to change or remove its email address, with the current password required when one exists. The new password must contain 8–256 characters; the form shows the minimum of eight. The password-change endpoint ends prior sessions and renews the current browser session when appropriate.

There is no user-facing password-reset-by-email workflow documented in this revision. Contact the administrator for local account recovery. An email address does not turn a local account into an SSO account.

## SSO accounts

Zukan does not edit the SSO account's password or email. **Edit my profile** opens the identity provider's configured account page in a new tab. If the provider has no configured or recognized account URL, the button can be absent.

The email is synchronized again at SSO login. Identity provider account pages and any custom flows are deployment-specific and are not part of the generic Zukan UI. A profile change at the provider may require another sign-in before Zukan displays it.

Local and SSO identities are separate even if their email addresses match. To keep the same collection on web and Android, both must resolve to the same provider issuer and subject.

## Sign out

Use the account menu to sign out of the web session. The application can return to the provider's logout flow when supported. Signing out of Zukan and signing out of every application at an identity provider are different operations and depend on provider behavior.

## Implementation references

- [`web/src/pages/Settings.tsx`](https://github.com/FoxOps/zukan/blob/03eaecbc6228ab75cdd8aa60dbea44a9c45644d2/web/src/pages/Settings.tsx)
- [`web/src/i18n/index.ts`](https://github.com/FoxOps/zukan/blob/03eaecbc6228ab75cdd8aa60dbea44a9c45644d2/web/src/i18n/index.ts)
- [`backend/app/api/auth.py`](https://github.com/FoxOps/zukan/blob/03eaecbc6228ab75cdd8aa60dbea44a9c45644d2/backend/app/api/auth.py)
