# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Launch list signup modal that collects first name, email, and optional business name from all CTAs during pre-launch
- Server-side `/api/waitlist` endpoint that adds signups to a MailerLite subscriber group with immediate opt-in
- `useWaitlistModal()` composable for managing launch list modal state
- Support for MailerLite configuration via `NUXT_MAILERLITE_API_KEY` and `NUXT_MAILERLITE_GROUP_ID` environment variables (server-only, never exposed to client)

### Removed
- Header announcement bar and the `NUXT_PUBLIC_LAUNCH_MONTH` setting; the site no longer states a launch date anywhere

### Fixed
- "Start your Fibermade shop" buttons open the app's signup page once "coming soon" is off; they linked to `#register`, which went nowhere

### Changed
- Copy on every page now matches what Fibermade does today. It adds the dye list, dyed-to-order bases, sweater discounts, shipping labels, shop filters and booth sales through the Square Point of Sale app, and removes claims the product doesn't support (catalog import from Square, store moods, show packing plans, wholesale stock reservation, data export)
- Terms and Privacy Policy now say a lapsed account is read-only for 90 days and then deleted
- Square Terminal price corrected to $299
- Home page pre-launch badge now reads "Coming soon" instead of a launch month
- All primary CTAs site-wide now open the launch list signup modal instead of linking elsewhere during pre-launch
- Site deployment model now requires server runtime to support the `/api/waitlist` route (no longer static-only)
- Privacy Policy now discloses that website import runs during onboarding are recorded against your account and deleted with it, and that anonymized trend data derived from imports (containing no identifiers or site content) is kept after account deletion
- Privacy Policy now names Anthropic as a service provider that receives public page content from your website during import, and updates the access and retention sections to match

[Unreleased]: https://github.com/joshevensen/fibermade.app/compare/HEAD...HEAD
