## Context

See `proposal.md` for the motivation and scope. The site is a statically generated Astro website with a shared `SiteLayout.astro`. Homepage download and purchase actions and changelog download links are rendered as ordinary links. The purchase completion page currently reads an allowlisted status in an early inline head script, then removes the full query string and fragment before shared page scripts run. Dodo static payment links may also return payment IDs, email addresses, and license keys in the URL. The current bilingual privacy policy says the website does not use third-party analytics.

## Goals / Non-Goals

**Goals:**

- Use one GA4 property for the published website and keep local builds untracked by default.
- Report page views and only the agreed download, purchase, purchase-button exposure, and checkout-return events.
- Preserve the checkout page's early URL cleanup and send only fixed event names and allowlisted values.
- Keep the site static and update both privacy-policy translations.

**Non-Goals:**

- Server-side payment verification, revenue reporting, or treating a browser return as an order record.
- Google Tag Manager, session replay, advertising audiences, scroll tracking, or additional behavioral metrics.
- Changing the payment provider, checkout flow, app activation, or SEO routes and metadata.

## Decisions

### Load the Google tag from the shared layout

Use the GA4 Google tag (`gtag.js`) directly rather than adding Google Tag Manager or an analytics package. Read a public `GA_MEASUREMENT_ID` at static build time and inject the tag only when it is configured; supply it to the production build through a GitHub Actions repository variable. Local development never loads the tag, even if an ID is present. Load the external tag asynchronously from the shared layout so all localized routes use the same property without changing page content.

Keep GA4 page-view collection enabled. Disable Enhanced Measurement interactions that would add unrequested events or duplicate custom download/click counts, such as automatic file downloads and outbound clicks.

### Give each custom event a narrow meaning

Use the event names `download_click`, `purchase_click`, `purchase_button_impression`, and `checkout_return`. Use `button_location` only with the fixed values `hero`, `pricing`, or `changelog`; use `return_status` only with the fixed callback status values. Register these two event parameters as event-scoped custom dimensions before production collection so they can be used in reports. The homepage purchase buttons share one click event differentiated by location. For an ordinary same-tab click, follow the checkout link when the tag processes the event or after 250 ms, whichever happens first. Keep the link's referrer policy and leave modified clicks to the browser. Emit the impression event when at least half of a button is visible, at most once per location during a page view. Emit `download_click` only for links that directly download an app release.

### Sanitize page URLs before analytics starts

Clean the URL synchronously before adding the GA script to the document. Remove unused query strings when GA is enabled and preserve fragments on ordinary pages for in-page navigation. Configure GA with the current origin and path and, when present, only the referring origin. The checkout completion route always clears its query, fragment, and history state after capturing an allowlisted status. If URL cleanup fails, do not request the GA script or initialize tracking. Send `checkout_return` only when the original URL contained `status`. A direct visit to the completion route records an ordinary page view.

The return event is a funnel signal only. Dodo's [integration guide](https://docs.dodopayments.com/developer-resources/integration-guide.md) says static payment links append payment details to the redirect URL and recommends using `payment.succeeded` webhooks, rather than browser redirects, to fulfill orders. This static website has no payment-verification backend, so the analytics event must not be named or presented as a verified purchase.

### Update the existing privacy disclosure

State that the website uses Google Analytics in the Chinese and English privacy policies. Include Google's privacy-policy link with the existing third-party links.

After the events are available, create a closed GA4 funnel from `purchase_click` to an indirectly following `checkout_return`. Compare all returns with a funnel whose final step requires `return_status=succeeded`. Use a separate event report filtered to `checkout_return` for the full distribution by status. Funnel breakdowns attribute users to their first applicable value. See Google's [funnel exploration guidance](https://support.google.com/analytics/answer/9327974).

## Risks / Trade-offs

- [Google Analytics may be unavailable on some networks or blocked by browser extensions] → Treat counts as incomplete estimates and keep the site fully functional when the tag cannot load.
- [A customer may pay but close the tab before returning, or return with a status that is not authoritative] → Describe `checkout_return` as a rough funnel signal only; use Dodo's dashboard or verified webhook data for actual sales.
- [The callback includes sensitive query parameters] → Preserve synchronous query cleanup before tag initialization and send only normalized status values.
- [A missing or malformed measurement ID could silently prevent collection] → Validate a configured ID during the production build and keep the tag omitted when it is absent in local builds.

## Migration Plan

1. Create or select the GA4 web data stream, register `button_location` and `return_status` as event-scoped custom dimensions, and set its Measurement ID as the non-secret `GA_MEASUREMENT_ID` repository variable.
2. Build and deploy the updated static site and bilingual privacy notice through the existing Publish workflow.
3. Confirm the agreed events appear in GA4 DebugView or Realtime, then create and review the purchase-click-to-return funnel. Publish also works without the repository variable and omits the Google tag in that case.
4. To stop collection, remove the repository variable and publish again; the build then omits the Google tag. Reverting the change is the full rollback if the event implementation itself needs to be removed.
