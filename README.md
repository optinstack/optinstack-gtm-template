# OptinStack GTM Template

Official Google Tag Manager (GTM) tag template for [OptinStack](https://optinstack.com).

This template establishes Google Consent Mode v2 default states globally and per region (supporting ISO-3166-1 alpha-2 country codes, ISO-3166-2 subdivisions such as `US-CA` and `CA-QC`, and `EU` expanded to the 27 EU member states) and configures `ads_data_redaction` and `url_passthrough` before tags fire.

## Install OptinStack on your Site

We recommend installing OptinStack's two-tag snippet in your Site `<head>` **before** your Google Tag Manager container snippet so prior tracker blocking, Global Privacy Control (GPC) handling, and live Consent Mode updates run immediately:

```html
<script src="https://api.optinstack.com/v1/cdn/bootstrap.js?projectId=YOUR_SITE_ID"></script>
<script src="https://api.optinstack.com/v1/js/runtime/stable/optinstack.js" data-optinstack-site="YOUR_SITE_ID"></script>
```

Copy the exact snippet (including installation verification proof and optional SRI version pinning) from your OptinStack dashboard under **Installation**.

### Load OptinStack from Google Tag Manager instead

If you cannot edit your website's `<head>`, turn on **Load OptinStack from Google Tag Manager** in the tag and enter the **Site ID** and **Verification code** from **Installation** in your OptinStack dashboard.

> Use this option only if you block every optional script manually. OptinStack starts after Google Tag Manager here, so it cannot automatically block scripts that have already run. See the [installation guide](https://optinstack.com/docs/install#install-with-google-tag-manager).

## Configure the Tag in GTM

1. Import the **OptinStack** tag template from the GTM Community Template Gallery (or connect Google Tag Manager in your OptinStack dashboard to install and sync regional defaults automatically).
2. Create a tag using the **OptinStack** template.
3. Attach the **Consent Initialization - All Pages** firing trigger.
4. Configure **Wait for update** (recommended `500` ms), **Redact ads data**, **Enable URL passthrough**, and **Default Consent State** rows:
   - Leave **Region** blank (or enter `Global`) for the worldwide default.
   - Add regional override rows using comma-separated ISO-3166-1 country codes (`DE,FR`), ISO-3166-2 subdivisions (`US-CA,CA-QC`), or `EU`.
   - When linked in OptinStack, regional consent rules sync automatically to `regionSettings` while preserving your `waitForUpdate`, `adsDataRedaction`, `urlPassthrough`, triggers, and tag name.

## Consent Category Mapping

| OptinStack category | Google Consent Mode v2 parameters |
| --- | --- |
| `necessary` | `security_storage` (always `granted`) |
| `preferences` | `functionality_storage`, `personalization_storage` |
| `analytics` | `analytics_storage` |
| `marketing` | `ad_storage`, `ad_user_data`, `ad_personalization` |

## Documentation

Follow the [Google Tag Manager setup guide](https://optinstack.com/community/articles/integrate-optinstack-with-google-tag-manager) for step-by-step instructions. See the [Google Consent Mode v2 documentation](https://optinstack.com/docs/consent-mode) for signal mapping, `dataLayer` events, and verification with Google Tag Assistant.

## Support

Report template bugs in this repository's Issues. For help with your account or Site, visit [optinstack.com/contact](https://optinstack.com/contact).
