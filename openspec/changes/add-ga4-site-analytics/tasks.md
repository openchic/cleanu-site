## 1. GA4 Configuration

- [ ] 1.1 Create or select the GA4 web data stream, register `button_location` and `return_status` as event-scoped custom dimensions before production collection, add its Measurement ID as the non-secret `GA_MEASUREMENT_ID` repository variable, and confirm the production build receives the configured value.
- [x] 1.2 Add optional build-time Measurement ID handling to the shared site layout and Publish workflow. Check production output with and without the ID and confirm local development omits GA.

## 2. Page and Interaction Events

- [x] 2.1 Keep `page_view` enabled in the tag configuration; confirm local development emits no GA tag.
- [ ] 2.2 Disable unrequested Enhanced Measurement interactions in the GA4 stream and verify one page view without automatic duplicate download or outbound-click events.
- [x] 2.3 Add the download and purchase click events with their button locations. Give the tag up to 250 ms to process a same-tab purchase click before following the link.
- [ ] 2.4 Verify download and purchase events and their `button_location` values in GA4 DebugView after configuration and deployment.
- [x] 2.5 Add one `purchase_button_impression` per purchase-button location at a 50% visibility threshold; unobserve each button after its first impression.
- [ ] 2.6 Verify impression events appear once per location after scrolling in GA4 DebugView.
- [x] 2.7 Record `checkout_return` only when the callback URL originally contains `status`. Test the allowlist, URL and history cleanup, referring origin, and omission of the tag when checkout URL cleanup fails.

## 3. Privacy Disclosure

- [x] 3.1 State that the website uses Google Analytics and include its privacy-policy link. Verify the disclosure and link in both languages.

## 4. Production Review

- [ ] 4.1 Deploy through the existing Publish workflow and confirm in GA4 DebugView or Realtime that page views, download and purchase clicks, button impressions, and status-based checkout returns match the event definitions.
- [x] 4.2 Inspect a local callback page load with representative fixture parameters and verify the address bar is cleaned; the production request check remains part of 4.1.
- [ ] 4.3 Compare all checkout returns and success-reported returns in closed funnels. Report the status distribution separately using `checkout_return` and `return_status`.
