# Switch Realtime Event API

GTM Community Template that allows for sending a realtime pixel event to Switch to be further processed.

## What the tag needs on the page

The tag hands its event to the Switch pixel (`pixel.js`), which the Switch Boost Setup tag loads on
every page. When Boost has run, the event goes to the loaded pixel, or into Boost's pre-load queue
if the pixel is still downloading.

When Boost has not run on the page, the tag loads the pixel itself and sends once it has loaded.
That path is a fallback, and it costs two things:

- **Event IDs.** `sg-transaction-id` does not exist until the pixel loads. A Meta or Google tag on
  the same trigger that uses it as its event ID has already sent without one, so the ad platform
  cannot match its browser event to the event Switch sends and may count the conversion twice.
- **Boost settings.** The pixel loads with this tag's settings, not the Setup tag's, so the Setup
  tag's exclusions do not apply for the rest of that page.

Keep the fallback rare by making sure Boost loads first.

## Things that can trip it up

- **Consent.** A Boost Setup tag gated by Additional Consent Checks never loads on the page view
  where the visitor accepts the consent banner. Tick **Wait for ad consent before loading** on the
  Setup tag; the Switch Boost README explains the change.
- **A copy imported by hand.** Only a template added from the Community Template Gallery shows
  "update available". A copy imported from a file stays at the version it was imported at.
- **Copies from before May 2026.** They call the pixel without waiting for it to load. When Boost
  has not run, the event is dropped and the tag still reports success in Preview. Update the
  template.
- **Preview says Succeeded.** That means the tag ran, not that an event was sent. Tick Debug Mode
  and read the console: `dispatched to the loaded Switch` is a send, and `dispatched to the pre-load
  queue` is an event that is lost if the page navigates before the pixel loads. The Network tab
  shows the request to `/api/events`.
