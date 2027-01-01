# Changelog

All notable changes to `Repull.SDK` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.2.124 — 2027-01-01

- Airbnb booking settings: `instantBook.guestCategory` uses Airbnb's own values, `everyone`, `well_reviewed_guests` and `off`. A read returns `well_reviewed_guests` (was `experienced_guests_only`); a write still accepts the older `experienced_guests_only` and `recommended_guests_only`, which mean `well_reviewed_guests`. Same for Airbnb properties. Also picks up the other spec changes since the last release.

## 0.2.123 — 2027-01-01

- Vrbo house rules (`PUT /v1/channels/vrbo/listings/{id}/house-rules`): the request body declares its limits — every note at most 50 characters, `customRules` up to 3 rules of 1–150 characters, `maxGuests` / `maxAdults` 1–99, `minimumAge` 0–100. `vrbo.customRules` on listing content is now at most 150 characters per rule (was 500).
- `VrboCalendarJobQueued` (the `202` of a Vrbo-only calendar write) has an optional `warning` string, set when some nights were not written (e.g. nights after the end of the calendar, today + 1,095 days).
- Docs: current descriptions for the 1,095-day calendar horizon on calendar writes, the nightly `price` on Airbnb calendar reads, and the `fix` text of Vrbo refusals.

## 0.2.122 — 2026-12-31

- Docs: every example in the spec now uses made-up ids, confirmation codes, names and addresses (more real customer values had been copied into listing, reservation, conversation, message, review and channel-id examples). No change to any operation or schema shape.

## 0.2.121 — 2026-12-31

- Docs: spec examples use made-up ids (a real listing id had been copied into the `ListingPublishBookingAccepted` and listing-settings examples). Also picks up current descriptions for disconnecting a connection, applying mappings and deactivating a workspace.

## 0.2.120 — 2026-12-31

- Expedia rate plans: derived plans (`derived.kind` non_refundable | package, `alsoCreated`, `alreadyExisted`, `linkErrors`, catalog `derived.available`), `pricingModel` on rate plans, and per-guest `occupancyPrices` for Expedia rate plans on `PUT /v1/availability/{propertyId}`; errors `no_refundable_parent`, `derived_not_available`, `pricing_model_not_supported`.

## 0.2.119 — 2026-12-30

- Card vault: list/get/delete cards, one-time reveal link, workspace settings (`cardVault`), `card` on reservations, card-vault webhook events; `ratePlan.mealPlan` on reservations.

## 0.2.118 — 2026-12-30

- Listing settings: new `sameDayCutoff` (same-day booking cut-off, e.g. `{"time": "20:00"}` = no same-day bookings after 8 PM) on `GET` and `PATCH /v1/listings/{id}/settings`, top level and per channel (Expedia, Airbnb, Booking.com) — vanio-repull-api#1220.

## 0.2.117 — 2026-12-30

- Regenerated from the live spec (automated spec refresh).

## 0.2.116 — 2026-12-29

New endpoints:

- Seasonal rule groups: save a set of seasonal pricing rules once and reuse it across listings. `GET/POST /v1/pricing/seasonal-rule-groups`, `GET/PUT/DELETE /v1/pricing/seasonal-rule-groups/{id}`.
- `PUT /v1/listings/{id}/pricing`: apply seasonal rule groups to a listing, or remove them.
- `GET /v1/listings/{id}/pricing/length-of-stay/prices` (beta): read back the length-of-stay prices Repull sent.
- `POST /v1/listings/{id}/pull/booking`: refresh a listing from Booking.com.
- `PUT` / `PATCH /v1/channels/expedia/listings/{id}/connectivity`: turn Expedia Rate Auto-Renewal off or on for a listing.

New fields and request shapes:

- `PUT /v1/availability/{propertyId}` accepts an `operations[]` list (several changes in one request) and channel-scoped changes.
- `POST /v1/connect/booking/verify` accepts several Booking.com hotels in one request (bulk claim) and returns a result per hotel.
- `airbnbStanding` on listings, properties and Airbnb connections.
- `reputation` and `reputationAtBooking` on a reservation's primary guest, and `reputation` on inquiry guests.
- `roomAccessibilityFeatures` on Airbnb listing rooms (`GET /v1/channels/airbnb/listings/{id}/rooms`).
- Airbnb alterations show the host payout before and after the change (`originalHostPayout`, `newHostPayout`).
- Expedia: property list items, promotions, and Expedia versions of the invalid-card and guest-misconduct reports.

Type changes (check your code if you compare these as numbers):

- `Transaction.reservationId` and `Transaction.listingId` are now strings.
- `promotionId` is now a string.
- Invalid-card and guest-misconduct report bodies are now one shape per channel (Booking.com or Expedia).

## 0.2.115 — 2026-12-28

- Regenerated from the live spec (automated spec refresh).

## 0.2.114 — 2026-12-27

- Availability writes (`PUT /v1/availability/{propertyId}`, `PATCH /v1/availability/batch`): a channel entry can be `status: "skipped"` with `skipReason` (`pms_write_policy_off`, `pms_calendar_write_unsupported`, `pms_link_inactive`), and `synced.skipped` counts them. `GET /v1/listings/{id}/calendar-sync`: the same three values in `offReason`.

## 0.2.113 — 2026-12-26

- New: `GET /v1/reservations/{id}/virtual-card`
- Regenerated from the live spec (automated spec refresh).

## 0.2.112 — 2026-12-26

- Regenerated from the live spec (automated spec refresh).

## 0.2.111 — 2026-12-25

- New: `GET /v1/listings/{id}/settings`
- New: `PATCH /v1/listings/{id}/settings`
- Listing settings: `client.V1.Listings[id].Settings` (`GetAsync`, `PatchAsync`) with `SettingsPatchRequestBody` and the `SettingsGetResponse*` / `SettingsPatchResponse*` models.
- Expedia: `Calendar` on Expedia property summaries (`ExpediaPropertyCalendarAccess`) and per-property `Properties` on the `account.calendar_access_changed` payload.
- Updated description of `policies.booking.advanceBooking` on `PUT /v1/listings/{id}/content`.
- Regenerated from the live spec.

## 0.2.110 — 2026-12-25

- New: `DELETE /v1/channels/airbnb/listings/{id}/seamless-entry`
- New: `GET /v1/channels/airbnb/listings/{id}/seamless-entry`
- New: `PUT /v1/channels/airbnb/listings/{id}/seamless-entry`
- Seamless Entry: `client.V1.Channels.Airbnb.Listings[id].SeamlessEntry` (`GetAsync`, `PutAsync`, `DeleteAsync`) and the `AirbnbSeamlessEntry*` models; `ChannelDetails.Airbnb.SeamlessEntry` on reservations; webhook event `airbnb.seamless_entry.disconnected`.
- Regenerated from the live spec.

## 0.2.109 — 2026-12-25

- New: `GET /v1/channels/airbnb/listings/{id}/optimize`
- New: `GET /v1/channels/airbnb/optimize`
- New: `POST /v1/channels/airbnb/listings/{id}/optimize/{opportunityId}`
- New: `POST /v1/channels/airbnb/optimize/bulk`
- Optimize for Airbnb: `client.V1.Channels.Airbnb.Listings[id].Optimize` (get, and `[opportunityId]` to opt in or out), `client.V1.Channels.Airbnb.Optimize` (list) and `.Optimize.Bulk`, plus the `AirbnbOptimize*` models; webhook events `airbnb.optimize.opportunities_refreshed`, `airbnb.optimize.window_started`, `airbnb.optimize.window_ended`.
- New fields: `ChannelClosures` (`ChannelClosure`) on availability days, `ChannelDetails.Airbnb.ExclusiveForAirbnb` on reservations, new `KeptClosed` reasons, `Host` on the Airbnb and unified listing quality responses.
- Regenerated from the live spec.

## 0.2.108 — 2026-12-25

- New: `DELETE /v1/channels/booking/listings/{id}/photos`
- New: `GET /v1/channels/booking/listings/{id}/details`
- New: `GET /v1/channels/booking/listings/{id}/photos`
- New: `GET /v1/channels/booking/listings/{id}/quality`
- New: `GET /v1/channels/booking/listings/{id}/rooms`
- New: `GET /v1/listings/{id}/quality`
- New: `PATCH /v1/channels/booking/listings/{id}/photos`
- New: `POST /v1/channels/booking/listings/{id}/photos`
- New: `PUT /v1/channels/booking/listings/{id}/details`
- New: `PUT /v1/channels/booking/listings/{id}/photos/cover`
- New: `PUT /v1/channels/booking/listings/{id}/photos/order`
- New: `PUT /v1/channels/booking/listings/{id}/rooms`
- Regenerated from the live spec (automated spec refresh).

## 0.2.107 — 2026-12-24

Currency conversion for channel prices: `PUT /v1/listings/{id}/markups` accepts `fx` (`{ "enabled": true, "markupPct": 2 }`) to convert prices from the listing currency to the channel currency. Listing and markups reads carry `currency`, `channelCurrency` and `fx`. Booking.com setup (`create-property`) accepts `currency` and refuses one Booking.com does not allow for the country with `422 currency_not_allowed` (`valid_values`). Availability write results report per channel `currency`, `sourceCurrency`, `fxRate`, `fxRateDate`, `fxMarkupPct`, and `priceRefused` when a price was not sent because the currencies differ (`currency_mismatch` / `currency_conversion_unavailable`).

## 0.2.106 — 2026-12-23

- Regenerated from the live spec (automated spec refresh).

## 0.2.105 — 2026-12-22

One transactions ledger for every channel: `GET /v1/transactions` gains `account` / `account_id` (one connected account), `start_date` / `end_date` (filed date), `payout_id` (one payout and every line it paid), `confirmation_code` (every row for one reservation) and `include_total`; `platform` adds `expedia`. Each row carries `account` and channel-specific `details` (`airbnb`, `booking`, `vrbo`, `expedia`); the page carries `dataFreshness`. New `POST /v1/transactions/refresh` reads the ledger from the channels now (optional `platform`, `account`, `account_id`, `start_date`, `end_date`) and returns what happened to each account. See https://repull.dev/docs/api/transactions.

Newly deprecated (they keep working; responses carry `Deprecation: true` — see https://repull.dev/docs/channel-endpoints-migration): `GET`/`POST /v1/channels/airbnb/transactions`, `GET /v1/channels/booking/transactions`, `GET`/`POST /v1/channels/vrbo/transactions`, `GET /v1/channels/expedia/transactions`.

- Regenerated from the live spec (automated spec refresh).

## 0.2.104 — 2026-12-21

- Regenerated from the live spec (automated spec refresh).

## 0.2.103 — 2026-12-19

Unified availability and rates: new `GET /v1/availability` (many listings in one call: `listing_ids`, `source=channel`, `room_level`, `include`, `hotel_id`, `channel`), `GET /v1/availability/{propertyId}/jobs/{jobId}` and `GET`/`PUT /v1/listings/{id}/base-rates`. `PUT /v1/availability/{id}` gains the rate-plan write (`ratePlanId`, `occupancyPrices`, `minNightsArrival`/`maxNightsArrival`, `minAdvanceRes`/`maxAdvanceRes`, `closed`, `verify`, `currency`) and `channels: ["vrbo"]`; `PATCH /v1/availability/batch` takes `items[]`; `PATCH /v1/listings/{id}/rate-plans/{ratePlanId}` takes `occupancyRules`. The unified availability read gains `storedWindow`, `dataFreshness`, `fullStayRequired` and `source=channel`.

Newly deprecated (they keep working; responses carry `Deprecation: true` — see https://repull.dev/docs/channel-endpoints-migration): `GET`/`PUT /v1/channels/booking/availability`, `GET /v1/channels/airbnb/reservations`, `GET /v1/channels/airbnb/listings/{id}/availability`, `GET`/`PUT /v1/channels/vrbo/listings/{id}/availability`, `GET`/`PUT /v1/channels/vrbo/listings/{id}/rates`.

- Regenerated from the live spec (automated spec refresh).

## 0.2.102 — 2026-12-18

Booking.com review replies: reviews carry `replyStatus` (`pending`, `published`, `rejected`) and `replyStatusAt` — where the host's reply stands in Booking.com's moderation. `POST /v1/reviews/{id}/reply` returns them too; a review that already has a reply is `409 already_replied` carrying that reply, a score-only review is `422 reply_not_allowed`, a rejected reply is sent again as an edit (`409 reply_edit_unavailable` without an Extranet login), and a Booking.com refusal is `422 booking_rejected` with Booking.com's reason. See https://repull.dev/docs/reviews.

- Regenerated from the live spec (automated spec refresh).

## 0.2.101 — 2026-12-18

Listing content: `PUT /v1/listings/{id}/content` now declares every field it accepts — `space`, `guestAccess`, `interactionWithGuests`, `neighborhoodOverview`, `transit`, `notes`, `stayRules`, `checkinGuide`, `permits`; `details.propertySize`/`yearBuilt`/`numberOfFloors`/`listingFloor`/`directions`/`houseManual`/`wifiNetwork`/`wifiPassword`; `pricing.earlyBirdDays`/`earlyBirdDiscount`/`lastMinuteDays`/`lastMinuteDiscount`; `policies.damageDeposit`, `policies.petFee`, `policies.booking.copyFees`. Also carries the Vrbo-only `vrbo` object on listing content, `followUp` on the Vrbo publish job and the extra `sections` values on `POST /v1/listings/{id}/publish/vrbo`.

- Regenerated from the live spec (automated spec refresh).

## 0.2.100 — 2026-12-18

Booking.com setup: rename a property (`PATCH /v1/channels/booking/properties/{id}`); read a room's occupancy and bathrooms (`GET …/rooms/{roomId}`) and change them with the room rename (`maxGuests`, `maxAdults`, `maxChildren`, `bathrooms`, `bathroomDetails`); a rate plan's Booking.com pricing type (`pricingType`, `maxOccupancy`, `confirm` on `PATCH /v1/listings/{id}/rate-plans/{ratePlanId}`); `create-property` on `POST /v1/channels/booking/setup` takes the name, category, occupancy, rooms, advance booking, pricing type and accepted payment types; `PUT /v1/listings/{id}/content` takes `occupancy.maxAdults`/`maxChildren`/`bathroomDetails` and `policies.booking.advanceBooking`. See https://repull.dev/docs/channels/booking/setup.

- New: `GET /v1/channels/booking/properties/{id}/rooms/{roomId}`
- New: `PATCH /v1/channels/booking/properties/{id}`
- Regenerated from the live spec (automated spec refresh).

## 0.2.99 — 2026-12-18

Booking.com host profile: read and set the host profile, photo, host messages and languages spoken, on one property or all. See https://repull.dev/docs/channels/booking/host-profile.

- New: `DELETE /v1/channels/booking/properties/{id}/host-profile/photo`
- New: `GET /v1/channels/booking/properties/{id}/host-profile`
- New: `PUT /v1/channels/booking/host-profile`
- New: `PUT /v1/channels/booking/properties/{id}/host-profile`
- New: `PUT /v1/channels/booking/properties/{id}/host-profile/photo`
- Regenerated from the live spec (automated spec refresh).

## 0.2.98 — 2026-12-17

- New: `POST /v1/connect/streamline/credentials` — connect Streamline VRS (Partner OLB) with the token key, token secret and distributor code.
- `GET /v1/quotes`: `pricingSource` can be `pms` (a live quote from the PMS that manages the listing) and the new `provider` field names that PMS.
- Regenerated from the live spec (automated spec refresh).

## 0.2.97 — 2026-12-17

- `GET /v1/billing` and `GET /v1/usage/tier`: `billingUnit` (`listing` or `room`) and `billable` (`unit`, `quantity`, `listings`, `rooms`); `GET /v1/billing?include=listings` adds `billable.byListing`.
- New: `GET /v1/listings/{id}/calendar-settings`
- New: `PATCH /v1/listings/{id}/calendar-settings`
- Regenerated from the live spec (automated spec refresh).

## 0.2.96 — 2026-12-16

- Find reservations by confirmation code: `V1.Reservations.GetAsync(c => c.QueryParameters.Confirmation_code = "...")` (exact match on the channel's code). `ConfirmationCode`, `StartDate` and `EndDate` are deprecated aliases (`[Obsolete]`).
- `V1.Availability[id]`: `NumberOfDays` query parameter — how many days to return from the start date.
- `PropertyAvailabilityDay`: `MaxNights`, `ClosedToArrival`, `ClosedToDeparture`.
- `V1.Channels.Booking.Reservations`: documents 422 and 429 answers.
- Deprecated (`[Obsolete]`, still working): `V1.Channels.Vrbo.Reservations.GetAsync` (use `V1.Reservations` with `Platform = "vrbo"`) and the Expedia listing availability and rate-plan request builders.
- Regenerated from the live spec.

## 0.2.95 — 2026-12-16

- Booking.com charges: remove a charge with configuration null; copy_fees on create-property; Booking.com-only pets (policies.booking.allowsPets).
- `PUT /v1/channels/booking/charges`: `Charges` is now an object with `PropertyCharges` / `RoomCharges` lists (was a list); only the charge types named are changed.
- `POST /v1/channels/booking/setup` (`create-property`): `CopyFees` (default `true`).
- `PUT /v1/listings/{id}/content`: `Policies.Booking.AllowsPets` (`ListingContentUpdateRequest_policies_booking`).
- Regenerated from the live spec.

## 0.2.94 — 2026-12-16

- Webhooks: `workspaceScope` (`all` | `attached`) — send events only to attached workspaces, e.g. to keep staging and production apart. An attached endpoint with no workspaces receives nothing.
- `POST /v1/webhooks/{id}/test` can answer 409 `workspace_not_attached` when the endpoint would not receive the event.
- Regenerated from the live spec.

## 0.2.93 — 2026-12-16

- Airbnb checkout requests: new `PUT /v1/channels/airbnb/listings/{id}/checkout-guide` sets what the guest is asked to do before leaving (`requestsBeforeCheckout`) and the lock-up step (`lockUp: { enabled, detail }`); send only the fields to change, `null` clears one. The answer is what Airbnb holds after the write, read back.
- `GET …/house-rules` and `GET …/checkout-guide` take `source` (`live` reads Airbnb now, default `stored`). House rules now carry `requestsDuringStay`, `localRules`, `quietHours`, `requestsSource` and `requestsSyncedAt`; the checkout guide carries `requestsBeforeCheckout` and `lockUp`.
- `PUT …/house-rules` takes either the listing-wide rules (`requestsDuringStay`, `localRules`, `quietHours`, …) or the written rules for one language.
- Regenerated from the live spec.

## 0.2.92 — 2026-12-16

- Booking.com rooms: rename a room (`PATCH /v1/channels/booking/properties/{id}/rooms/{roomId}`) and list the names it can take (`GET …/rooms/{roomId}/names`), without touching prices or availability.
- Regenerated from the live spec.

## 0.2.91 — 2026-12-16

- `GET /v1/channels/airbnb/reservations/{code}`: the reservation now carries `guestAirbnbId` at the top level, the guest's Airbnb user id as a string (the number in the guest's airbnb.com profile URL). Same value as `airbnb.guestAirbnbId`; `null` when Airbnb has not given it.
- Removed `senderAvatar` from messages (`GET /v1/conversations/{id}/messages`) and `guestAvatar` from reviews (`GET /v1/reviews`, `GET /v1/reviews/{id}`). The API never returned them: Airbnb, Booking.com and Vrbo do not share guest photos. `guestProfilePicture` on Airbnb reservations is always `null`, and `senderAvatar` on message webhooks is only set for a teammate's message.
- Regenerated from the live spec.

## 0.2.90 — 2026-12-16

- Workspaces: `active` on `GET /v1/workspaces` (`true`, `false`, `all`) is now sent only when you set it. Left out, the API lists active workspaces only (deactivated ones hidden since 2026-12-15), and a lookup by `externalRef` also finds a deactivated workspace. The previous release sent `active=true` by default, so an `externalRef` lookup missed deactivated workspaces.
- Regenerated from the live spec.

## 0.2.89 — 2026-12-15

- `GET /v1/channels/booking/properties/{id}/rooms`: each rate plan now carries `policyCode`, Booking.com's own cancellation policy code. `policy` is named from that code with the same names `GET /v1/listings/{id}/rate-plans` uses (`flexible`, `non_refundable`, …), never from Booking.com's label. `policyCode` is `null` when `source` is `mirror`.
- Regenerated from the live spec.

## 0.2.88 — 2026-12-15

- Rate plans (Booking.com and Expedia): `GET/POST /v1/listings/{id}/rate-plans`, `GET /v1/listings/{id}/rate-plans/catalog`, `GET/PATCH/DELETE /v1/listings/{id}/rate-plans/{ratePlanId}`. Covers standalone and derived plans (`adjustPercent` against a parent), meal plans, cancellation policies, linked listings, deactivate and reactivate. New schemas: `RatePlan`, `RatePlanCreateRequest`, `RatePlanUpdateRequest`, `RatePlanListResponse`, `RatePlanResponse`, `RatePlanCatalogResponse`.
- Length-of-stay pricing: `GET/PUT /v1/listings/{id}/pricing/length-of-stay` (discount tiers for Airbnb, Booking.com and Vrbo) and `PUT /v1/listings/{id}/pricing/length-of-stay/prices` (beta).
- `GET /v1/listings/{id}`: `capabilities.ratePlans` and `capabilities.pricing.lengthOfStay`.
- Regenerated from the live spec.

## 0.2.87 — 2026-12-15

- Webhooks: `workspaceIds` on `POST /v1/webhooks` and `PATCH /v1/webhooks/{id}`, returned on `WebhookSubscription`. Limits an endpoint to chosen workspaces (your own workspace id and/or sub-workspace ids from `GET /v1/workspaces`), so staging and production sub-workspaces can have separate endpoints. `null` = every workspace (the default).
- Regenerated from the live spec.

## 0.2.86 — 2026-12-15

- Airbnb promotions: `PATCH /v1/listings/{id}/promotions/{promotionId}` takes `blackoutDates` (`{ add, remove }`, new `PromotionBlackoutDatesChange`) to block dates on Airbnb's top-rated-guests and mobile-only promotions; `Promotion` now returns `blackoutDates` and `blackoutQuota` (exact used / available blackout days per year)
- `GET /v1/listings/{id}/promotions` takes `status` (`enabled` | `disabled` | `all`) to include disabled promotions
- `POST /v1/listings/promotions/bulk` gains action `update` (with `blackoutDates`)
- Reservations: exact promotion usage per booking — `ReservationMoneyLine.promotionId`, new `ReservationPromotionLine`, `ReservationHostFinancials.promotions`
- Regenerated from the live spec.

## 0.2.85 — 2026-12-15

- New: `GET/PUT /v1/channels/airbnb/listings/{id}/contracts` (`get_airbnb_listing_contract`, `set_airbnb_listing_contract_reasons`) and `PUT/DELETE /v1/channels/airbnb/listings/{id}/contracts/{locale}` (`upload_airbnb_listing_contract`, `delete_airbnb_listing_contract`) — upload rental agreements to Airbnb listings per language, and follow Airbnb's review of each file
- New webhook: `listing.contract.status_changed`
- Regenerated from the live spec (automated spec refresh).

## 0.2.84 — 2026-12-15

- New: `GET /v1/channels/airbnb/listings/{id}/content-reviews` (`get_airbnb_content_reviews`) — what Airbnb flagged in a listing's house rules and checkout requests, with the exact text (`annotations`, `endIndex` inclusive) and how to fix it; `fieldTypes`, `source=live`
- `GET /v1/channels/airbnb/listings/{id}/house-rules` and `…/checkout-guide` carry `contentReview`
- New webhook: `listing.content_review.status_changed`
- Regenerated from the live spec (automated spec refresh).

## 0.2.83 — 2026-12-15

- New: `POST /v1/channels/airbnb/setup` (`airbnb_setup`) — create, add or link rooms, unlink, activate and delete Airbnb multi-unit properties
- New: `GET` / `PUT /v1/channels/airbnb/properties/{id}`
- New: `GET` / `POST` / `PATCH` / `DELETE /v1/channels/airbnb/properties/{id}/photos`
- `POST /v1/listings/{id}/publish/airbnb` accepts `airbnbPropertyId`; hotels carry `status` and `hostId`
- Regenerated from the live spec (automated spec refresh).

## 0.2.82 — 2026-12-14

- New: `GET /v1/reservations/guest-misconduct-categories`
- New: `POST /v1/reservations/{id}/guest-misconduct`
- New: `POST /v1/reservations/{id}/invalid-card`
- New: `POST /v1/reservations/{id}/no-show`
- Regenerated from the live spec (automated spec refresh).

## 0.2.81 — 2026-12-14

- Regenerated from the live spec (automated spec refresh).

## 0.2.80 — 2026-12-13

- Regenerated from the live spec (automated spec refresh).

## 0.2.79 — 2026-12-09

- Regenerated from the live spec (automated spec refresh).

## 0.2.78 — 2026-12-08

- Regenerated from the live spec: `syncEnabled` removed from the Airbnb and Booking.com listing-map requests (`map_airbnb_listing`, `map_booking_room`); the API ignores it if sent.
- Regenerated from the live spec (automated spec refresh).

## 0.2.77 — 2026-12-07

- Regenerated from the live spec: `V1.Connections[id].Imports.PostAsync` (`POST /v1/connections/{id}/imports`) now documents PMS connections (Hostaway, Guesty, Smoobu and the rest): the `full` and `listings` scopes and PMS connection handles for `id`. Doc comments only; no signature changes.

## 0.2.76 — 2026-12-06

- Regenerated from the live spec (automated spec refresh).

## 0.2.75 — 2026-12-05

- New: transaction rows (Airbnb, Vrbo and `/v1/transactions`) carry `collapsedLineCount` — on a `type: "inactive_listings"` row, how many lines on listings that are not billed it stands for.
- New: `payout.statementUnavailableReason` on transactions (`covers_inactive_listings`) says why a payout has no statement.
- New: `403 ListingInactive` on `GET /v1/transactions/{id}/statement`, `GET /v1/channels/airbnb/resolutions/{id}`, and `GET`/`DELETE` on `/v1/unit-blocks/{id}` and `/v1/group-holds/{id}` when the record belongs to an inactive listing.
- New: `PUT /v1/usage/spend-cap`
- Regenerated from the live spec (automated spec refresh).

## 0.2.74 — 2026-12-04

- Regenerated from the live spec (automated spec refresh).

## 0.2.73 — 2026-12-03

- Fixed: Expedia listing ids are strings, matching the API (`ListingId`, `UnitListingIds`, `RateSourceListingId` on the Expedia listing responses; `ListingIds`, `RateSourceListingId` on Expedia property room types).
- Regenerated from the live spec.

## 0.2.72 — 2026-12-02

- New: **Expedia (beta)** — `client.V1.Channels.Expedia`: the Partner Central connection, properties and room types, listing sections (photos, amenities, policies, fees, rate plans), rates and availability, reservations, guest messages, reviews and payments; Connect sign-in under `client.V1.Connect.ExpediaLogin`, and publishing a listing to Expedia.
- New: listing markups take `expedia` (with `propertyId`).
- Regenerated from the live spec.

## 0.2.71 — 2026-12-02

- New: several units in one booking — `Units` (`List<ReservationUnitLine>`: `ListingId`, optional `UnitId`, `Quantity`, per-line guests) and `GroupHoldId` on `ReservationCreateRequest` (`V1.Reservations.PostAsync`); `Reservations` on `ReservationCreateResponse` lists every reservation created.
- New: unit blocks — `V1.UnitBlocks.GetAsync` / `PostAsync`, `V1.UnitBlocks[id].GetAsync` / `DeleteAsync` (`/v1/unit-blocks`, `/v1/unit-blocks/{id}`); models `UnitBlock`, `UnitBlockCreateRequest`.
- New: group holds — `V1.GroupHolds.GetAsync` / `PostAsync`, `V1.GroupHolds[id].GetAsync` / `DeleteAsync` (`/v1/group-holds`, `/v1/group-holds/{id}`); models `GroupHold`, `GroupHoldCreateRequest`, `InventoryDeleted`.
- New: `Inventory` (`InventoryCapabilities`) on listing, reservation and connect-status capabilities.
- Regenerated from the live spec.

## 0.2.70 — 2026-12-02

- New: `PricingSource` (`Quote_pricingSource`: `Website` | `Listing`) on `Quote` from `V1.Quotes.GetAsync`. A workspace with no booking website now gets a quote priced from the listing's own rates, fees and taxes (`pricingSource: listing`, `WebsiteId` null) instead of `422 quote_unavailable`.
- `guests` query parameter documented; omit it to price the stay without a capacity check.
- Regenerated from the live spec.

## 0.2.69 — 2026-12-01

- New: `Country` (ISO 3166-1 alpha-2) and `Address` (`PostalAddress`) on the reservation's `PrimaryGuest` (`ReservationPrimaryGuest`). Both nullable; Booking.com reports them for the booker.
- Regenerated from the live spec.

## 0.2.68 — 2026-12-01

- New: `POST /v1/reservations/{id}/confirm` — confirm (reinstate) a reservation cancelled in Repull; `confirmedIn` on `reservation.updated`.
- Regenerated from the live spec (automated spec refresh).

## 0.2.67 — 2026-12-01

- Cancel a channel booking in Repull only (`scope: "repull"` on reservations cancel); `cancelledIn` on `reservation.cancelled`.
- Regenerated from the live spec (automated spec refresh).

## 0.2.66 — 2026-12-01

- Regenerated from the live spec (automated spec refresh).

## 0.2.65 — 2026-11-30

- New: `GET /v1/sandbox`
- New: `POST /v1/sandbox`
- Regenerated from the live spec (automated spec refresh).

## 0.2.64 — 2026-11-28

- Removed (no longer in the API): `POST /v1/migrations/channex`
- Regenerated from the live spec (automated spec refresh).

## 0.2.63 — 2026-11-27

- Regenerated from the live spec (automated spec refresh).

## 0.2.62 — 2026-11-26

- Regenerated from the live spec (automated spec refresh).

## 0.2.61 — 2026-11-24

- New: tiket.com channel — 16 operations: properties and room types, rates / availability / restrictions read and write (by property or by listing, read back after every write), reservations as tiket.com sent them, content, room mapping, full calendar sync and property setup; `POST /v1/listings/{id}/publish/tiket`; and the tiket.com Connect steps (claim a Hotel ID, list rooms, map rooms). Request builders: `client.V1.Channels.Tiket` (`Properties`, `Availability`, `Listings`, `Reservations`, `Content`, `Sync`, `Setup`), `client.V1.Listings[id].Publish.Tiket`, `client.V1.Connect.Tiket` (`Verify`, `Rooms`, `MapRooms`); models `TiketProperty`, `TiketAriDay`, `TiketAriUpdate`, `TiketAriWriteResponse`, `TiketReservation`, … .
- `Reservation.source` / `platform` and `GET /v1/properties?channel=` accept `tiket`.
- tiket.com children rates are paused at tiket.com's request: a rates write that includes `childPrices` returns 422 and nothing is sent.
- Fix: the `Reservation` source / platform value for Booking.com is `booking` (was `booking.com`, which the API never returns); the enum members are now `Reservation_source.Booking` / `Reservation_platform.Booking` (were `BookingCom`).
- Docs: tiket.com room type codes (`RoomBookingId` from the tiket.com Connect rooms list) are free-form strings, kept exactly as tiket.com sends them.

## 0.2.60 — 2026-11-24

- Regenerated from the live spec (automated spec refresh).

## 0.2.59 — 2026-11-24

- New: `HospitableWebhook` schema and a `webhook` field on `Connection`, `ConnectStatus` and the `POST /v1/connect/hospitable/credentials` response: the URL the host adds in Hospitable for instant updates.
- Regenerated from the live spec (automated spec refresh).

## 0.2.58 — 2026-11-24

- Regenerated from the live spec (automated spec refresh).

## 0.2.57 — 2026-11-23

- New: `GET /v1/connect/pricelabs/session`
- New: `POST /v1/connect/pricelabs/key`
- Regenerated from the live spec (automated spec refresh).

## 0.2.56 — 2026-11-22

- New: `DELETE /v1/channels/vrbo/offers`
- New: `GET /v1/channels/airbnb/listings/{id}/cancellation`
- New: `GET /v1/channels/airbnb/listings/{id}/fees`
- New: `GET /v1/channels/airbnb/listings/{id}/house-rules`
- New: `GET /v1/channels/airbnb/listings/{id}/location`
- New: `GET /v1/channels/airbnb/listings/{id}/taxes`
- New: `GET /v1/channels/vrbo/listings/{id}/settings`
- New: `GET /v1/channels/vrbo/messaging`
- New: `GET /v1/channels/vrbo/messaging/{threadId}`
- New: `GET /v1/channels/vrbo/messaging/{threadId}/messages`
- New: `GET /v1/channels/vrbo/offers`
- New: `GET /v1/channels/vrbo/reviews`
- New: `POST /v1/channels/vrbo/messaging/{threadId}/messages`
- New: `POST /v1/channels/vrbo/offers`
- New: `POST /v1/listings/{id}/pull/vrbo`
- New: `PUT /v1/channels/airbnb/listings/{id}/cancellation`
- New: `PUT /v1/channels/airbnb/listings/{id}/fees`
- New: `PUT /v1/channels/airbnb/listings/{id}/house-rules`
- New: `PUT /v1/channels/vrbo/reviews/{id}`
- Regenerated from the live spec (automated spec refresh).

## 0.2.55 — 2026-11-21

Vrbo bookings on Airbnb's reservation endpoints: `GET /v1/channels/vrbo/reservations/{code}` (the booking as Vrbo shows it; `options=cancel|change|decline` for Vrbo's choices), `POST /v1/channels/vrbo/reservations/{code}` (accept, decline, cancel, extra charge, refund — `preview: true` returns Vrbo's own preview) and `POST /v1/channels/vrbo/alterations` (dates, times, guests, pets, price). `POST /v1/reviews/{id}/guest-review` also rates Vrbo guests (same body; Vrbo takes the ratings, not the text). The Vrbo payout ledger: `GET /v1/channels/vrbo/transactions` (every deposit with the bookings it paid, scheduled payouts) and `POST` to refresh it.

## 0.2.54 — 2026-11-21

Vrbo listing content on the Airbnb endpoints' names and verbs: `descriptions` (every language, `locale`), `details`, `permits`, `checkin-guide`, `checkout-guide`, `safety-disclosures`; photos (add, caption / move, delete, cover, order) and rooms (add, update, delete) as separate calls; the listing itself with its actions (push, unlist, relist, delete), `listings/map`, the Vrbo-only calendar (`availability`) and `connection`. Reads answer `{ data, dataFreshness }` from Repull's copy. The old section names (`description`, `property`, `registration`, `welcome-guide`, `translations`) are gone.

- New: `GET /v1/channels/vrbo/connection`
- New: `POST /v1/channels/vrbo/listings/map`
- New: `GET /v1/channels/vrbo/listings/{id}`
- New: `POST /v1/channels/vrbo/listings/{id}`
- New: `GET /v1/channels/vrbo/listings/{id}/availability`
- New: `PUT /v1/channels/vrbo/listings/{id}/availability`
- New: `GET /v1/channels/vrbo/listings/{id}/checkin-guide`
- New: `PUT /v1/channels/vrbo/listings/{id}/checkin-guide`
- New: `GET /v1/channels/vrbo/listings/{id}/checkout-guide`
- New: `DELETE /v1/channels/vrbo/listings/{id}/descriptions`
- New: `GET /v1/channels/vrbo/listings/{id}/descriptions`
- New: `PUT /v1/channels/vrbo/listings/{id}/descriptions`
- New: `GET /v1/channels/vrbo/listings/{id}/details`
- New: `PUT /v1/channels/vrbo/listings/{id}/details`
- New: `GET /v1/channels/vrbo/listings/{id}/permits`
- New: `PUT /v1/channels/vrbo/listings/{id}/permits`
- New: `DELETE /v1/channels/vrbo/listings/{id}/photos`
- New: `PATCH /v1/channels/vrbo/listings/{id}/photos`
- New: `POST /v1/channels/vrbo/listings/{id}/photos`
- New: `PUT /v1/channels/vrbo/listings/{id}/photos/cover`
- New: `PUT /v1/channels/vrbo/listings/{id}/photos/order`
- New: `DELETE /v1/channels/vrbo/listings/{id}/rooms`
- New: `POST /v1/channels/vrbo/listings/{id}/rooms`
- New: `GET /v1/channels/vrbo/listings/{id}/safety-disclosures`
- New: `PUT /v1/channels/vrbo/listings/{id}/safety-disclosures`
- Removed: `GET /v1/channels/vrbo/listings/{id}/description`
- Removed: `PUT /v1/channels/vrbo/listings/{id}/description`
- Removed: `PUT /v1/channels/vrbo/listings/{id}/photos`
- Removed: `GET /v1/channels/vrbo/listings/{id}/property`
- Removed: `PUT /v1/channels/vrbo/listings/{id}/property`
- Removed: `GET /v1/channels/vrbo/listings/{id}/registration`
- Removed: `PUT /v1/channels/vrbo/listings/{id}/registration`
- Removed: `GET /v1/channels/vrbo/listings/{id}/translations`
- Removed: `PUT /v1/channels/vrbo/listings/{id}/translations`
- Removed: `GET /v1/channels/vrbo/listings/{id}/welcome-guide`
- Removed: `PUT /v1/channels/vrbo/listings/{id}/welcome-guide`

## 0.2.53 — 2026-11-21

- Fix: an explicit `null` is now sent. Kiota left null properties out of the body, so e.g. Vrbo fees `"pets": null` (remove the pet fee), protection `"damageDeposit": null`, listing markups `"markupPercent": null` and webhook `"description": null` could not be sent. Models now use a backing store (`RepullBackingStore`) that records which properties were set; a property you never set is still left out, and every set value is sent (no change tracking). Nulls read from JSON (`KiotaJsonSerializer.DeserializeAsync`, responses) are kept too (`RepullJsonParseNodeFactory`).
- Fix: Vrbo protection `damageDeposit` given as an object (`{"amount": 500}`) wrote invalid JSON (the property name with no value) and the call threw. The object|number field is now generated as anyOf (`scripts/prepare-spec.py`), so both shapes read and write correctly.
- Models now implement `IBackedModel` (generated with `--backing-store`).
- Tests: new `tests/Repull.SDK.Tests` asserts the exact request (method, path, query, JSON body); CI, release and spec refresh run it.

## 0.2.52 — 2026-11-21

- New: `DELETE /v1/channels/vrbo/listings/{id}/videos`
- New: `GET /v1/channels/vrbo/listings/{id}/additional-info`
- New: `GET /v1/channels/vrbo/listings/{id}/amenities`
- New: `GET /v1/channels/vrbo/listings/{id}/booking-settings`
- New: `GET /v1/channels/vrbo/listings/{id}/cancellation`
- New: `GET /v1/channels/vrbo/listings/{id}/content`
- New: `GET /v1/channels/vrbo/listings/{id}/description`
- New: `GET /v1/channels/vrbo/listings/{id}/fees`
- New: `GET /v1/channels/vrbo/listings/{id}/house-rules`
- New: `GET /v1/channels/vrbo/listings/{id}/location`
- New: `GET /v1/channels/vrbo/listings/{id}/payment-terms`
- New: `GET /v1/channels/vrbo/listings/{id}/photos`
- New: `GET /v1/channels/vrbo/listings/{id}/pricing`
- New: `GET /v1/channels/vrbo/listings/{id}/property`
- New: `GET /v1/channels/vrbo/listings/{id}/protection`
- New: `GET /v1/channels/vrbo/listings/{id}/rates`
- New: `GET /v1/channels/vrbo/listings/{id}/registration`
- New: `GET /v1/channels/vrbo/listings/{id}/rooms`
- New: `GET /v1/channels/vrbo/listings/{id}/story`
- New: `GET /v1/channels/vrbo/listings/{id}/taxes`
- New: `GET /v1/channels/vrbo/listings/{id}/translations`
- New: `GET /v1/channels/vrbo/listings/{id}/videos`
- New: `GET /v1/channels/vrbo/listings/{id}/welcome-guide`
- New: `POST /v1/channels/vrbo/listings/{id}/videos`
- New: `PUT /v1/channels/vrbo/listings/{id}/additional-info`
- New: `PUT /v1/channels/vrbo/listings/{id}/amenities`
- New: `PUT /v1/channels/vrbo/listings/{id}/booking-settings`
- New: `PUT /v1/channels/vrbo/listings/{id}/cancellation`
- New: `PUT /v1/channels/vrbo/listings/{id}/description`
- New: `PUT /v1/channels/vrbo/listings/{id}/fees`
- New: `PUT /v1/channels/vrbo/listings/{id}/house-rules`
- New: `PUT /v1/channels/vrbo/listings/{id}/location`
- New: `PUT /v1/channels/vrbo/listings/{id}/payment-terms`
- New: `PUT /v1/channels/vrbo/listings/{id}/photos`
- New: `PUT /v1/channels/vrbo/listings/{id}/pricing`
- New: `PUT /v1/channels/vrbo/listings/{id}/property`
- New: `PUT /v1/channels/vrbo/listings/{id}/protection`
- New: `PUT /v1/channels/vrbo/listings/{id}/rates`
- New: `PUT /v1/channels/vrbo/listings/{id}/registration`
- New: `PUT /v1/channels/vrbo/listings/{id}/rooms`
- New: `PUT /v1/channels/vrbo/listings/{id}/story`
- New: `PUT /v1/channels/vrbo/listings/{id}/taxes`
- New: `PUT /v1/channels/vrbo/listings/{id}/translations`
- New: `PUT /v1/channels/vrbo/listings/{id}/welcome-guide`
- Regenerated from the live spec (automated spec refresh).

## 0.2.51 — 2026-11-20

- Regenerated from the live spec (automated spec refresh).

## 0.2.50 — 2026-11-19

- New: `GET /v1/listings/{id}/ical`
- Regenerated from the live spec (automated spec refresh).

## 0.2.49 — 2026-11-18

- Regenerated from the live spec (automated spec refresh).

## 0.2.48 — 2026-11-17

- Regenerated from the live spec (automated spec refresh).

## 0.2.47 — 2026-11-15

- Regenerated from the live spec (automated spec refresh).

## 0.2.46 — 2026-11-14

- Regenerated from the live spec (automated spec refresh).

## 0.2.45 — 2026-11-13

- New: `POST /v1/connections/{id}/imports`
- Regenerated from the live spec (automated spec refresh).

## 0.2.44 — 2026-11-12

- New: `POST /v1/workspaces/{workspaceId}/deactivate`
- New: `POST /v1/workspaces/{workspaceId}/reactivate`
- Regenerated from the live spec (automated spec refresh).

## 0.2.43 — 2026-11-12

- Regenerated from the live spec (automated spec refresh).

## 0.2.42 — 2026-11-11

- Message webhooks (`reservation.message.received`, `reservation.message.sent`, `reservation.message.updated`) now type every field they deliver: `externalThreadId`, `listingId`, `channel`, `messageId`, `externalMessageId`, `confirmationCode`, `direction`, `senderType`, `senderName`, `senderAvatar`, `translatedBody`, `isAutomated`, `aiGenerated`, `status` and `revision`. `threadId` is the numeric conversation id as a string (the old example showed `thr_…`); `reservationId` can be null.
- Regenerated from the live spec.

## 0.2.41 — 2026-11-11

- New: `GET /v1/reservations/summary` (`get_reservation_summary`) — bookings, nights, revenue, payout, average nightly rate, occupancy and cancellations for a period, optionally grouped by `month`, `listing` and/or `channel`. `as_of` gives a like-for-like pace comparison with last year.
- Reservation `ListingName`: the listing's name next to its id, on list, get and reservation webhooks.
- Regenerated from the live spec (also picks up the latest listing, markup and message changes).

## 0.2.40 — 2026-11-08

- Booking.com: `PUT /v1/channels/booking/availability` with `type: "derived-pricing"` now has a typed item, `BookingDerivedPricingUpdate`: `roomId`, `rateId`, `leadingOccupancy` and `occupancies[]` (`BookingOccupancyRule`: `persons`, `additional` or `percentage`, `round`). The response is `BookingDerivedPricingWriteResponse`, with the rules read back from Booking.com. A restriction-only `availability` write returns `BookingRestrictionWriteResponse`, which includes a read-back.
- Booking.com restrictions: `maxStay`/`maxStayArrival` are 0–90 and `minStay`/`minStayArrival` are 0–91. A value outside that range returns `422 restriction_out_of_range`.
- `GET /v1/channels/booking/properties/{id}/rooms`: rates carry `occupancyPricing`. Verification reports carry `rowsOmitted`. Regenerated from the live spec.

## 0.2.39 — 2026-11-06

- Conversations: `POST /v1/conversations/{id}/messages` takes an optional `account` — on Airbnb, send as exactly that connected account (the listing's owner or one of its co-hosts). Never swapped for another account: if it is disconnected or not on the listing, nothing is sent and the error says why.
- Conversations and listings carry `airbnbAccess` (new `AirbnbAccess` model): `defaultAccount` — the account that sends when none is named — and `accounts[]` with `account`, `name`, `role` (owner/cohost), `state` (connected/disconnected/never_connected) and `disconnectedAt`. Regenerated from the live spec.

## 0.2.38 — 2026-11-05

- Listings: `GET /v1/listings/{id}` returns `latitude` and `longitude` — the map pin in decimal degrees, as strings (null when the listing has no coordinates).
- Conversations: `account` is now documented on `GET /v1/conversations/{id}`. Regenerated from the live spec.

## 0.2.37 — 2026-11-03

- Availability: each day on a listing with units (Cloudbeds/Mews room type, Guesty multi-unit listing) carries `units: [{ id, available }]` — which unit is free that night.
- Listings: `parent` on a unit of a Guesty multi-unit listing; `units[].listingId` (the unit's own listing).

## 0.2.36 — 2026-11-03

- Channel health `status` can now be `unknown`: the health numbers could not be read at that moment (HTTP 200, `message` gives the reason). Regenerated from the live spec.

## [0.2.35] - 2026-10-31

### Added
- `Reservation.AccessCodes` (`List<ReservationAccessCode>`): door codes from the PMS's lock manager (Guesty Locks Manager) — `Code`, `Type` (`Guest` / `Backup` / `Other`), `Status`, `ValidFrom`, `ValidUntil`, `Locks`, `Source`, `UpdatedAt`. null when codes are not read for the reservation.
- `Reservation.PmsReservationId`: the PMS's own reservation id (e.g. Guesty `_id`).
- `ListingChannel.Account`: which connected account each listing channel belongs to; `account.disconnected` payloads carry the account's `Listings`.
- `POST /v1/connect/ciirus` (`client.V1.Connect.Ciirus`).

### Changed
- Regenerated from the live spec.

## [0.2.34] - 2026-10-23

### Added
- Listing expansions on `client.V1.Listings.GetAsync(...)` / `client.V1.Listings[id].GetAsync(...)`: set `QueryParameters.Include = "rooms,policies,rules,pricing,fees,taxes,photos"` (comma-separated, combinable with `content` / `details`). `Listing` gains `Rooms` (`List<ListingRoom>`), `Policies` (`ListingPolicies`), `Rules` (`ListingRules`), `Pricing` (`ListingPricingSettings`), `Fees` (`List<ListingFee>`), `Taxes` (`List<ListingTax>`) and `Photos` (`List<ListingContentPhoto>`). Fees and taxes carry `ChargedPer` (`ChargePer`: `Stay`, `Night`, `Guest`, `Guest_night`); rules carry `AllowsBookingRequests` and `InstantBook`.

### Changed
- Regenerated from the live spec (also picks up `POST /v1/migrations/channex` and the `booking.unacknowledged`, `channel.degraded`, `channel.sync.failed` and `reservation.thread.assigned` webhook events).

## [0.2.33] - 2026-10-22

### Added
- `Property.AddressDetails` (`PostalAddress`) on list/get properties: `line1`, `line2`, `city`, `state`, `postalCode`, `countryCode`. `line2` carries the apartment / unit number. The existing `address` string and `city` are unchanged.
- `Listing.Address` gains `Line1`, `Line2`, `State`, `PostalCode`, `CountryCode` next to `street` and `city`.

### Changed
- Regenerated from the live spec (also picks up the Plum Guide channel hidden until certified, and `calendar.updated` removed from webhook events).

## [0.2.32] - 2026-10-16

### Added
- Listing promotions — Airbnb and Booking.com in one model: `client.V1.Listings[id].Promotions` (list, create, `[promotionId]` get/patch/delete, `.Catalog`, `.Refresh`) and `client.V1.Listings.Promotions.Bulk`. Guide: https://repull.dev/docs/promotions
- `listing.updated` area `promotions`.
- `ReservationMoneyLine.PromotionType` on discount lines produced by an Airbnb promotion.

## [0.2.31] - 2026-10-16

### Added
- Account import status: `Connection.import` carries each connected account's latest import run, and `GET /v1/connections/{id}/imports` lists an account's runs (`AccountImport`, `AccountImportStage`, `AccountImportCounts`). New webhook events `account.import.started`, `account.import.completed` and `account.import.failed`.
- Airbnb resolutions: `GET` and `POST /v1/channels/airbnb/resolutions`, `GET /v1/channels/airbnb/resolutions/{id}` (`Resolution`).
- `GET /v1/transactions/{id}/statement`.

Regenerated from the live spec.

## [0.2.30] - 2026-10-15

- Docs and package description: Repull-only branding.

## [0.2.29] - 2026-10-14

Regenerated against the live `https://api.repull.dev/openapi.json`:

- Reservations (`Reservation` and the `ReservationWebhookObject` on every `reservation.*` webhook) now carry `conversationId`, `externalThreadId` and `inquiryId`: the conversation the booking belongs to (the same id from inquiry through pre-approval to the confirmed booking) and the inquiry it came from.
- Reservations also carry `guestNotes`: what the guest wrote with the booking (on Booking.com, the estimated arrival time and special requests).
- Picks up any other spec changes since the previous release.

## [0.2.28] - 2026-10-13

Regenerated against the live `https://api.repull.dev/openapi.json`:

- New `GET /v1/hotels` and `GET /v1/hotels/{id}`: hotels and their room types, with room counts. Listings carry `kind`, `hotel` and `unitCount`.
- New `GET /v1/workspaces`: the customer workspaces your account has opened (`Workspace`).
- New `GET /v1/billing`: plan, request limits, usage this period and `manageUrl`. `POST /v1/billing` takes `plan` and returns `checkoutUrl`.
- `POST /v1/connect` accepts `includeRequestOnly`, so the picker also lists PMSs available on request.
- Zeevou and RentalReady Connect callbacks.

## [0.2.27] - 2026-10-03

Regenerated against the live `https://api.repull.dev/openapi.json`. Spec examples no longer use real reservation, host or listing data: sample confirmation codes, host names and listing names are now fictional (`HMEXAMPLE1`, `Casey`, `Lakeview Loft`). No API changes.

## [0.2.26] - 2026-10-03

Regenerated against the live `https://api.repull.dev/openapi.json` — the PMS API surface for connected Guesty and Hostaway accounts:

- New `client.V1.Guests[id].PatchAsync(GuestUpdateRequest)` — `PATCH /v1/guests/{id}`, returns `GuestUpdateResponse`: change a guest's `FirstName`, `LastName`, `Email`, `Phone` or `Language`. A guest linked to a connected PMS is changed there first; `Pms` lists each PMS written to. Send an `Idempotency-Key` header to make a retry safe.
- `GuestCreateRequest.Provider`: also create the guest in a connected PMS; `GuestCreateResponse.Pms` carries the PMS's guest id (`ExternalId`).
- New `PmsCapabilities`, returned as `Capabilities.Pms` on `Listing` (`GET /v1/listings/{id}`) and `ConnectStatus` (`GET /v1/connect/{provider}`): review replies, request accept/decline and pre-approval, listing content sections, guest create/update, message channel and attachments, calendar writes, payments and tasks.
- `Review.Pms` and `ReplyPostResponse` `Pms`: the PMS a review was read from, and the PMS the reply went through.
- `ListingContentUpdateResponse.Pms`: per-section outcome when a PMS manages the listing.
- `SendMessageRequest.Channel` is now a `string` (a PMS's own channel names are accepted on PMS-relayed conversations); the `SendMessageRequest_channel` enum is removed.
- PMS routing notes on accept / decline, pre-approval, listing content and review reply.

## [0.2.25] - 2026-10-03

Regenerated against the live `https://api.repull.dev/openapi.json`:

- New `client.V1.Connect.Track.Credentials.PostAsCredentialsPostResponseAsync(CredentialsPostRequestBody)` — `POST /v1/connect/track/credentials`: connect a Track (TRACK Hospitality Software) account with `Credentials.Domain`, `ApiKey`, `ApiSecret` and optional `KeyType` (`Server` / `Channel`), `AuthMode` (`Hmac` / `Basic`), `HmacRealm`, `SecretIsBase64`, `PaymentTypeId`, `MoveReasonId`.
- New `client.V1.Connect.BookingExtranetLogin.Recheck` (`POST /v1/connect/booking-extranet-login/recheck`) and `client.V1.Connect.Resume` (`GET /v1/connect/resume`).
- Track listed in the per-PMS reservation write tables.

## [0.2.24] - 2026-10-02

Regenerated against the live `https://api.repull.dev/openapi.json`:

- New `RepullClientExtensions.QuoteReservationAsync(ReservationQuoteRequest)` (and the generated `client.V1.Reservations.Quote.PostAsync`) — `POST /v1/reservations/quote`: price a stay and check availability in the PMS without booking. `Available == false` is an answer; read `Restrictions`.
- New `RepullClientExtensions.CreateReservationAsync(ReservationCreateRequest)`; `ReservationCreateRequest` gains the PMS booking fields `Adults`, `Children`, `Notes`, `TotalPrice`, `UnitId`, `Status` (`Confirmed` / `Tentative`), `SendConfirmationEmail`.
- Reservation write responses (create / update / cancel) carry a `pms` block describing what the PMS did with the write.
- `capabilities.reservations` on listing and connection responses (`create`, `change`, `cancel`, `quote`…).
- Connections expose `action` and `fixUrl`; Smoobu credentials accept `apiSecret`; new error codes (`pms_not_linked`, `pms_write_unsupported`, …).

**Type change (patch release):** reservation, listing and guest ids on reservation write responses (`id`, `listingId`, `guestId`) are now `string?`, where they were `int?`. The API returns them as strings; code that read them as integers must convert (e.g. `int.Parse`).

## [0.2.18] - 2026-09-25

Regenerated against the live `https://api.repull.dev/openapi.json`:

- `GET /v1/listings/{id}/markups` and `PUT /v1/listings/{id}/markups` — a listing's markup per channel (Airbnb per listing, Booking.com per property), as a percentage; prices are re-sent to the channel on change.
- The `markup` field on Airbnb connections and Booking.com properties is documented as a fraction (`"0.35"` = +35%).
- `/v1/properties` is documented as the older name for `/v1/listings`.

## [0.2.17] - 2026-09-25

Regenerated against the live `https://api.repull.dev/openapi.json`:

- `Reservation.statusDetail` now says how every `cancelled` reservation ended: `declined`, `request_expired`, `request_voided`, `verification_failed`, `hold_voided`, `cancelled_by_guest`, `cancelled_by_host`, `cancelled_by_platform` — the same on `GET /v1/reservations` and in reservation webhooks.

## [0.2.16] - 2026-09-24

Regenerated against the live `https://api.repull.dev/openapi.json` (210 operations):

- `POST /v1/channels/booking/listings/map` — map a Booking.com room to a listing with an API key; the property's reservations import automatically.
- `/v1/channels/booking/content` rebuilt on Booking.com's Property Management APIs — types `photos`, `facilities`, `description`, `settings`, `policies`, `licences`, `checkin_methods`, `contacts`.
- `/v1/channels/booking/setup` — `check-readiness` and `advance` return `blockers`; `create-property` accepts `contact`.
- `PUT /v1/listings/{id}/content` — `rooms` (with beds) and `checkoutTasks`; `weeklyDiscount`/`monthlyDiscount` are percentages.
- `GET /v1/channels/booking/availability` and `…/listings/{id}/pricing` read per room by default.

## [0.2.15] - 2026-09-24

Regenerated against the live `https://api.repull.dev/openapi.json` (202 → 209 operations).

### Added
- **Repull Migrate** — `client.V1.Migrations`: list, get (`Migrations[workspaceId]`), `Report`, `ChannelMap`,
  `Import`, `CutoverCheck`, `Cutover`, and `DeleteAsync` to end a migration.
- Connect sessions accept `Purpose = "migrate"`, `Workspace`, `Copy` and `Scope`; the session returns `WorkspaceId`.
- `migration.completed` / `migration.failed` webhook events; child-workspace events carry `WorkspaceId`.
- `ConnectProvider.MigrationCapabilities`.

### Changed
- Airbnb permits write takes Airbnb's submission shape (`flow_slug` + `answers` keyed by `answer_key`).

### Removed
- Atlas health endpoint (retired).

## [0.2.14] - 2026-09-23

### Added
- **Regenerated against the live spec (199 → 202 operations).** 3 new operations, nothing removed.
- **Market state** — `client.V1.Listings[id].Online.PostAsync(body)` / `.Offline.PostAsync(body)` (`POST /v1/listings/{id}/online|offline`). Takes a listing off sale, or puts it back, on every connected channel in one call. This is **not** the same as deactivating a listing in Repull: going offline stops the listing taking bookings but leaves billing, plan limits and API access untouched, while `Active = false` does the opposite. Body is `ListingMarketStateRequest` (optional `HotelId`); the reply is `ListingMarketStateResponse` carrying `ChannelMarketStateItem`s — channels fail independently, so read each item's `Ok` rather than the status code alone.
- **Booking.com unlist / relist** — `client.V1.Channels.Booking.Properties[id].PostAsync(body)` (`POST /v1/channels/booking/properties/{id}`; `id` is a Repull listing id, not a Booking.com hotel id). Booking.com has no unlist, so `unlist` closes the mapped room across the forward window; `relist` re-syncs the true calendar rather than opening everything, so genuinely blocked dates stay blocked. Set `HotelId` when the listing maps to several properties, or the call is refused with `409 ambiguous_booking_mapping` and nothing is written. Models: `BookingPropertyActionRequest`, `BookingPropertyActionResponse`.
- **Booking.com setup actions** — `POST /v1/channels/booking/setup` gains `create-property`, `add-room`, `add-unit`, `advance`.
- **Listing address + room type on create** — `ListingCreateRequest` gains `RoomTypeCategory`, `PropertyTypeCategory`, `PostalCode` (plus the `Zipcode` alias); `ListingContentUpdateRequest_address` gains `State` and `PostalCode`. Airbnb refuses to activate a listing that has not stated a room type.
- **Publish diagnostics** — `ListingPublishStatusChannel.PushError` (the channel's own reason for the last failed push, verbatim), `ListingPublishStatusConnection.LockedFields`, `ListingPublishStatusResponse.AddressReadiness` (`ListingAddressReadiness`).
- **Publish results** — new `BookingPublishResult` / `BookingPublishSectionError`; `AirbnbPublishResult` gains `Live` and `Warnings`. `Published = true` with `Live = false` is a real and common outcome — content landed but activation never ran; `Warnings` says why. A null `Live` is not `false`.
- **Errors** — the error envelope gains `previous_code`.

### Changed
- `ListingPublishResponse` is now `ListingPublishBookingResponse` (the model behind `POST /v1/listings/{id}/publish/booking`); the old name is gone.

## [0.2.13] - 2026-09-22

### Added
- **Regenerated against the live spec (191 → 199 operations).** 8 new operations, nothing removed.
- **Inquiries** — `client.V1.Inquiries.GetAsInquiriesGetResponseAsync(...)` (`GET /v1/inquiries`; `Status` defaults to `open`, `all` for every state; `ListingId`, `ConversationId`, cursor pagination).
- **Pre-approval** — `client.V1.Conversations[id].PreApproval.PostAsync(...)` (`POST /v1/conversations/{id}/pre-approval`, optional `BlockInstantBooking`).
- **Special offers** — `client.V1.Conversations[id].SpecialOffers.PostAsync(...)`, `.SpecialOffers[offerId].GetAsync()` / `.DeleteAsync()` (`POST`/`GET`/`DELETE /v1/conversations/{id}/special-offers[/{offerId}]`), plus `client.V1.Channels.Airbnb.Offers.GetAsOffersGetResponseAsync(q => q.QueryParameters.OfferId = ...)`.
- **Booking requests** — `client.V1.Reservations[id].Accept.PostAsync()` / `.Decline.PostAsync(body)` (`POST /v1/reservations/{id}/accept|decline`).
- **Message attachments** — `SendMessageRequest.Attachments` (1–5 `SendMessageAttachment`s by public `https://` URL) on `client.V1.Conversations[id].Messages.PostAsync`; the response carries `SentAttachment`s.
- **Webhooks** — `WebhookEventType` gains `reservation.request.created`, `reservation.request.updated`, `inquiry.created`, `inquiry.updated`; models `ReservationRequestCreatedEvent`, `ReservationRequestUpdatedEvent`, `InquiryCreatedEvent`, `InquiryUpdatedEvent`, `InquiryWebhookObject`.
- `Reservation` gains `StatusDetail` (`request_expired`) and `RespondBy`.

### Changed
- Several existing Airbnb endpoints now declare typed responses and parameters in the spec, so their builders changed: `Channels.Airbnb.Messaging[threadId].Messages.GetAsync` takes `Cursor`/`All` query parameters and returns `MessagesResponse` (the previous `MessageListResponse` shape is `GetAsMessagesGetResponseAsync`); `Messaging[threadId].Messages.PostAsync`, `Offers.PostAsync`/`DeleteAsync` and `Reservations[code].PostAsync` now return typed responses instead of `Task`; `Reservations[code].PostAsync` takes a `WithCodePostRequestBody`.

## [0.2.12] - 2026-09-18

### Added
- **Regenerated against the live spec (175 → 191 operations, 133 paths).** 16 new operations, nothing removed.
- **Airbnb listing content write surface** — full read/write control of a listing's Airbnb-side content, under `client.V1.Channels.Airbnb.Listings[id]`:
  - `BookingSettings` (`GET`/`PUT`) — instant book, advance notice, booking window, check-in/check-out windows, preparation time, and cancellation policy including `nonRefundable` and `shortStayPolicy`.
  - `Details` (`GET`/`PUT`) — property type (category + group), room type, person capacity, bedrooms/beds/bathrooms, check-in option (`category` + `instruction`), and quiet hours. Responses carry `lockedFields` — attributes Airbnb won't let this listing change.
  - `Permits` (`GET`/`PUT`) — permit answers, with a `cached`/`cached.permitData` shape for previously-submitted values.
  - `SafetyDisclosures` (`GET`/`PUT`).
  - `Photos.PatchAsync` — update photo metadata (caption, category, room) without re-uploading; `Photos.Order.PutAsync` — reorder the gallery; `Photos.Cover.PutAsync` — set the cover photo.
  - `Rooms.PutAsync` — update an existing room (beds, room type, room amenities), alongside the existing `Rooms.PostAsync` create.
  - `Amenities.PutAsync` — bulk-write amenities and accessibility amenities.
  - `Descriptions.PutAsync` — per-locale content writes now return `blockedFields` (fields Airbnb dropped as locked) distinct from a clean `[]`.
- **`AirbnbAlterationsItemRequestBuilder.Cancel.PostAsync`** — `POST /v1/channels/airbnb/alterations/{id}/cancel`.
- **`ListingsItemRequestBuilder.Pull.Airbnb.PostAsync`** — `POST /v1/listings/{id}/pull/airbnb`, optionally scoped to one connection via `AirbnbConnectionId` (`ListingPullAirbnbRequest`) when a listing carries several Airbnb connections.
- **`?include=thumbnail`** now supported on both listing lists — `GET /v1/listings` and `GET /v1/channels/airbnb/listings` — guaranteeing `thumbnailUrl` on every row, including reduced inactive ones; combine with `?include=content,thumbnail`.
- **`AirbnbConnection`** gains `SyncCategory`, `Writable`, `LockedFields`, `AccountId`, `AccountName`, `HostName`.
- **`AirbnbDataFreshness.Accounts`** (`List<AirbnbAccountFreshness>`) — per-account freshness breakdown.
- **`Reservation.CheckInTime` / `CheckOutTime`**.
- **New error code `listing_not_api_connected`** — the existing Airbnb error family now also covers the new content-write routes.
- **`AirbnbPublishResult`** — typed publish outcome (`Published`, `Sections`, `Errors` as `List<PublishSectionError>`, `LockedFields`, `Reason`) for a publish that Airbnb applies as up to eight independent, individually-failable sections.

### Changed (BREAKING)
- **`Listings.Item.Publish.Airbnb.PostAsync` return type** changed from `Models.ListingPublishResponse` to the new `Models.ListingPublishAirbnbResponse`. `ListingPublishResponse` is unchanged and still used by `Listings.Item.Publish.Booking`.
- **`Channels.Airbnb.Alterations.PostAsync`** — request body type renamed from the nested `Alterations.AlterationsPostRequestBody` to the shared `Models.AirbnbAlterationCreateRequest`, and the return type changed from `Task` (void) to `Task<AirbnbAlteration>`.
- **`Channels.Airbnb.Listings.Item.PostAsync`** (listing state action: `delete`/`push`/`publish`/`force`) return type changed from raw `Stream` to a typed composed response (`AirbnbListingLifecycleResponse` / member types) — Kiota keeps the old `PostAsync` signature as `[Obsolete]` and adds `PostAsListingsPostResponseAsync` as the preferred typed call.

## [0.2.11] - 2026-09-15

### Added
- **Regenerated against the live spec (174 → 175 operations).**
- **Bulk listing status** — `client.V1.Listings.Status.PostAsync(ListingStatusBatchRequest)` (`POST /v1/listings/status`). Activate or deactivate up to 500 listings in one all-or-nothing call; returns `ListingStatusBatchResponse` (`Active`, `Updated`, `Unchanged`).
- **Disconnect one account** — `client.V1.Connect[provider].DeleteAsync(c => c.QueryParameters.AccountId = "...")` sends the optional `accountId` query param (required when a workspace has more than one account for the provider). The account's listings are deactivated, not deleted.
- `ConnectStatus.Accounts` (`ConnectStatus_accounts`) on `GET /v1/connect/{provider}` — every Airbnb account the workspace has connected.
- New `403 listing_inactive` error response, declared on 83 operations.
- Airbnb calendar operations gain `BusySubtype`; `AirbnbPricingWriteRequest.ModelType` is now an enum.

### Changed
- **`V1.Connect[provider].DeleteAsync` now returns a typed response** (`Disconnected`, `Provider`, `AccountId`, `ListingsDeactivated`) instead of `Stream`, and its configuration lambda takes `WithProviderItemRequestBuilderDeleteQueryParameters`. Callers that consumed the raw `Stream` need updating.
- Lists default to active listings: `GET /v1/listings` accepts `status=active|inactive|archived|all`, `GET /v1/properties` accepts `status=active|inactive|all`. Inactive rows carry identity fields only; reading or writing an inactive listing returns `403 listing_inactive`.
- Airbnb calendar writes (`PUT .../pricing`, `PUT .../availability`) validate more strictly (unknown fields such as `price` are refused with `422 invalid_params`) and declare new errors: `422 airbnb_rejected`, `403 connection_reauth_required`, `429 airbnb_rate_limited`.
- Sending `accessType` to `POST /v1/connect/airbnb` now locks the consent screen to that tier; omit it to let the host choose.

### Deprecated
- Booking.com webhooks endpoints (`GET`/`POST`/`DELETE /v1/channels/booking/webhooks`) are deprecated and always return `403`.

## [0.2.10] - 2026-09-11

### Fixed
- **Regenerated against 19 schema corrections merged into the live spec.** Path/operation inventory unchanged (124 paths / 174 operations) — only shapes changed:
  - **10 fields renamed snake_case → camelCase**, matching what the live API actually serializes: `AirbnbDataFreshness.dataFreshness`/`fixUrl`/`lastSyncedAt`, `AirbnbConnectionSummary.fixUrl`, `Pagination.nextCursor`/`hasMore`, `UsageSummary`/`UsageTier` fields `monthlyRequests`, `dailyAiRequests`, `dailyAi`, `dynamicPricingListings`, `resetsAt`.
  - **3 list responses collapsed from `{data, pagination}` envelopes to bare arrays** — `BookingPropertyListResponse`, `BookingConversationListResponse`, `VrboListingListResponse` are gone; `PropertiesRequestBuilder.GetAsync`, `MessagingRequestBuilder.GetAsync`, and `ListingsRequestBuilder.GetAsync` (Vrbo) now return `List<T>` directly.
  - **4 `id` fields changed integer → string**: `AirbnbAlteration.Id`/`ReservationId`, `AirbnbConnection.Id`, `AirbnbListing.ListingId`.
  - **`Property.Latitude`/`Longitude` changed number → string.**
- `scripts/check-spec-freshness.py` now compares schema shapes (not just path/operation counts) and gates CI on drift.

## [0.2.9] - 2026-09-11

### Added
- **Four new write operations**, regenerated from the live spec (170 → 174 operations, path count unchanged — new methods on existing paths): `POST /v1/guests` (`GuestsRequestBuilder.PostAsync`, find-or-create with contact normalisation), `POST /v1/reservations` (`ReservationsRequestBuilder.PostAsync`, creates a reservation plus guest/thread/dashboard-item/calendar-block/automations fan-out), `PATCH /v1/reservations/{id}` (`ReservationsItemRequestBuilder.PatchAsync`), `POST /v1/conversations/{id}/messages` (`MessagesRequestBuilder.PostAsync`). New request/response models: `GuestCreateRequest`, `GuestCreateResponse`, `ReservationCreateRequest`, `ReservationCreateResponse`, `ReservationUpdateRequest`, `ReservationUpdateResponse`, `SendMessageRequest`, `SendMessageResponse`, plus their nested enum/sub-object types.

## [0.2.8] - 2026-09-11

### Fixed
- **Regenerated against the live spec (89 → 124 paths).** The client was badly behind: it advertised ten `/api/studio/*` operations for a different product on a different host (all 404 on `api.repull.dev`), plus four stubs that return `501`/`404` (`POST /v1/ai`, `POST /v1/channels/airbnb/sync`, `POST /v1/channels/booking/sync`, `GET /v1/channels/vrbo/listings/{id}/pricing`). All fourteen are gone from the generated client — verified zero `Studio*` types/builders and zero references to the four stub route segments. Added the 49 paths that were missing, bringing the SDK's surface in line with the live API (availability batch writes, Airbnb alterations, PMS connect-credentials endpoints, health checks, listing photos, quotes, review replies, and more — see the regenerated `V1/` request builders for the full list).

### Notes
- Regeneration required two upstream spec fixes (both landed in `repull-api`, not yet deployed as of this release): a dangling `$ref` to a nonexistent `ValidationError` response component on 14 paths, and a missing `id` path parameter declaration on `/v1/reviews/{id}/reply`. Neither changes the path set — `openapi/v1.json` in this repo is still byte-identical to what `api.repull.dev` serves today.
- Dropped `sk_test_`/sandbox mentions from the README and `RepullClientFactory.cs` doc comment — the sandbox no longer exists; use `sk_live_*`.

## [0.2.5] - 2026-06-25

### Added
- **Booking.com hosted connect flow.** `POST /v1/connect/{provider}` with `provider=booking` now accepts `redirectUrl` (no `accessType`) and returns a hosted `url` — send the user there to designate FantasticStay in their Booking.com Extranet and paste their Hotel ID. Same response shape as Airbnb (`url`, `sessionId`, `expiresAt`). The `WithProviderPostRequestBody.RedirectUrl` doc now covers both Airbnb and Booking.com.
- **`Property.Channels` array.** `GET /v1/properties` responses now include `channels` on each `Property` — the OTAs/channels the property is actively published on (e.g. `airbnb`, `booking`, `vrbo`). Empty array when the property has no active channel links.
- **`channel` query parameter on `GET /v1/properties`.** Filter to properties with an active link on a given OTA/channel. New `GetChannelQueryParameterType` enum (`Airbnb`, `Booking`, `Vrbo`); omit to include every channel.

## [0.2.4] - 2026-06-24

### Added
- **`messaging` Airbnb Connect access scope** — `POST /v1/connect/airbnb` now accepts `accessType: "messaging"` (read + send guest messages, no property management). Unlike `full_access`, the messaging scope grants read scopes plus message read/send but NOT the exclusive property-management scope, so it can coexist with another app (e.g. an existing PMS) that already holds property management on the same Airbnb account. The `WithProviderPostRequestBody_accessType` enum gains a `Messaging` member.

## [0.2.3] - 2026-05-15

### Added
- **`listings_limit_exceeded` (402) coverage.** The API now returns `402 Payment Required` with `error.code = "listings_limit_exceeded"` when a customer is over their tier's active-listing cap (free=5, starter=50, custom=unlimited). Unlike 429, this is NOT a "wait and retry" condition — `Retry-After` is not set. Recovery paths: `DELETE` listings to fall under the cap, or upgrade at `repull.dev/dashboard/billing`. `/v1/health`, `/v1/usage/*`, and any `DELETE` are exempt. The 402 envelope mirrors `rate_limit_exceeded` and adds `tier`, `limit`, `active_listings`, `upgrade_url`. Tracks repull-api PR #66.
- **`Listing.Content` and `Listing.Details` properties** populated when caller passes `?include=content` / `?include=details`. Sourced from `listings_descriptions` (en locale) and `listings_details` respectively. Field `null` = no row stored; absent = caller did not opt in. (Catch-up regen for repull-api PRs #59 and #61, originally shipped only to other SDKs in 0.2.2.)
- **`ListingDetails` model.** New schema for the structured details payload returned by `?include=details`.

## [0.2.0] - 2026-05-03

### Changed (BREAKING)
- **All ID fields are now string-typed across the entire SDK.** The OpenAPI spec
  was tightened to match the live API: `Reservation.Id`, `Reservation.ListingId`,
  `Reservation.GuestId`, and equivalent fields on related models are now `string?`
  instead of `int?`. Update any callers that did `r.Id.HasValue` /
  `r.Id.Value.ToString()` to use `r.Id` directly. The `Reservation.IdString`
  back-compat alias is retained but deprecated — prefer `Id` in new code.
- **Pagination canonical envelope.** All list endpoints now return
  `{ data: [...], pagination: { nextCursor, hasMore, total? } }`. Required
  fields on `Pagination` are `nextCursor` (nullable string) + `hasMore`
  (boolean). `total` is present when `?include_total=true` (the default).
- **`POST /v1/connect/airbnb` response field rename**: `oauthUrl` → `url`
  on `ConnectSession`. Update callers reading the OAuth redirect URL.
- **`/v1/markets` response shape**: top-level `markets` array → `data`,
  `total_in_filter` → `total` (under the `pagination` envelope).
- **`/v1/reviews/{id}` returns a bare `Review` object** (no envelope), aligning
  with the rest of the detail endpoints.
- **`/v1/channels/airbnb/*` list endpoints now use the canonical
  `{ data, pagination }` envelope** instead of bespoke per-endpoint shapes.
- All field names are camelCase on the wire (PascalCase in C# via Kiota's
  `JsonPropertyName` attributes); verify any hand-rolled JSON code paths.

### Added
- Self-documenting `Error` shape: every error response now includes
  `error.code`, `error.message`, `error.docsUrl`, `error.support.{email,url}`,
  and per-error `requestId` for support escalation.
- Rate-limit response headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`,
  `X-RateLimit-Reset`) declared on all endpoints.
- `X-Schema` request header declared on additional detail endpoints (parity
  with the v0.1.2 list-endpoint additions).
- New detail endpoints across reservations, listings, guests, conversations,
  reviews, channels, and markets domains — see the OpenAPI spec at
  https://api.repull.dev/openapi.json for the full surface.
- Workspace API keys now have a `keyPrefix` field (`sk_live_…` / `sk_test_…`)
  for safe display in dashboards.

### Migration

```csharp
// Before (v0.1.x) — int IDs
int? rid = r.Id;
string idText = r.Id?.ToString() ?? "";

// After (v0.2.0) — string IDs
string? idText = r.Id;            // already a string
string? listingId = r.ListingId;  // also a string now
string? guestId = r.GuestId;      // also a string now

// Before — Connect Airbnb response
var oauth = session.OauthUrl;

// After
var oauth = session.Url;

// Before — Markets list
foreach (var m in resp.Markets) { /* ... */ }
int? totalCount = resp.TotalInFilter;

// After — canonical envelope
foreach (var m in resp.Data) { /* ... */ }
int? totalCount = resp.Pagination?.Total;
```

Regenerated against the latest `https://api.repull.dev/openapi.json` via Kiota 1.31.1.

## [0.1.2] - 2026-05-02

### Added
- **Custom field-mapping schemas** — 5 new endpoints under `/v1/schema/custom`:
  - `POST /v1/schema/custom` — create a workspace-scoped schema
  - `GET /v1/schema/custom` — list schemas
  - `GET /v1/schema/custom/{id}` — fetch a single schema
  - `PATCH /v1/schema/custom/{id}` — update a schema
  - `DELETE /v1/schema/custom/{id}` — hard-delete a schema
- **8 new model types** generated from the spec:
  `CustomSchema`, `CustomSchemaSummary`, `CustomSchemaCreate`, `CustomSchemaCreateResponse`,
  `CustomSchemaUpdate`, `CustomSchemaListResponse`, `CustomSchemaDeleteResponse`,
  `CustomSchemaMappings`.
- **`X-Schema` request header** is now declared on all read endpoints
  (`reservations`, `guests`, `conversations`, `reviews`, `listings`).
  Pass `X-Schema: <name>` to reshape the response payload to a custom schema.

### Changed (BREAKING)
- **`Reservation` shape aligned with the live API** — list-row and detail responses
  now return the same shape, and the SDK type matches:
  - Removed: `GuestFirstName`, `GuestLastName`, `GuestEmail`, `GuestPhone`, `GuestCount`,
    `PropertyId`, `Provider`.
  - Added: `GuestDetails` (raw per-channel guest payload), `GuestId` (Repull guest ID),
    `GuestName` (pre-resolved display name), `ListingId`, `CreatedAt`.
  - `TotalPrice` is now `string` (decimal-as-string, precision 10/scale 2) instead of `double?`,
    to preserve precision across mixed-currency totals.
  - `Platform` documented as nullable on legacy rows.
- Regenerated against the latest `https://api.repull.dev/openapi.json` via Kiota 1.31.1.

### Migration

```csharp
// Before (v0.1.1)
var firstName = r.GuestFirstName;
var email     = r.GuestEmail;
var price     = r.TotalPrice; // double?

// After (v0.1.2)
var displayName = r.GuestName;                      // pre-resolved "First Last"
var firstName   = r.GuestDetails?.FirstName;        // raw channel payload
var email       = r.GuestDetails?.Email;
var price       = r.TotalPrice;                     // string ("123.45")
var asDecimal   = decimal.Parse(r.TotalPrice ?? "0",
                      System.Globalization.CultureInfo.InvariantCulture);
```

## [0.1.1] - 2026-04-XX

- Conversations, Guests, Reviews surfaces.
- Cursor-paginated reservations.

## [0.1.0] - 2026-04-XX

- Initial public release.
