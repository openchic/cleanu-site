## Why

CleanU’s static website has no analytics, so the owner cannot see basic page visits or whether visitors interact with the download and purchase calls to action. GA4 can provide this overview and a coarse view of whether a buyer returns from hosted checkout.

## What Changes

- Add GA4 page-view measurement and events for download clicks, purchase clicks, purchase-button impressions, and checkout returns.
- Distinguish the two purchase buttons and relevant download locations with small, predefined event parameters.
- Report a checkout return only when the callback includes a payment status; use an allowlisted status value and keep removing query parameters before analytics loads.
- Remove unused query strings before GA4 page views and send only the referring origin.
- Update the Chinese and English privacy policy to disclose the website’s use of Google Analytics.
- Treat a `succeeded` return status only as a rough provider-reported signal, not as verified order or revenue data.

## Capabilities

### New Capabilities

- `site-analytics`: privacy-conscious GA4 measurement of page visits and the agreed website interactions.

### Modified Capabilities

None. The existing checkout contract already prohibits using callback parameters as proof of payment or sending sensitive purchase data to analytics.

## Impact

- Website layout and the homepage and changelog download/purchase controls.
- Checkout callback status handling, preserving its current early query cleanup.
- Chinese and English privacy policy content.
- Optional GA4 property configuration for the published static site; no server-side payment verification is introduced.
