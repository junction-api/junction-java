## 4.0.0 - 2026-12-23
### Breaking Changes
* **`CheckoutClient` and `RawCheckoutClient` addendum methods** — `createAddendum()`, `updateAddendum()`, `submitAddendum()`, and `archiveAddendum()` removed from both sync and async clients along with their request model classes (`CreateCheckoutAddendumBody`, `UpdateCheckoutAddendumBody`, `SubmitAddendumCheckoutRequest`, `ArchiveAddendumCheckoutRequest`); migrate to the replacement addendum APIs.
* **`CheckoutSession.Builder`** — a new required `TaxAmountMinorStage` is inserted between `PayBeforeStage` and `_FinalStage` in the staged builder chain; add `.taxAmountMinor(value)` after `.payBefore(…)` before calling terminal build methods.
### Added
* **`CheckoutSession.getLineItems()` and `CheckoutSession.getTaxAmountMinor()`** — checkout sessions now expose an ordered list of quote line items and the sales-tax amount in minor units (cents).
* **`IClientFacingOrder`** — new interface implemented by `ClientFacingOrder` and `ClientFacingUnassignedOrderChangedData`, enabling polymorphic handling of assigned and unassigned order types.
* **`GetOrdersLabTestsRequest.sampleId`** — new optional filter field for exact, case-insensitive sample ID lookups when listing orders.
* **`ClientFacingAppointment.requiresBookedAddress`** — new optional boolean field indicating whether a booked address is required; accessible via `getRequiresBookedAddress()` and three `requiresBookedAddress()` builder overloads.

## 3.0.0 - 2026-12-18

### Added

* **Test-kit fulfillment** — added sync and async clients for creating, retrieving, listing, and cancelling fulfillments and listing their orders, with models and webhook events for unregistered test kits.
* **Unassigned order lifecycle** — added assigned and unassigned order webhook variants so orders created before registration can be represented without user identifiers.
* **Lab operations** — added methods for clinical reports, collection instructions, ABNs, labels, requisitions, result files, order communications, promotions, test version history, phlebotomy cancellation reasons, unmatched-result activity and physicians, and organization-template resolution.
* **Typed service errors** — added `ConflictError`, `InternalServerError`, and `ServiceUnavailableError`.
* **Historical-pull progress** — added in-progress webhook models for supported timeseries resources.

### Changed

* **Orders awaiting registration** — `ClientFacingOrder.userId` is now optional and returns `Optional.empty()` until an unregistered test-kit order is assigned to a user.
* **Order webhook typing** — `ClientFacingOrderChanged` now represents assigned and unassigned variants. Assigned-order webhook payloads retain their existing fields; inspect the event variant before reading user identifiers.
* **Unmatched results** — `LabTestsClient.getUnmatchedResult()` now returns `UnmatchedResult`; the model adds physician, lab-account, critical-review, activity, accession-number, and collection-date details.
* **Returned lab data** — lab-test, communication-settings, lab-account, and team lab-account responses include newly required metadata fields.

### Removed

* **Unmatched-result staleness flag** — removed `UnmatchedResult.isStale`; use the result's current review and activity state.

### Beta

* **Checkout payments** — replaced payment `method` with `flow` and moved hosted-checkout URLs and PaymentIntent secrets into a payment handoff. Added patient-experience and shared-payment-token controls, receipt URLs, and appointment and payee details.
* **Checkout quotes** — replaced quote-level collection and pricing fields with condition-keyed `variants`, added `labAccountId`, and narrowed `orderSet` to a discriminated single-lab-test order set.


## 2.0.0 - 2026-09-24

### Added

* **Order tracking** — added sync and async `getOrderTracking()` methods, tracking models, and an order-tracking webhook model.
* **Test-kit idempotency** — added optional idempotency controls when creating a test-kit order.
* **Result and status details** — added stale-result indicators and expanded order-status values.
* **Horizon AI device reliability** — added reliability columns for query selection, grouping, and aggregate expressions.

### Changed

* **Pricing conditions** — `PricingModifierMarkerPricingConditions.keys` is now required; callers building this model must supply it.

### Removed

* **Legacy timeseries methods** — removed the non-grouped `vitals` methods (including `steps()` and `heartrate()`) and their request classes. Use the corresponding `*Grouped()` methods and handle their paginated grouped responses.
* **Hypnogram timeseries** — removed `hypnogram()`, `hypnogramGrouped()`, their models, and the sleep-stream hypnogram field. Use sleep-cycle summaries and events.
* **Deprecated event fields** — removed `ClientFacingSource.name`, `logo`, and `slug`; `ProviderConnectionCreated.source`; and `HistoricalPullCompleted.isFinal`. Use source context, `ProviderConnectionCreated.provider`, and the completed event itself.

### Beta

* **Checkout** — added sync and async clients for quotes and checkout sessions, with checkout webhook models and the `upfront_payment` billing value.
* **Order-set pricing estimates** — added sync and async `estimateOrderSetPricing()` methods and pricing models.

## 1.3.0 - 2026-08-14

### Added

* **Orderable-test search** — added sync and async `CompendiumClient.searchOrderableTests()` methods and the related request and response models.
* **Unmatched lab-result management** — added sync and async methods for listing, testing, reviewing, accepting, and resolving unmatched results, together with match-review webhook models.
* **Lab-test pricing** — added pricing models and optional `includePricing` and `labAccountId` request fields.
* **Provider and lab coverage** — added Google Health provider and OAuth values and the MTL lab value.
* **Lab metadata** — added optional source interpretation, lab logo URL, and lab-location website fields.

### Changed

* **HTTP reliability** — added configurable retry jitter, per-request retry overrides, and decompression for encoded responses.

### Beta

* **Aggregate and lab-report states** — added the result-table resource and processing-error parsing state without affecting the stable-surface SemVer calculation.

## 1.2.0 - 2026-06-05
### Added
* **`AlignExpr`** — new public symbol
* **`AlignExprCarry`** — new public symbol
* **`CarryBackwardExpr`** — new public symbol
* **`CarryForwardExpr`** — new public symbol
* **`CarryNearestExpr`** — new public symbol
### Changed
* **`Query`** — new optional field(s): align
### Beta
* **`LabReportResult`** — field(s) removed: isSensitive
* **`LabReportResultIsSensitive`** — public symbol removed
* **`LabReportResultSensitivity`** — new public symbol
* **`ParsingJobFailureReason`** — model changed (backwards-compatible)

## 1.1.0 - 2026-05-27
* ## [1.1.0] - 2025
### Added
* **`updateOrder()`** — new method on `LabTestsClient` and `AsyncLabTestsClient` to update a modifiable order's scheduled activation date via a PATCH request to `v3/order/{orderId}`.
* **`UpdateOrderBody`** — new request class with an optional `activate_by` field, supporting `Optional<String>` and `Nullable<String>` builder overloads for clearing or setting the scheduled dispatch date.
* **`PatchOrderCommunicationSettingsBody`** and **`PatchOrderCommunicationSettingsResponse`** — new types for managing order SMS communication settings.
* **`GetOrderCommunicationSettingsResponse`** — new response type exposing `orderId` and `smsEnabled` fields for order communication settings.
* **`LabReportResult.isSensitive`** and **`LabReportResult.loincMatchStatus`** — new optional fields with corresponding enums `LabReportResultIsSensitive` and `LabReportResultLoincMatchStatus` for richer lab result metadata.

## 1.0.1 - 2026-05-07
* fix: fix request field serialization across all request types
* Previously, required fields like `start_date`, `zip_code`, `lab_id`,
* `user_id`, `collection_date`, and `lab` were annotated with `@JsonIgnore`,
* causing them to be omitted from serialized request bodies. Optional fields
* (`end_date`, `provider`, `cursor`, `next_cursor`, etc.) also lacked proper
* `@JsonProperty` bindings and `NullableNonemptyFilter` handling.
* This fix ensures all request fields are correctly serialized when making
* API calls, resolving silent data-loss bugs where required parameters were
* never sent to the server.
* Key changes:
* Replace `@JsonIgnore` with `@JsonProperty` on required fields across all request classes (activity, body, sleep, vitals, lab tests, link, meal, menstrual cycle, etc.)
* Add private `@JsonProperty`-annotated accessors with `NullableNonemptyFilter` for all optional (`Optional<T>`) fields to ensure correct conditional serialization
* Import `NullableNonemptyFilter` and `JsonProperty` in all affected request classes
* 🌿 Generated with Fern

## 1.0.0 - 2026-05-06
* Initial SDK generation
* 🌿 Generated with Fern
