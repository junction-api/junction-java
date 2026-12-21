# Reference
## Link
<details><summary><code>client.link.listBulkOps() -> BulkOpsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().listBulkOps(
    ListBulkOpsLinkRequest
        .builder()
        .nextCursor("next_cursor")
        .pageSize(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nextCursor:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.bulkImport(request) -> BulkImportConnectionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().bulkImport(
    BulkImportConnectionsBody
        .builder()
        .provider(OAuthProviders.OURA)
        .connections(
            Arrays.asList(
                ConnectionRecipe
                    .builder()
                    .userId("user_id")
                    .accessToken("access_token")
                    .refreshToken("refresh_token")
                    .providerId("provider_id")
                    .expiresAt(1)
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**connections:** `List<ConnectionRecipe>` 
    
</dd>
</dl>

<dl>
<dd>

**waitForCompletion:** `Optional<Boolean>` 


Whether or not the endpoint should wait for the Bulk Op to complete before responding.

When `wait_for_completion` is enabled, the endpoint may respond 200 OK if the Bulk Op takes less than 20 seconds to complete.

Otherwise, the endpoint always responds with 202 Created once the submitted data have been enqueued successfully. You can use
the [List Bulk Ops](https://docs.junction.com/api-reference/link/list-bulk-ops) endpoint to inspect the progress of the Bulk Op.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.bulkTriggerHistoricalPull(request) -> Object</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().bulkTriggerHistoricalPull(
    BulkTriggerHistoricalPullBody
        .builder()
        .provider(OAuthProviders.OURA)
        .userIds(
            Arrays.asList("user_ids")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userIds:** `List<String>` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**waitForCompletion:** `Optional<Boolean>` 


Whether or not the endpoint should wait for the Bulk Op to complete before responding.

When `wait_for_completion` is enabled, the endpoint may respond 200 OK if the Bulk Op takes less than 20 seconds to complete.

Otherwise, the endpoint always responds with 202 Created once the submitted data have been enqueued successfully. You can use
the [List Bulk Ops](https://docs.junction.com/api-reference/link/list-bulk-ops) endpoint to inspect the progress of the Bulk Op.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.bulkExport(request) -> BulkExportConnectionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().bulkExport(
    BulkExportConnectionsBody
        .builder()
        .provider(OAuthProviders.OURA)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userIds:** `Optional<List<String>>` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**nextToken:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.bulkPause(request) -> Object</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().bulkPause(
    BulkPauseConnectionsBody
        .builder()
        .provider(OAuthProviders.OURA)
        .userIds(
            Arrays.asList("user_ids")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userIds:** `List<String>` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.token(request) -> LinkTokenExchangeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Endpoint to generate a user link token, to be used throughout the Junction
link process. The Junction link token is a one time use token, that
expires after 10 minutes. If you would like Junction Link widget to launch
with a specific provider, pass in a provider in the body. If you would
like to redirect to a custom url after successful or error connection,
pass in your own custom redirect_url parameter.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().token(
    LinkTokenExchange
        .builder()
        .userId("user_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` — User id returned by Junction create user request. This id should be stored in your database against the user and used for all interactions with the Junction API.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<Providers>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**redirectUrl:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**filterOnProviders:** `Optional<List<Providers>>` 

An allowlist of providers dictating what Junction Link Widget should show to the end user.
If unspecified, all linkable providers are shown.

This has no effect on programmatic Junction Link API usage.
    
</dd>
</dl>

<dl>
<dd>

**onError:** `Optional<String>` 

By default, Junction Link Widget input forms for password and email providers have in-built error handling.

Specifying `on_error=redirect` disables this Junction Link Widget UI behaviour — it would
instead redirect to your `redirect_url`, with Link Error parameters injected.

This has no effect on OAuth providers — they always redirect to your `redirect_url`. This also has
no effect on programmatic Junction Link API usage.
    
</dd>
</dl>

<dl>
<dd>

**onClose:** `Optional<String>` 

By default, Junction Link Widget closes the window or tab when the user taps the Close button.

Specifying `on_close=redirect` would change the Close button behaviour to redirect to your `redirect_url`
with the `user_cancelled` error specified.

This has no effect on programmatic Junction Link API usage.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.codeCreate() -> VitalTokenCreatedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generate a token to invite a user of Junction mobile app to your team
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().codeCreate(
    CodeCreateLinkRequest
        .builder()
        .userId("user_id")
        .expiresAt(OffsetDateTime.parse("2024-01-15T09:30:00Z"))
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**expiresAt:** `Optional<OffsetDateTime>` — When the link code should expire. Defaults to server time plus 1 hour.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.generateOauthLink(oauthProvider) -> Source</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint generates an OAuth link for oauth provider
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().generateOauthLink(
    OAuthProviders.OURA,
    GenerateOauthLinkLinkRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**oauthProvider:** `OAuthProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.connectPasswordProvider(provider, request) -> ProviderLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are password based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().connectPasswordProvider(
    PasswordProviders.WHOOP,
    IndividualProviderData
        .builder()
        .username("username")
        .password("password")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `PasswordProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**username:** `String` — Username for provider
    
</dd>
</dl>

<dl>
<dd>

**password:** `String` — Password for provider
    
</dd>
</dl>

<dl>
<dd>

**region:** `Optional<Region>` — Provider region to authenticate against. Only applicable to specific providers. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.completePasswordProviderMfa(provider, request) -> ProviderLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are password based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().completePasswordProviderMfa(
    PasswordProviders.WHOOP,
    CompletePasswordProviderMfaBody
        .builder()
        .mfaCode("mfa_code")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `PasswordProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**mfaCode:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.connectEmailAuthProvider(provider, request) -> Object</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are email based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().connectEmailAuthProvider(
    "freestyle_libre",
    EmailProviderAuthLink
        .builder()
        .email("email")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**email:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**emailProviderAuthLinkProvider:** `Optional<Providers>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**region:** `Optional<Region>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.getAllProviders() -> List&amp;lt;SourceLink&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET List of all available providers given the generated link token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().getAllProviders(
    GetAllProvidersLinkRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vitalLinkToken:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.connectDemoProvider(request) -> DemoConnectionStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST Connect the given Junction user to a demo provider.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.link().connectDemoProvider(
    DemoConnectionCreationPayload
        .builder()
        .userId("user_id")
        .provider(DemoProviders.APPLE_HEALTH_KIT)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` — Junction user ID
    
</dd>
</dl>

<dl>
<dd>

**provider:** `DemoProviders` — Demo provider. For more information, please check out our docs (https://docs.junction.com/wearables/providers/test_data) ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Electrocardiogram
<details><summary><code>client.electrocardiogram.get(userId) -> ClientFacingElectrocardiogramResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get electrocardiogram summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.electrocardiogram().get(
    "user_id",
    GetElectrocardiogramRequest
        .builder()
        .startDate("start_date")
        .endDate("end_date")
        .provider("provider")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SleepCycle
<details><summary><code>client.sleepCycle.get(userId) -> ClientSleepCycleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get sleep cycle for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.sleepCycle().get(
    "user_id",
    GetSleepCycleRequest
        .builder()
        .startDate("start_date")
        .endDate("end_date")
        .provider("provider")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Profile
<details><summary><code>client.profile.get(userId) -> ClientFacingProfile</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get profile for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.profile().get(
    "user_id",
    GetProfileRequest
        .builder()
        .provider("provider")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.profile.getRaw(userId) -> RawProfile</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw profile for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.profile().getRaw(
    "user_id",
    GetRawProfileRequest
        .builder()
        .provider("provider")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Devices
<details><summary><code>client.devices.getRaw(userId) -> RawDevicesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Devices for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.devices().getRaw(
    "user_id",
    GetRawDevicesRequest
        .builder()
        .provider("provider")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Activity
<details><summary><code>client.activity.get(userId) -> ClientActivityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get activity summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.activity().get(
    "user_id",
    GetActivityRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.activity.getRaw(userId) -> RawActivityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw activity summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.activity().getRaw(
    "user_id",
    GetRawActivityRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Workouts
<details><summary><code>client.workouts.get(userId) -> ClientWorkoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get workout summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.workouts().get(
    "user_id",
    GetWorkoutsRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workouts.getRaw(userId) -> RawWorkoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw workout summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.workouts().getRaw(
    "user_id",
    GetRawWorkoutsRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workouts.getByWorkoutId(workoutId) -> ClientFacingStream</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.workouts().getByWorkoutId(
    "workout_id",
    GetByWorkoutIdWorkoutsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workoutId:** `String` — The Junction ID for the workout
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sleep
<details><summary><code>client.sleep.get(userId) -> ClientSleepResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get sleep summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.sleep().get(
    "user_id",
    GetSleepRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sleep.getRaw(userId) -> RawSleepResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw sleep summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.sleep().getRaw(
    "user_id",
    GetRawSleepRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sleep.getStreamBySleepId(sleepId) -> ClientFacingSleepStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Sleep stream for a user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.sleep().getStreamBySleepId(
    "sleep_id",
    GetStreamBySleepIdSleepRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sleepId:** `String` — The Junction Sleep ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Body
<details><summary><code>client.body.get(userId) -> ClientBodyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Body summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.body().get(
    "user_id",
    GetBodyRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.body.getRaw(userId) -> RawBodyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw Body summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.body().getRaw(
    "user_id",
    GetRawBodyRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Meal
<details><summary><code>client.meal.get(userId) -> ClientFacingMealResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get user's meals
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.meal().get(
    "user_id",
    GetMealRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## MenstrualCycle
<details><summary><code>client.menstrualCycle.get(userId) -> MenstrualCycleResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.menstrualCycle().get(
    "user_id",
    GetMenstrualCycleRequest
        .builder()
        .startDate("start_date")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Vitals
<details><summary><code>client.vitals.workoutSwimmingStrokeGrouped(userId) -> GroupedWorkoutSwimmingStrokeResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().workoutSwimmingStrokeGrouped(
    "user_id",
    WorkoutSwimmingStrokeGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.workoutDistanceGrouped(userId) -> GroupedWorkoutDistanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().workoutDistanceGrouped(
    "user_id",
    WorkoutDistanceGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.heartRateRecoveryOneMinuteGrouped(userId) -> GroupedHeartRateRecoveryOneMinuteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().heartRateRecoveryOneMinuteGrouped(
    "user_id",
    HeartRateRecoveryOneMinuteGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.waistCircumferenceGrouped(userId) -> GroupedWaistCircumferenceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().waistCircumferenceGrouped(
    "user_id",
    WaistCircumferenceGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.leanBodyMassGrouped(userId) -> GroupedLeanBodyMassResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().leanBodyMassGrouped(
    "user_id",
    LeanBodyMassGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.bodyMassIndexGrouped(userId) -> GroupedBodyMassIndexResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().bodyMassIndexGrouped(
    "user_id",
    BodyMassIndexGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.basalBodyTemperatureGrouped(userId) -> GroupedBasalBodyTemperatureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().basalBodyTemperatureGrouped(
    "user_id",
    BasalBodyTemperatureGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.handwashingGrouped(userId) -> GroupedHandwashingResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().handwashingGrouped(
    "user_id",
    HandwashingGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.daylightExposureGrouped(userId) -> GroupedDaylightExposureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().daylightExposureGrouped(
    "user_id",
    DaylightExposureGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.uvExposureGrouped(userId) -> GroupedUvExposureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().uvExposureGrouped(
    "user_id",
    UvExposureGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.fallGrouped(userId) -> GroupedFallResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().fallGrouped(
    "user_id",
    FallGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.inhalerUsageGrouped(userId) -> GroupedInhalerUsageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().inhalerUsageGrouped(
    "user_id",
    InhalerUsageGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.peakExpiratoryFlowRateGrouped(userId) -> GroupedPeakExpiratoryFlowRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().peakExpiratoryFlowRateGrouped(
    "user_id",
    PeakExpiratoryFlowRateGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.forcedVitalCapacityGrouped(userId) -> GroupedForcedVitalCapacityResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().forcedVitalCapacityGrouped(
    "user_id",
    ForcedVitalCapacityGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.forcedExpiratoryVolume1Grouped(userId) -> GroupedForcedExpiratoryVolume1Response</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().forcedExpiratoryVolume1Grouped(
    "user_id",
    ForcedExpiratoryVolume1GroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.wheelchairPushGrouped(userId) -> GroupedWheelchairPushResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().wheelchairPushGrouped(
    "user_id",
    WheelchairPushGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.sleepBreathingDisturbanceGrouped(userId) -> GroupedSleepBreathingDisturbanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().sleepBreathingDisturbanceGrouped(
    "user_id",
    SleepBreathingDisturbanceGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.sleepApneaAlertGrouped(userId) -> GroupedSleepApneaAlertResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().sleepApneaAlertGrouped(
    "user_id",
    SleepApneaAlertGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.standDurationGrouped(userId) -> GroupedStandDurationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().standDurationGrouped(
    "user_id",
    StandDurationGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.standHourGrouped(userId) -> GroupedStandHourResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().standHourGrouped(
    "user_id",
    StandHourGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.heartRateAlertGrouped(userId) -> GroupedHeartRateAlertResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().heartRateAlertGrouped(
    "user_id",
    HeartRateAlertGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.afibBurdenGrouped(userId) -> GroupedAFibBurdenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().afibBurdenGrouped(
    "user_id",
    AfibBurdenGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.workoutDurationGrouped(userId) -> GroupedWorkoutDurationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().workoutDurationGrouped(
    "user_id",
    WorkoutDurationGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.vo2MaxGrouped(userId) -> GroupedVo2MaxResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().vo2MaxGrouped(
    "user_id",
    Vo2MaxGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.stressLevelGrouped(userId) -> GroupedStressLevelResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().stressLevelGrouped(
    "user_id",
    StressLevelGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.mindfulnessMinutesGrouped(userId) -> GroupedMindfulnessMinutesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().mindfulnessMinutesGrouped(
    "user_id",
    MindfulnessMinutesGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.caffeineGrouped(userId) -> GroupedCaffeineResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().caffeineGrouped(
    "user_id",
    CaffeineGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.waterGrouped(userId) -> GroupedWaterResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().waterGrouped(
    "user_id",
    WaterGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.stepsGrouped(userId) -> GroupedStepsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().stepsGrouped(
    "user_id",
    StepsGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.floorsClimbedGrouped(userId) -> GroupedFloorsClimbedResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().floorsClimbedGrouped(
    "user_id",
    FloorsClimbedGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.distanceGrouped(userId) -> GroupedDistanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().distanceGrouped(
    "user_id",
    DistanceGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.caloriesBasalGrouped(userId) -> GroupedCaloriesBasalResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().caloriesBasalGrouped(
    "user_id",
    CaloriesBasalGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.caloriesActiveGrouped(userId) -> GroupedCaloriesActiveResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().caloriesActiveGrouped(
    "user_id",
    CaloriesActiveGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.respiratoryRateGrouped(userId) -> GroupedRespiratoryRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().respiratoryRateGrouped(
    "user_id",
    RespiratoryRateGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.noteGrouped(userId) -> GroupedNoteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().noteGrouped(
    "user_id",
    NoteGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.insulinInjectionGrouped(userId) -> GroupedInsulinInjectionResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().insulinInjectionGrouped(
    "user_id",
    InsulinInjectionGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.igeGrouped(userId) -> GroupedIgeResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().igeGrouped(
    "user_id",
    IgeGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.iggGrouped(userId) -> GroupedIggResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().iggGrouped(
    "user_id",
    IggGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.hrvGrouped(userId) -> GroupedHrvResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().hrvGrouped(
    "user_id",
    HrvGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.heartrateGrouped(userId) -> GroupedHeartRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().heartrateGrouped(
    "user_id",
    HeartrateGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.glucoseGrouped(userId) -> GroupedGlucoseResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().glucoseGrouped(
    "user_id",
    GlucoseGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.cholesterolGrouped(userId) -> GroupedCholesterolResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().cholesterolGrouped(
    "user_id",
    CholesterolGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.carbohydratesGrouped(userId) -> GroupedCarbohydratesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().carbohydratesGrouped(
    "user_id",
    CarbohydratesGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.bodyTemperatureDeltaGrouped(userId) -> GroupedBodyTemperatureDeltaResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().bodyTemperatureDeltaGrouped(
    "user_id",
    BodyTemperatureDeltaGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.bodyTemperatureGrouped(userId) -> GroupedBodyTemperatureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().bodyTemperatureGrouped(
    "user_id",
    BodyTemperatureGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.bodyWeightGrouped(userId) -> GroupedBodyWeightResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().bodyWeightGrouped(
    "user_id",
    BodyWeightGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.bodyFatGrouped(userId) -> GroupedBodyFatResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().bodyFatGrouped(
    "user_id",
    BodyFatGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.bloodOxygenGrouped(userId) -> GroupedBloodOxygenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().bloodOxygenGrouped(
    "user_id",
    BloodOxygenGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.electrocardiogramVoltageGrouped(userId) -> GroupedElectrocardiogramVoltageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().electrocardiogramVoltageGrouped(
    "user_id",
    ElectrocardiogramVoltageGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.bloodPressureGrouped(userId) -> GroupedBloodPressureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.vitals().bloodPressureGrouped(
    "user_id",
    BloodPressureGroupedVitalsRequest
        .builder()
        .startDate("start_date")
        .cursor("cursor")
        .nextCursor("next_cursor")
        .provider("provider")
        .endDate("end_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<String>` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `String` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<String>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## User
<details><summary><code>client.user.getAll() -> PaginatedUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET All users for team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getAll(
    GetAllUserRequest
        .builder()
        .offset(1)
        .limit(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**offset:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.create(request) -> ClientFacingUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST Create a Junction user given a client_user_id and returns the user_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().create(
    UserCreateBody
        .builder()
        .clientUserId("client_user_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**clientUserId:** `String` — A unique ID representing the end user. Typically this will be a user ID from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>

<dl>
<dd>

**fallbackTimeZone:** `Optional<String>` 


    Fallback time zone of the user, in the form of a valid IANA tzdatabase identifier (e.g., `Europe/London` or `America/Los_Angeles`).
    Used when pulling data from sources that are completely time zone agnostic (e.g., all time is relative to UTC clock, without any time zone attributions on data points).
    
    
</dd>
</dl>

<dl>
<dd>

**fallbackBirthDate:** `Optional<String>` — Fallback date of birth of the user, in YYYY-mm-dd format. Used for calculating max heartrate for providers that don not provide users' age.
    
</dd>
</dl>

<dl>
<dd>

**ingestionStart:** `Optional<String>` — Starting bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**ingestionEnd:** `Optional<String>` — Ending bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**preferredLanguage:** `Optional<PreferredLanguage>` — Language the patient prefers to be contacted in and to see the patient portal in, as a BCP 47 tag. Junction adds it to the patient portal links it generates, except embedded launch links, where the embedding partner sets the language. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getTeamMetrics() -> MetricsResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET metrics for team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getTeamMetrics();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getConnectedProviders(userId) -> Map&amp;lt;String, List&amp;lt;ClientFacingProviderWithStatus&amp;gt;&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET Users connected providers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getConnectedProviders(
    "user_id",
    GetConnectedProvidersUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getLatestUserInfo(userId) -> UserInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getLatestUserInfo(
    "user_id",
    GetLatestUserInfoUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.createInsurance(userId, request) -> ClientFacingInsurance</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().createInsurance(
    "user_id",
    CreateInsuranceRequest
        .builder()
        .payorCode("payor_code")
        .memberId("member_id")
        .relationship(ResponsibleRelationship.SELF)
        .insured(
            VitalCoreSchemasDbSchemasLabTestInsurancePersonDetails
                .builder()
                .firstName("first_name")
                .lastName("last_name")
                .gender(Gender.FEMALE)
                .address(
                    Address
                        .builder()
                        .firstLine("first_line")
                        .country("country")
                        .zip("zip")
                        .city("city")
                        .state("state")
                        .build()
                )
                .dob("dob")
                .email("email")
                .phoneNumber("phone_number")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**payorCode:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**memberId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**groupId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**relationship:** `ResponsibleRelationship` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**insured:** `VitalCoreSchemasDbSchemasLabTestInsurancePersonDetails` 
    
</dd>
</dl>

<dl>
<dd>

**guarantor:** `Optional<GuarantorDetails>` 
    
</dd>
</dl>

<dl>
<dd>

**isPrimary:** `Optional<Boolean>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getLatestInsurance(userId) -> ClientFacingInsurance</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getLatestInsurance(
    "user_id",
    GetLatestInsuranceUserRequest
        .builder()
        .isPrimary(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**isPrimary:** `Optional<Boolean>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.upsertUserInfo(userId, request) -> UserInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().upsertUserInfo(
    "user_id",
    UserInfoCreateRequest
        .builder()
        .firstName("first_name")
        .lastName("last_name")
        .email("email")
        .phoneNumber("phone_number")
        .gender("gender")
        .dob("dob")
        .address(
            UserAddress
                .builder()
                .firstLine("first_line")
                .country("country")
                .zip("zip")
                .city("city")
                .state("state")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**firstName:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**lastName:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**email:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**phoneNumber:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**gender:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**dob:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**address:** `UserAddress` 
    
</dd>
</dl>

<dl>
<dd>

**medicalProxy:** `Optional<GuarantorDetails>` 
    
</dd>
</dl>

<dl>
<dd>

**race:** `Optional<Race>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**ethnicity:** `Optional<Ethnicity>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**sexualOrientation:** `Optional<SexualOrientation>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**genderIdentity:** `Optional<GenderIdentity>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getByClientUserId(clientUserId) -> ClientFacingUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET user_id from client_user_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getByClientUserId(
    "client_user_id",
    GetByClientUserIdUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**clientUserId:** `String` — A unique ID representing the end user. Typically this will be a user ID number from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.deregisterProvider(userId, provider) -> UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().deregisterProvider(
    "user_id",
    Providers.OURA,
    DeregisterProviderUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Providers` — Provider slug. e.g., `oura`, `fitbit`, `garmin`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.get(userId) -> ClientFacingUser</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().get(
    "user_id",
    GetUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.delete(userId) -> UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().delete(
    "user_id",
    DeleteUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.patch(userId, request)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().patch(
    "user_id",
    UserPatchBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fallbackTimeZone:** `Optional<String>` 


    Fallback time zone of the user, in the form of a valid IANA tzdatabase identifier (e.g., `Europe/London` or `America/Los_Angeles`).
    Used when pulling data from sources that are completely time zone agnostic (e.g., all time is relative to UTC clock, without any time zone attributions on data points).
    
    
</dd>
</dl>

<dl>
<dd>

**fallbackBirthDate:** `Optional<String>` — Fallback date of birth of the user, in YYYY-mm-dd format. Used for calculating max heartrate for providers that don not provide users' age.
    
</dd>
</dl>

<dl>
<dd>

**ingestionStart:** `Optional<String>` — Starting bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**ingestionEnd:** `Optional<String>` — Ending bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**clientUserId:** `Optional<String>` — A unique ID representing the end user. Typically this will be a user ID from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>

<dl>
<dd>

**preferredLanguage:** `Optional<PreferredLanguage>` — Language the patient prefers to be contacted in and to see the patient portal in, as a BCP 47 tag. Junction adds it to the patient portal links it generates, except embedded launch links, where the embedding partner sets the language. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.undoDelete() -> UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().undoDelete(
    UndoDeleteUserRequest
        .builder()
        .userId("user_id")
        .clientUserId("client_user_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `Optional<String>` — User ID to undo deletion. Mutually exclusive with `client_user_id`.
    
</dd>
</dl>

<dl>
<dd>

**clientUserId:** `Optional<String>` — Client User ID to undo deletion. Mutually exclusive with `user_id`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.refresh(userId) -> UserRefreshSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Trigger a manual refresh for a specific user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().refresh(
    "user_id",
    RefreshUserRequest
        .builder()
        .timeout(1.1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**timeout:** `Optional<Double>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getDevices(userId) -> List&amp;lt;ClientFacingDevice&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getDevices(
    "user_id",
    GetDevicesUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getDevice(userId, deviceId) -> ClientFacingDevice</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getDevice(
    "user_id",
    "device_id",
    GetDeviceUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.getUserSignInToken(userId) -> UserSignInTokenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().getUserSignInToken(
    "user_id",
    GetUserSignInTokenUserRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.createPortalUrl(userId, request) -> CreateUserPortalUrlResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.user().createPortalUrl(
    "user_id",
    CreateUserPortalUrlBody
        .builder()
        .context(CreateUserPortalUrlBodyContext.LAUNCH)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**context:** `CreateUserPortalUrlBodyContext` 

`launch`: Generates a short-lived (minutes) portal URL that is intended for launching a user from your
authenticated web context directly into the Junction User Portal. This URL is not suitable for asynchronous
communications due to its verbosity as well as short-lived nature.

`communications`: Generates a long-lived (weeks) but shortened portal URL that is suitable for Emails, SMS
messages and other communication channels. Users may be asked to verify their identity with Email and SMS
authentication, e.g., when they open a short link on a new device. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `Optional<String>` — If specified, the generated URL will deeplink to the specified Order.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Team
<details><summary><code>client.team.get(teamId) -> ClientFacingTeam</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.team().get(
    "team_id",
    GetTeamRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.getUserById() -> List&amp;lt;ClientFacingUser&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search team users by user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.team().getUserById(
    GetUserByIdTeamRequest
        .builder()
        .queryId("query_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**queryId:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.getSvixUrl() -> Map&amp;lt;String, Object&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.team().getSvixUrl();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.getSourcePriorities() -> List&amp;lt;Map&amp;lt;String, Object&amp;gt;&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET source priorities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.team().getSourcePriorities(
    GetSourcePrioritiesTeamRequest
        .builder()
        .dataType(PriorityResource.WORKOUTS)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataType:** `Optional<PriorityResource>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.updateSourcePriorities() -> List&amp;lt;Map&amp;lt;String, Object&amp;gt;&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Patch source priorities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.team().updateSourcePriorities();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.getPhysicians(teamId) -> List&amp;lt;ClientFacingPhysician&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.team().getPhysicians(
    "team_id",
    GetPhysiciansTeamRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Providers
<details><summary><code>client.providers.getAll() -> List&amp;lt;ClientFacingProviderDetailed&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Provider list
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.providers().getAll(
    GetAllProvidersRequest
        .builder()
        .sourceType("source_type")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sourceType:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Introspect
<details><summary><code>client.introspect.getUserResources() -> UserResourcesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.introspect().getUserResources(
    GetUserResourcesIntrospectRequest
        .builder()
        .userId("user_id")
        .provider(Providers.OURA)
        .userLimit(1)
        .cursor("cursor")
        .nextCursor("next_cursor")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `Optional<String>` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<Providers>` 
    
</dd>
</dl>

<dl>
<dd>

**userLimit:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.introspect.getUserHistoricalPulls() -> UserHistoricalPullsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.introspect().getUserHistoricalPulls(
    GetUserHistoricalPullsIntrospectRequest
        .builder()
        .userId("user_id")
        .provider(Providers.OURA)
        .userLimit(1)
        .cursor("cursor")
        .nextCursor("next_cursor")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `Optional<String>` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<Providers>` 
    
</dd>
</dl>

<dl>
<dd>

**userLimit:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabTests
<details><summary><code>client.labTests.get() -> List&amp;lt;ClientFacingLabTest&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the lab tests the team has access to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().get(
    GetLabTestsRequest
        .builder()
        .markerIds(
            Arrays.asList(1)
        )
        .providerIds(
            Arrays.asList("provider_ids")
        )
        .generationMethod(LabTestGenerationMethodFilter.AUTO)
        .labSlug("lab_slug")
        .collectionMethod(LabTestCollectionMethod.TESTKIT)
        .status(LabTestStatus.ACTIVE)
        .name("name")
        .orderKey(GetLabTestsRequestOrderKey.PRICE)
        .orderDirection(GetLabTestsRequestOrderDirection.ASC)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**generationMethod:** `Optional<LabTestGenerationMethodFilter>` — Filter on whether auto-generated lab tests created by Junction, manually created lab tests, or all lab tests should be returned.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `Optional<String>` — Filter by the slug of the lab for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `Optional<LabTestCollectionMethod>` — Filter by the collection method for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<LabTestStatus>` — Filter by the status of these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**markerIds:** `Optional<Integer>` — Filter to only include lab tests containing these marker IDs.
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `Optional<String>` — Filter to only include lab tests containing these provider IDs.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — Filter by the name of the lab test (a case-insensitive substring search).
    
</dd>
</dl>

<dl>
<dd>

**orderKey:** `Optional<GetLabTestsRequestOrderKey>` 
    
</dd>
</dl>

<dl>
<dd>

**orderDirection:** `Optional<GetLabTestsRequestOrderDirection>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.create(request) -> ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().create(
    CreateLabTestRequest
        .builder()
        .name("name")
        .method(LabTestCollectionMethod.TESTKIT)
        .description("description")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**markerIds:** `Optional<List<Integer>>` 
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `Optional<List<String>>` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**method:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**description:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**fasting:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `Optional<Labs>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getById(labTestId) -> ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the lab tests the team has access to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getById(
    "lab_test_id",
    GetByIdLabTestsRequest
        .builder()
        .version(1)
        .labAccountId("lab_account_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**version:** `Optional<Integer>` — Immutable marker-set version. Omit to read the latest version.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.updateLabTest(labTestId, request) -> ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().updateLabTest(
    "lab_test_id",
    UpdateLabTestRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**active:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**markerIds:** `Optional<List<Integer>>` — Complete marker membership for the panel. A changed set creates the new default version used by all subsequent orders.
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `Optional<List<String>>` — Complete provider-code membership for the panel. A changed set creates the new default version used by all subsequent orders.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getMarkers() -> GetMarkersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List active and orderable markers for a given Lab. Note that reflex markers are not included.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getMarkers(
    GetMarkersLabTestsRequest
        .builder()
        .labId(
            Arrays.asList(1)
        )
        .labSlug("lab_slug")
        .name("name")
        .aLaCarteEnabled(true)
        .includePricing(true)
        .pricing("platform")
        .labAccountId("lab_account_id")
        .page(1)
        .size(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labId:** `Optional<Integer>` — The identifier Junction assigned to a lab partner.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `Optional<String>` — The slug of the lab for these markers. If both lab_id and lab_slug are provided, lab_slug will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — The name or test code of an individual biomarker or a panel.
    
</dd>
</dl>

<dl>
<dd>

**aLaCarteEnabled:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**includePricing:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getMarkersForOrderSet(request) -> GetMarkersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getMarkersForOrderSet(
    GetMarkersForOrderSetLabTestsRequest
        .builder()
        .body(
            OrderSetRequest
                .builder()
                .build()
        )
        .page(1)
        .size(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `OrderSetRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getMarkersForLabTest(labTestId) -> GetMarkersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all markers for a given Lab Test, as well as any associated reflex markers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getMarkersForLabTest(
    "lab_test_id",
    GetMarkersForLabTestLabTestsRequest
        .builder()
        .version(1)
        .labAccountId("lab_account_id")
        .page(1)
        .size(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**version:** `Optional<Integer>` — Immutable marker-set version. Omit to read the latest version.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getMarkersByLabAndProviderId(providerId, labId) -> ClientFacingMarker</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET a specific marker for the given lab and provider_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getMarkersByLabAndProviderId(
    "provider_id",
    1,
    GetMarkersByLabAndProviderIdLabTestsRequest
        .builder()
        .labAccountId("lab_account_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**providerId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**labId:** `Integer` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getLabs() -> List&amp;lt;ClientFacingLab&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the labs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getLabs();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getVersionHistory(labTestId) -> GetLabTestVersionHistoryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List immutable marker-set versions under the established lab-tests resource.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getVersionHistory(
    "lab_test_id",
    GetVersionHistoryLabTestsRequest
        .builder()
        .nextCursor("next_cursor")
        .size(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.listPromotions() -> List&amp;lt;LabTestPromotion&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().listPromotions(
    ListPromotionsLabTestsRequest
        .builder()
        .sourceSandboxLabTestIds(
            Arrays.asList("source_sandbox_lab_test_ids")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sourceSandboxLabTestIds:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.resolveOrgTemplateLabTest(templateId) -> ResolveLabTestTemplateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().resolveOrgTemplateLabTest(
    "template_id",
    ResolveOrgTemplateLabTestLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**templateId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.estimateOrderSetPricing(request) -> EstimateOrderSetPricingResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().estimateOrderSetPricing(
    EstimateOrderSetPricingBody
        .builder()
        .modality(LabTestCollectionMethod.TESTKIT)
        .usState("us_state")
        .orderSets(
            Arrays.asList(
                OrderSetRequest
                    .builder()
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderSets:** `List<OrderSetRequest>` 
    
</dd>
</dl>

<dl>
<dd>

**modality:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**usState:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**billing:** `Optional<Billing>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPaginated() -> LabTestResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET lab tests the team has access to as a paginated list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPaginated(
    GetPaginatedLabTestsRequest
        .builder()
        .markerIds(
            Arrays.asList(1)
        )
        .providerIds(
            Arrays.asList("provider_ids")
        )
        .labTestLimit(1)
        .nextCursor("next_cursor")
        .includePricing(true)
        .pricing("platform")
        .labAccountId("lab_account_id")
        .visibility(GetPaginatedLabTestsRequestVisibility.TEAM)
        .generationMethod(LabTestGenerationMethodFilter.AUTO)
        .labSlug("lab_slug")
        .collectionMethod(LabTestCollectionMethod.TESTKIT)
        .status(LabTestStatus.ACTIVE)
        .name("name")
        .orderKey(GetPaginatedLabTestsRequestOrderKey.PRICE)
        .orderDirection(GetPaginatedLabTestsRequestOrderDirection.ASC)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestLimit:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**includePricing:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**visibility:** `Optional<GetPaginatedLabTestsRequestVisibility>` 
    
</dd>
</dl>

<dl>
<dd>

**generationMethod:** `Optional<LabTestGenerationMethodFilter>` — Filter on whether auto-generated lab tests created by Junction, manually created lab tests, or all lab tests should be returned.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `Optional<String>` — Filter by the slug of the lab for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `Optional<LabTestCollectionMethod>` — Filter by the collection method for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<LabTestStatus>` — Filter by the status of these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**markerIds:** `Optional<Integer>` — Filter to only include lab tests containing these marker IDs.
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `Optional<String>` — Filter to only include lab tests containing these provider IDs.
    
</dd>
</dl>

<dl>
<dd>

**name:** `Optional<String>` — Filter by the name of the lab test (a case-insensitive substring search).
    
</dd>
</dl>

<dl>
<dd>

**orderKey:** `Optional<GetPaginatedLabTestsRequestOrderKey>` 
    
</dd>
</dl>

<dl>
<dd>

**orderDirection:** `Optional<GetPaginatedLabTestsRequestOrderDirection>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getLabTestCollectionInstructions(labTestId) -> GetLabTestCollectionInstructionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the tube count for an at-home phlebotomy lab test.

Requires enable_approxdraw. Labcorp reuses a saved count or refreshes it with an eligible
account. Other labs may also generate and store a collection-instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getLabTestCollectionInstructions(
    "lab_test_id",
    GetLabTestCollectionInstructionsLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getLabTestCollectionInstructionPdf(labTestId) -> InputStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET collection instructions for a lab test. Deprecated: use `POST /v3/lab_test/{lab_test_id}/create_collection_instruction_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getLabTestCollectionInstructionPdf(
    "lab_test_id",
    GetLabTestCollectionInstructionPdfLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createLabTestCollectionInstructionUrl(labTestId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for a lab test's collection instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createLabTestCollectionInstructionUrl(
    "lab_test_id",
    CreateLabTestCollectionInstructionUrlLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPromotionSource(labTestId) -> LabTestPromotionSource</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPromotionSource(
    "lab_test_id",
    GetPromotionSourceLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrders() -> GetOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET many orders with filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrders(
    GetOrdersLabTestsRequest
        .builder()
        .status(
            Arrays.asList(OrderLowLevelStatus.ORDERED)
        )
        .orderType(
            Arrays.asList(LabTestCollectionMethod.TESTKIT)
        )
        .orderActivationTypes(
            Arrays.asList(OrderActivationType.CURRENT)
        )
        .orderIds(
            Arrays.asList("order_ids")
        )
        .labIds(
            Arrays.asList(1)
        )
        .labTestIds(
            Arrays.asList("lab_test_ids")
        )
        .searchInput("search_input")
        .startDate(OffsetDateTime.parse("2024-01-15T09:30:00Z"))
        .endDate(OffsetDateTime.parse("2024-01-15T09:30:00Z"))
        .updatedStartDate(OffsetDateTime.parse("2024-01-15T09:30:00Z"))
        .updatedEndDate(OffsetDateTime.parse("2024-01-15T09:30:00Z"))
        .orderKey(GetOrdersLabTestsRequestOrderKey.CREATED_AT)
        .orderDirection(GetOrdersLabTestsRequestOrderDirection.ASC)
        .isCritical(true)
        .interpretation(Interpretation.NORMAL)
        .userId("user_id")
        .patientName("patient_name")
        .shippingRecipientName("shipping_recipient_name")
        .labAccountId("lab_account_id")
        .orderTransactionId("order_transaction_id")
        .page(1)
        .size(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**searchInput:** `Optional<String>` — Search by order id, user id, patient name, shipping dob, or shipping recipient name.
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `Optional<OffsetDateTime>` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `Optional<OffsetDateTime>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**updatedStartDate:** `Optional<OffsetDateTime>` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**updatedEndDate:** `Optional<OffsetDateTime>` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<OrderLowLevelStatus>` — Filter by low level status.
    
</dd>
</dl>

<dl>
<dd>

**orderKey:** `Optional<GetOrdersLabTestsRequestOrderKey>` — Order key to sort by.
    
</dd>
</dl>

<dl>
<dd>

**orderDirection:** `Optional<GetOrdersLabTestsRequestOrderDirection>` — Order direction to sort by.
    
</dd>
</dl>

<dl>
<dd>

**orderType:** `Optional<LabTestCollectionMethod>` — Filter by method used to perform the lab test.
    
</dd>
</dl>

<dl>
<dd>

**isCritical:** `Optional<Boolean>` — Filter by critical order status.
    
</dd>
</dl>

<dl>
<dd>

**interpretation:** `Optional<Interpretation>` — Filter by result interpretation of the lab test.
    
</dd>
</dl>

<dl>
<dd>

**orderActivationTypes:** `Optional<OrderActivationType>` — Filter by activation type.
    
</dd>
</dl>

<dl>
<dd>

**userId:** `Optional<String>` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**patientName:** `Optional<String>` — Filter by patient name.
    
</dd>
</dl>

<dl>
<dd>

**shippingRecipientName:** `Optional<String>` — Filter by shipping recipient name.
    
</dd>
</dl>

<dl>
<dd>

**orderIds:** `Optional<String>` — Filter by order ids.
    
</dd>
</dl>

<dl>
<dd>

**labIds:** `Optional<Integer>` — Filter by lab partner IDs.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — Filter by lab account ID.
    
</dd>
</dl>

<dl>
<dd>

**labTestIds:** `Optional<String>` — Filter by lab test IDs.
    
</dd>
</dl>

<dl>
<dd>

**orderTransactionId:** `Optional<String>` — Filter by order transaction ID
    
</dd>
</dl>

<dl>
<dd>

**page:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPhlebotomyAppointmentAvailability(request) -> AppointmentAvailabilitySlots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return the available time slots to book an appointment with a phlebotomist
for the given address and order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPhlebotomyAppointmentAvailability(
    GetPhlebotomyAppointmentAvailabilityLabTestsRequest
        .builder()
        .body(
            UsAddress
                .builder()
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zipCode("zip_code")
                .build()
        )
        .startDate("start_date")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**startDate:** `Optional<String>` — Start date for appointment availability
    
</dd>
</dl>

<dl>
<dd>

**request:** `UsAddress` — At-home phlebotomy appointment address.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.bookPhlebotomyAppointment(orderId, request) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Book an at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().bookPhlebotomyAppointment(
    "order_id",
    BookPhlebotomyAppointmentLabTestsRequest
        .builder()
        .body(
            AppointmentBookingRequest
                .builder()
                .bookingKey("booking_key")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentBookingRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.requestPhlebotomyAppointment(orderId, request) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Request an at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().requestPhlebotomyAppointment(
    "order_id",
    RequestAppointmentRequest
        .builder()
        .address(
            UsAddress
                .builder()
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zipCode("zip_code")
                .build()
        )
        .provider(AppointmentProvider.GETLABS)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**address:** `UsAddress` — At-home phlebotomy appointment address.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `AppointmentProvider` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**appointmentNotes:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.reschedulePhlebotomyAppointment(orderId, request) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reschedule a previously booked at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().reschedulePhlebotomyAppointment(
    "order_id",
    ReschedulePhlebotomyAppointmentLabTestsRequest
        .builder()
        .body(
            AppointmentRescheduleRequest
                .builder()
                .bookingKey("booking_key")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentRescheduleRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.cancelPhlebotomyAppointment(orderId, request) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a previously booked at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().cancelPhlebotomyAppointment(
    "order_id",
    ApiApiV1EndpointsVitalApiLabTestingOrdersHelpersAppointmentCancelRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**cancellationReason:** `Optional<PhlebotomyAppointmentCancellationReasonCode>` — Why the appointment is being cancelled: a `code` from the order's cancellation reasons. Unrelated to the `cancellation_reason` of a cancelled appointment event, which has its own values. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**cancellationReasonId:** `Optional<String>` — Deprecated. Use `cancellation_reason` instead. Mutually exclusive with `cancellation_reason`.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPhlebotomyAppointmentCancellationReason() -> List&amp;lt;ClientFacingAppointmentCancellationReason&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the list of reasons for cancelling an at-home phlebotomy appointment booked with GetLabs.

Use the order's cancellation reasons instead, which are the ones its appointment accepts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPhlebotomyAppointmentCancellationReason();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPhlebotomyCancellationReasons(orderId) -> List&amp;lt;ClientFacingPhlebotomyAppointmentCancellationReason&amp;gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the reasons accepted when cancelling the order's at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPhlebotomyCancellationReasons(
    "order_id",
    GetPhlebotomyCancellationReasonsLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPhlebotomyAppointment(orderId) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the appointment associated with an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPhlebotomyAppointment(
    "order_id",
    GetPhlebotomyAppointmentLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getAreaInfo() -> AreaInfo</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET information about an area with respect to lab-testing.

Information returned:
* Whether a given zip code is served by our Phlebotomy network.
* List of Lab locations in the area.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getAreaInfo(
    GetAreaInfoLabTestsRequest
        .builder()
        .zipCode("zip_code")
        .labs(
            Arrays.asList(ClientFacingLabs.QUEST)
        )
        .radius(AllowedRadius.TEN)
        .lab(ClientFacingLabs.QUEST)
        .labAccountId("lab_account_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**zipCode:** `String` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**radius:** `Optional<AllowedRadius>` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**lab:** `Optional<ClientFacingLabs>` — Lab to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**labs:** `Optional<ClientFacingLabs>` — List of labs to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — Lab Account ID to use for availability checks
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPscInfo() -> PscInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPscInfo(
    GetPscInfoLabTestsRequest
        .builder()
        .zipCode("zip_code")
        .labId(1)
        .capabilities(
            Arrays.asList(LabLocationCapability.STAT)
        )
        .radius(AllowedRadius.TEN)
        .labAccountId("lab_account_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**zipCode:** `String` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**labId:** `Integer` — Lab ID to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**radius:** `Optional<AllowedRadius>` — Radius in which to search in miles. Note that we limit to 30 PSCs.
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `Optional<LabLocationCapability>` — Filter for only locations with certain capabilities
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — Lab Account ID to use for availability checks
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrderPscInfo(orderId) -> PscInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrderPscInfo(
    "order_id",
    GetOrderPscInfoLabTestsRequest
        .builder()
        .capabilities(
            Arrays.asList(LabLocationCapability.STAT)
        )
        .radius(AllowedRadius.TEN)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**radius:** `Optional<AllowedRadius>` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `Optional<LabLocationCapability>` — Filter for only locations with certain capabilities
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getResultPdf(orderId) -> InputStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns the lab results for the order. Deprecated: use `POST /v3/order/{order_id}/create_result_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getResultPdf(
    "order_id",
    GetResultPdfLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createResultUrl(orderId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the order's result PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createResultUrl(
    "order_id",
    CreateResultUrlLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getResultMetadata(orderId) -> LabResultsMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return metadata related to order results, such as lab metadata,
provider and sample dates.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getResultMetadata(
    "order_id",
    GetResultMetadataLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getResultRaw(orderId) -> LabResultsRaw</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return both metadata and raw json test data
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getResultRaw(
    "order_id",
    GetResultRawLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getClinicalReport(orderId) -> GetOrderClinicalReportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return the current released Labcorp clinical report, including preliminary reports.

The saved report preserves the lab's specimen, test, observation, and note
structure. Lab times retain their source precision and have no inferred timezone.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getClinicalReport(
    "order_id",
    GetClinicalReportLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getLabelsPdf(orderId) -> InputStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns the printed labels for the order. Deprecated: use `POST /v3/order/{order_id}/create_labels_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getLabelsPdf(
    "order_id",
    GetLabelsPdfLabTestsRequest
        .builder()
        .collectionDate(OffsetDateTime.parse("2024-01-15T09:30:00Z"))
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**numberOfLabels:** `Optional<Integer>` — Number of labels to generate
    
</dd>
</dl>

<dl>
<dd>

**collectionDate:** `OffsetDateTime` — Collection date
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createOrderLabelsUrl(orderId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the order's printed labels PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createOrderLabelsUrl(
    "order_id",
    CreateOrderLabelsUrlLabTestsRequest
        .builder()
        .collectionDate(OffsetDateTime.parse("2024-01-15T09:30:00Z"))
        .numberOfLabels(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**numberOfLabels:** `Optional<Integer>` — Number of labels to generate
    
</dd>
</dl>

<dl>
<dd>

**collectionDate:** `OffsetDateTime` — Collection date
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPscAppointmentAvailability() -> AppointmentAvailabilitySlots</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPscAppointmentAvailability(
    GetPscAppointmentAvailabilityLabTestsRequest
        .builder()
        .lab(AppointmentPscLabs.QUEST)
        .siteCodes(
            Arrays.asList("site_codes")
        )
        .startDate("start_date")
        .zipCode("zip_code")
        .radius(AllowedRadius.TEN)
        .allowStale(true)
        .orderId("order_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab:** `AppointmentPscLabs` — Lab to check for availability
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `Optional<String>` — Start date for appointment availability
    
</dd>
</dl>

<dl>
<dd>

**siteCodes:** `Optional<String>` — List of site codes to fetch availability for
    
</dd>
</dl>

<dl>
<dd>

**zipCode:** `Optional<String>` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**radius:** `Optional<AllowedRadius>` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**allowStale:** `Optional<Boolean>` — Defaults to cached availability when supported, otherwise live availability. Set to false to require fresh availability.
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `Optional<String>` — Order the slots are for. Pass it for paid checkout orders or when searching to reschedule. A live appointment limits availability to its network; otherwise a paid checkout order's quote limits the eligible networks, since booking refuses sites outside them.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.bookPscAppointment(orderId, request) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().bookPscAppointment(
    "order_id",
    BookPscAppointmentLabTestsRequest
        .builder()
        .body(
            AppointmentBookingRequest
                .builder()
                .bookingKey("booking_key")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `Optional<String>` — Idempotency key for booking a PSC appointment.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `Optional<String>` — If `no-cache`, applies idempotency only to successful outcomes.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentBookingRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.reschedulePscAppointment(orderId, request) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().reschedulePscAppointment(
    "order_id",
    ReschedulePscAppointmentLabTestsRequest
        .builder()
        .body(
            AppointmentRescheduleRequest
                .builder()
                .bookingKey("booking_key")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentRescheduleRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.cancelPscAppointment(orderId, request) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().cancelPscAppointment(
    "order_id",
    VitalCoreClientsLabTestGetlabsSchemaAppointmentCancelRequest
        .builder()
        .cancellationReasonId("cancellationReasonId")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**cancellationReasonId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPscAppointmentCancellationReason() -> List&amp;lt;ClientFacingAppointmentCancellationReason&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPscAppointmentCancellationReason();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getPscAppointment(orderId) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the appointment associated with an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getPscAppointment(
    "order_id",
    GetPscAppointmentLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrderTracking(orderId) -> OrderTracking</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get current estimates and immutable ETA update history for an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrderTracking(
    "order_id",
    GetOrderTrackingLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrderCommunications(orderId) -> GetOrderCommunicationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the email and SMS messages Junction sent for an order, newest first, with each message's latest delivery status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrderCommunications(
    "order_id",
    GetOrderCommunicationsLabTestsRequest
        .builder()
        .channel(OrderCommunicationType.SMS)
        .limit(1)
        .nextCursor("next_cursor")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**channel:** `Optional<OrderCommunicationType>` — Return only messages on this channel.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` — The maximum number of messages to return.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrderCollectionInstructionPdf(orderId) -> InputStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET collection instructions for an order. Deprecated: use `POST /v3/order/{order_id}/create_collection_instruction_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrderCollectionInstructionPdf(
    "order_id",
    GetOrderCollectionInstructionPdfLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createOrderCollectionInstructionUrl(orderId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's collection instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createOrderCollectionInstructionUrl(
    "order_id",
    CreateOrderCollectionInstructionUrlLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrderRequistionPdf(orderId) -> InputStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET requisition pdf for an order. Deprecated: use `POST /v3/order/{order_id}/create_requisition_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrderRequistionPdf(
    "order_id",
    GetOrderRequistionPdfLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createOrderRequisitionUrl(orderId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's requisition PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createOrderRequisitionUrl(
    "order_id",
    CreateOrderRequisitionUrlLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrderAbnPdf(orderId) -> InputStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET ABN pdf for an order. Deprecated: use `POST /v3/order/{order_id}/create_abn_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrderAbnPdf(
    "order_id",
    GetOrderAbnPdfLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createOrderAbnUrl(orderId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's ABN PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createOrderAbnUrl(
    "order_id",
    CreateOrderAbnUrlLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getOrder(orderId) -> ClientFacingOrder</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET individual order by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getOrder(
    "order_id",
    GetOrderLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.updateOrder(orderId, request) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a modifiable order's scheduled activation date.

The order must be in `ordered` or `awaiting_registration` status. Setting
`activate_by` to a future date reschedules dispatch; setting it to `null`
clears the schedule and enqueues immediate dispatch for `ordered` orders.

Returns 400 when:
- the order is not in a modifiable status,
- the order was created for immediate processing (cannot be scheduled
  after the fact),
- `activate_by` is in the past.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().updateOrder(
    "order_id",
    UpdateOrderBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**activateBy:** `Optional<String>` — The date on which the order should be activated (dispatched to the lab). Must be today or a future date. Set to `null` to clear an existing scheduled date and dispatch the order immediately. Note: an order originally created for immediate processing (no `activate_by` at creation time) cannot be rescheduled — only orders that were created with an `activate_by` can have it changed or cleared.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createOrder(request) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createOrder(
    CreateOrderRequestCompatible
        .builder()
        .userId("user_id")
        .patientDetails(
            PatientDetailsWithValidation
                .builder()
                .firstName("first_name")
                .lastName("last_name")
                .dob("dob")
                .gender(Gender.FEMALE)
                .phoneNumber("phone_number")
                .email("email")
                .build()
        )
        .patientAddress(
            PatientAddressWithValidation
                .builder()
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zip("zip")
                .country("country")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**labTestId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**orderSet:** `Optional<OrderSetRequest>` 
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `Optional<LabTestCollectionMethod>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**physician:** `Optional<PhysicianCreateRequest>` 
    
</dd>
</dl>

<dl>
<dd>

**healthInsurance:** `Optional<HealthInsuranceCreateRequest>` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `Optional<Boolean>` — Defines whether order is priority or not. For some labs, this refers to a STAT order.
    
</dd>
</dl>

<dl>
<dd>

**billingType:** `Optional<Billing>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**icdCodes:** `Optional<List<String>>` 
    
</dd>
</dl>

<dl>
<dd>

**consents:** `Optional<List<Consent>>` 
    
</dd>
</dl>

<dl>
<dd>

**activateBy:** `Optional<String>` — Schedule an Order to be processed in a future date.
    
</dd>
</dl>

<dl>
<dd>

**aoeAnswers:** `Optional<List<AoEAnswer>>` 
    
</dd>
</dl>

<dl>
<dd>

**passthrough:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**clinicalNotes:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**patientCommunicationOverride:** `Optional<PatientCommunicationOverride>` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**creatorMemberId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `PatientAddressWithValidation` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.importOrder(request) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().importOrder(
    ImportOrderBody
        .builder()
        .userId("user_id")
        .billingType(Billing.CLIENT_BILL)
        .orderSet(
            OrderSetRequest
                .builder()
                .build()
        )
        .collectionMethod(LabTestCollectionMethod.TESTKIT)
        .patientDetails(
            PatientDetailsWithValidation
                .builder()
                .firstName("first_name")
                .lastName("last_name")
                .dob("dob")
                .gender(Gender.FEMALE)
                .phoneNumber("phone_number")
                .email("email")
                .build()
        )
        .patientAddress(
            PatientAddress
                .builder()
                .receiverName("receiver_name")
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zip("zip")
                .country("country")
                .build()
        )
        .sampleId("sample_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**billingType:** `Billing` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orderSet:** `OrderSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**physician:** `Optional<PhysicianCreateRequest>` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `PatientAddress` 
    
</dd>
</dl>

<dl>
<dd>

**sampleId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**patientCommunicationOverride:** `Optional<PatientCommunicationOverride>` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.cancelOrder(orderId) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST cancel order
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().cancelOrder(
    "order_id",
    CancelOrderLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.simulateOrderProcess(orderId, request) -> Object</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get available test kits.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().simulateOrderProcess(
    "order_id",
    SimulateOrderProcessLabTestsRequest
        .builder()
        .finalStatus(OrderStatus.RECEIVED_WALK_IN_TEST_ORDERED)
        .delay(1)
        .body(
            Optional.empty()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**finalStatus:** `Optional<OrderStatus>` 
    
</dd>
</dl>

<dl>
<dd>

**delay:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `Optional<SimulationFlags>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.updateOnSiteCollectionOrderDrawCompleted(orderId) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PATCH update on site collection order when draw is completed
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().updateOnSiteCollectionOrderDrawCompleted(
    "order_id",
    UpdateOnSiteCollectionOrderDrawCompletedLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `String` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.listUnmatchedResultPhysicians() -> ListUnmatchedResultPhysiciansResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().listUnmatchedResultPhysicians(
    ListUnmatchedResultPhysiciansLabTestsRequest
        .builder()
        .limit(1)
        .nextCursor("next_cursor")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.listUnmatchedResultTestCases() -> ListUnmatchedResultTestCasesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().listUnmatchedResultTestCases();
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createUnmatchedResultTest(request) -> CreateUnmatchedResultTestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createUnmatchedResultTest(
    CreateUnmatchedResultTestBody
        .builder()
        .idempotencyKey("X-Idempotency-Key")
        .case_(UnmatchedResultTestCase.MATCH_COMPLETED)
        .orderSource(UnmatchedResultTestOrderSource.MANAGED)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**case_:** `UnmatchedResultTestCase` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orderSource:** `UnmatchedResultTestOrderSource` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orders:** `Optional<Map<String, Optional<String>>>` 
    
</dd>
</dl>

<dl>
<dd>

**resultStatus:** `Optional<ResultStatus>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**interpretation:** `Optional<Interpretation>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**labTestId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**wrongLabTestId:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getUnmatchedResultTest(runId) -> GetUnmatchedResultTestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getUnmatchedResultTest(
    "run_id",
    GetUnmatchedResultTestLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**runId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.listUnmatchedResults() -> ListUnmatchedResultResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().listUnmatchedResults(
    ListUnmatchedResultsLabTestsRequest
        .builder()
        .physicianNpis(
            Arrays.asList("physician_npis")
        )
        .excludePhysicianNpis(
            Arrays.asList("exclude_physician_npis")
        )
        .limit(1)
        .nextCursor("next_cursor")
        .decisionCode(MatchDecisionCode.MATCH_SAMPLE_ID)
        .labSlug("lab_slug")
        .status(MatchReviewStatusFilter.PENDING_CUSTOMER_REVIEW)
        .createdAtStart("created_at_start")
        .createdAtEnd("created_at_end")
        .searchInput("search_input")
        .criticalOnly(true)
        .physicianNpi("physician_npi")
        .labAccountId("lab_account_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**decisionCode:** `Optional<MatchDecisionCode>` — Filter by match decision code.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `Optional<String>` — Filter by lab slug (e.g. `labcorp`, `quest`).
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<MatchReviewStatusFilter>` — Filter by review status. `pending_customer_review` returns items awaiting your action; `pending_customer_review:in_progress` returns items your team is working on; `pending_ops_review` returns items you have escalated for review.
    
</dd>
</dl>

<dl>
<dd>

**createdAtStart:** `Optional<String>` — Filter by result receipt date on or after this date (UTC, inclusive, YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**createdAtEnd:** `Optional<String>` — Filter by result receipt date on or before this date (UTC, inclusive, YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**searchInput:** `Optional<String>` — Search by patient first name, last name, or date of birth (e.g. `Alice`, `Smith`, or `1990-01-15`), or by the raw result ID, order ID, or Junction user ID.
    
</dd>
</dl>

<dl>
<dd>

**criticalOnly:** `Optional<Boolean>` — Return only critical unmatched results.
    
</dd>
</dl>

<dl>
<dd>

**physicianNpi:** `Optional<String>` — Filter by the NPI of the ordering physician reported by the lab on the result.
    
</dd>
</dl>

<dl>
<dd>

**physicianNpis:** `Optional<String>` — Filter by several lab-reported ordering physician NPIs; a result matches any of them. Repeat the parameter for each NPI.
    
</dd>
</dl>

<dl>
<dd>

**excludePhysicianNpis:** `Optional<String>` — Exclude results whose lab-reported ordering physician NPI is listed. Repeat the parameter for each NPI. Results without a reported physician are kept.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` — Filter by the lab account reported on the result.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.getUnmatchedResult(rawResultId) -> UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().getUnmatchedResult(
    "raw_result_id",
    GetUnmatchedResultLabTestsRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.acceptUnmatchedResult(rawResultId, request) -> ClientFacingOrder</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().acceptUnmatchedResult(
    "raw_result_id",
    AcceptUnmatchedResultBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**useResultDemographics:** `Optional<Boolean>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.resolveUnmatchedResult(rawResultId, request) -> UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().resolveUnmatchedResult(
    "raw_result_id",
    ResolveUnmatchedResultBody
        .builder()
        .action(UnmatchedResultResolutionAction.REJECT)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**action:** `UnmatchedResultResolutionAction` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**note:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.listUnmatchedResultUpdates(rawResultId) -> ListUnmatchedResultUpdatesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().listUnmatchedResultUpdates(
    "raw_result_id",
    ListUnmatchedResultUpdatesLabTestsRequest
        .builder()
        .limit(1)
        .nextCursor("next_cursor")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.createUnmatchedResultUpdate(rawResultId, request) -> UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().createUnmatchedResultUpdate(
    "raw_result_id",
    CreateUnmatchedResultUpdateBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<UnmatchedResultUpdateStatus>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labTests.validateIcdCodes(request) -> ValidateIcdCodesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labTests().validateIcdCodes(
    ValidateIcdCodesBody
        .builder()
        .codes(
            Arrays.asList("codes")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**codes:** `List<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TestkitFulfillment
<details><summary><code>client.testkitFulfillment.cancel(testkitFulfillmentId) -> ClientFacingTestkitFulfillment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.testkitFulfillment().cancel(
    "testkit_fulfillment_id",
    CancelTestkitFulfillmentRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkitFulfillmentId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkitFulfillment.getMany() -> ListTestkitFulfillmentsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.testkitFulfillment().getMany(
    GetManyTestkitFulfillmentRequest
        .builder()
        .nextCursor("next_cursor")
        .limit(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkitFulfillment.create(request) -> CreateTestkitFulfillmentResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.testkitFulfillment().create(
    CreateTestkitFulfillmentBody
        .builder()
        .shippingDetails(
            CreateTestkitFulfillmentShippingDetails
                .builder()
                .receiverName("receiver_name")
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zip("zip")
                .country("country")
                .phoneNumber("phone_number")
                .build()
        )
        .items(
            Arrays.asList(
                CreateTestkitFulfillmentItemBody
                    .builder()
                    .labTestId("lab_test_id")
                    .quantity(1)
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**shippingDetails:** `CreateTestkitFulfillmentShippingDetails` 
    
</dd>
</dl>

<dl>
<dd>

**items:** `List<CreateTestkitFulfillmentItemBody>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkitFulfillment.getOrders(testkitFulfillmentId) -> ListTestkitFulfillmentOrdersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.testkitFulfillment().getOrders(
    "testkit_fulfillment_id",
    GetOrdersTestkitFulfillmentRequest
        .builder()
        .nextCursor("next_cursor")
        .limit(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkitFulfillmentId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkitFulfillment.get(testkitFulfillmentId) -> ClientFacingTestkitFulfillment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.testkitFulfillment().get(
    "testkit_fulfillment_id",
    GetTestkitFulfillmentRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkitFulfillmentId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compendium
<details><summary><code>client.compendium.search(request) -> SearchCompendiumResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.compendium().search(
    SearchCompendiumBody
        .builder()
        .mode(SearchMode.CANONICAL)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**mode:** `SearchMode` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**query:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**cptCodes:** `Optional<List<String>>` 
    
</dd>
</dl>

<dl>
<dd>

**loincSetHash:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**labs:** `Optional<List<CompendiumSearchLabs>>` 
    
</dd>
</dl>

<dl>
<dd>

**includeRelated:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compendium.convert(request) -> ConvertCompendiumResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.compendium().convert(
    ConvertCompendiumBody
        .builder()
        .targetLab(CompendiumSearchLabs.LABCORP)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `Optional<List<String>>` 
    
</dd>
</dl>

<dl>
<dd>

**targetLab:** `CompendiumSearchLabs` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compendium.searchOrderableTests(request) -> SearchOrderableTestsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.compendium().searchOrderableTests(
    SearchOrderableTestsBody
        .builder()
        .targetLab(CompendiumSearchLabs.LABCORP)
        .providerIds(
            Arrays.asList("provider_ids")
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**providerIds:** `List<String>` 
    
</dd>
</dl>

<dl>
<dd>

**targetLab:** `CompendiumSearchLabs` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**perProviderLimit:** `Optional<Integer>` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabAccount
<details><summary><code>client.labAccount.getTeamLabAccounts() -> GetTeamLabAccountsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labAccount().getTeamLabAccounts(
    GetTeamLabAccountsLabAccountRequest
        .builder()
        .labAccountId("lab_account_id")
        .status(LabAccountStatus.ACTIVE)
        .labSlug(Labs.AYUMETRIX)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `Optional<LabAccountStatus>` 
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `Optional<Labs>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OrderTransaction
<details><summary><code>client.orderTransaction.getTransaction(transactionId) -> GetOrderTransactionResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.orderTransaction().getTransaction(
    "transaction_id",
    GetTransactionOrderTransactionRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orderTransaction.getTransactionResult(transactionId) -> LabResultsRaw</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.orderTransaction().getTransactionResult(
    "transaction_id",
    GetTransactionResultOrderTransactionRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orderTransaction.getTransactionResultPdf(transactionId) -> InputStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated: use `POST /v3/order_transaction/{transaction_id}/create_result_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.orderTransaction().getTransactionResultPdf(
    "transaction_id",
    GetTransactionResultPdfOrderTransactionRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orderTransaction.createTransactionResultUrl(transactionId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the transaction's merged result PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.orderTransaction().createTransactionResultUrl(
    "transaction_id",
    CreateTransactionResultUrlOrderTransactionRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Testkit
<details><summary><code>client.testkit.register(request) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.testkit().register(
    RegisterTestkitRequest
        .builder()
        .sampleId("sample_id")
        .patientDetails(
            PatientDetailsWithValidation
                .builder()
                .firstName("first_name")
                .lastName("last_name")
                .dob("dob")
                .gender(Gender.FEMALE)
                .phoneNumber("phone_number")
                .email("email")
                .build()
        )
        .patientAddress(
            PatientAddressWithValidation
                .builder()
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zip("zip")
                .country("country")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `Optional<String>` — The user ID of the patient. If it differs from the user currently associated with the unregistered testkit order, the order is rebound to this user at registration time. The user must exist on the same team as the order. If omitted, the order's existing user is kept.
    
</dd>
</dl>

<dl>
<dd>

**sampleId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `PatientAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**physician:** `Optional<PhysicianCreateRequestBase>` 
    
</dd>
</dl>

<dl>
<dd>

**healthInsurance:** `Optional<HealthInsuranceCreateRequest>` 
    
</dd>
</dl>

<dl>
<dd>

**consents:** `Optional<List<Consent>>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkit.createOrder(request) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an order for an unregistered testkit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.testkit().createOrder(
    CreateRegistrableTestkitOrderRequest
        .builder()
        .userId("user_id")
        .labTestId("lab_test_id")
        .shippingDetails(
            ShippingAddressWithValidation
                .builder()
                .receiverName("receiver_name")
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zip("zip")
                .country("country")
                .phoneNumber("phone_number")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**labTestId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**shippingDetails:** `ShippingAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**passthrough:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**patientCommunicationOverride:** `Optional<PatientCommunicationOverride>` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Order
<details><summary><code>client.order.resendEvents(request) -> ResendWebhookResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replay a webhook for a given set of orders
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.order().resendEvents(
    ResendWebhookBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderIds:** `Optional<List<String>>` 
    
</dd>
</dl>

<dl>
<dd>

**startAt:** `Optional<OffsetDateTime>` 
    
</dd>
</dl>

<dl>
<dd>

**endAt:** `Optional<OffsetDateTime>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Insurance
<details><summary><code>client.insurance.searchGetPayorInfo() -> List&amp;lt;ClientFacingPayorSearchResponse&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.insurance().searchGetPayorInfo(
    SearchGetPayorInfoInsuranceRequest
        .builder()
        .insuranceName("insurance_name")
        .provider(PayorCodeExternalProvider.CHANGE_HEALTHCARE)
        .providerPayorId("provider_payor_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**insuranceName:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<PayorCodeExternalProvider>` 
    
</dd>
</dl>

<dl>
<dd>

**providerPayorId:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.insurance.searchPayorInfo(request) -> List&amp;lt;ClientFacingPayorSearchResponseDeprecated&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.insurance().searchPayorInfo(
    PayorSearchRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**insuranceName:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<PayorCodeExternalProvider>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**providerId:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.insurance.searchDiagnosis() -> List&amp;lt;ClientFacingDiagnosisInformation&amp;gt;</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.insurance().searchDiagnosis(
    SearchDiagnosisInsuranceRequest
        .builder()
        .diagnosisQuery("diagnosis_query")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**diagnosisQuery:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Payor
<details><summary><code>client.payor.createPayor(request) -> ClientFacingPayor</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.payor().createPayor(
    CreatePayorBody
        .builder()
        .name("name")
        .address(
            Address
                .builder()
                .firstLine("first_line")
                .country("country")
                .zip("zip")
                .city("city")
                .state("state")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**address:** `Address` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Optional<PayorCodeExternalProvider>` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**providerPayorId:** `Optional<String>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabReport
<details><summary><code>client.labReport.parserCreateJob(request) -> ParsingJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a parse job, uploads the file(s) to provider, persists the job row,
and starts the ParseLabReport. Returns a generated job_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labReport().parserCreateJob(
    null,
    CreateLabReportParserJobBody
        .builder()
        .userId("user_id")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.labReport.parserGetJob(jobId) -> ParsingJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the parse job status and stored result if completed.

Returns:
    ParseLabResultJobResponse with job status and parsed data (if complete)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.labReport().parserGetJob(
    "job_id",
    ParserGetJobLabReportRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**jobId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Checkout
<details><summary><code>client.checkout.createCheckoutSession(request) -> CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a checkout session for a quote.

Retries carrying the same X-Idempotency-Key attach to the existing session
and return its identifiers; omitting the key deliberately creates a fresh
attempt. The session expires at the quote's expiry or 24 hours after
creation, whichever comes first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().createCheckoutSession(
    CreateCheckoutSessionBody
        .builder()
        .quoteId("quote_id")
        .userId("user_id")
        .payment(
            CheckoutSessionPayment
                .builder()
                .flow(CheckoutSessionPaymentFlow.HOSTED_CHECKOUT)
                .build()
        )
        .patientDetails(
            PatientDetailsWithValidation
                .builder()
                .firstName("first_name")
                .lastName("last_name")
                .dob("dob")
                .gender(Gender.FEMALE)
                .phoneNumber("phone_number")
                .email("email")
                .build()
        )
        .patientAddress(
            PatientAddressWithValidation
                .builder()
                .firstLine("first_line")
                .city("city")
                .state("state")
                .zip("zip")
                .country("country")
                .build()
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**quoteId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**payment:** `CheckoutSessionPayment` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `PatientAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**appointment:** `Optional<CheckoutSessionAppointment>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.getCheckoutSession(checkoutSessionId) -> CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the checkout session snapshot.

In-flight sessions reflect live workflow state; terminal sessions are
served from the persisted snapshot. A read arriving moments after session
creation can 404 until the workflow's first persistence write commits.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().getCheckoutSession(
    "checkout_session_id",
    GetCheckoutSessionCheckoutRequest
        .builder()
        .includePayment(true)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkoutSessionId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**includePayment:** `Optional<Boolean>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.createCheckoutSessionReceiptUrl(checkoutSessionId) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the checkout session's receipt PDF.

The receipt is available once the card payment is captured. Until then the card is only authorized and this
returns 404. It shows the tests ordered and the lab performing them, then the quote's lines, with those paid directly
to the lab grouped under its name, with their subtotal when there is more than one. Then the subtotal, sales tax,
the total and who to contact with questions. A receipt keeps the layout it was first created with, so older receipts
can differ.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().createCheckoutSessionReceiptUrl(
    "checkout_session_id",
    CreateCheckoutSessionReceiptUrlCheckoutRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkoutSessionId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.confirmCheckoutSession(checkoutSessionId) -> CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Confirm the checkout session after completing payment.

In-flight sessions verify payment against the channel (Stripe) and report
order progress; terminal sessions return the persisted snapshot untouched.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().confirmCheckoutSession(
    "checkout_session_id",
    ConfirmCheckoutSessionCheckoutRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkoutSessionId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.listAddenda() -> ListCheckoutAddendaResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().listAddenda(
    ListAddendaCheckoutRequest
        .builder()
        .nextCursor("next_cursor")
        .limit(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nextCursor:** `Optional<String>` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.createAddendum(request) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().createAddendum(
    CreateCheckoutAddendumBody
        .builder()
        .description("description")
        .lineItems(
            Arrays.asList(
                CheckoutAddendumLineItem
                    .builder()
                    .publicLineItemCode(CheckoutAddendumLineItemPublicLineItemCode.ORDER)
                    .code("code")
                    .description("description")
                    .calculationType(CheckoutAddendumCalculationType.FIXED)
                    .taxCategory(TaxLineCategory.LAB)
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**description:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**currency:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**lineItems:** `List<CheckoutAddendumLineItem>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.getAddendum(addendumId) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().getAddendum(
    "addendum_id",
    GetAddendumCheckoutRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.updateAddendum(addendumId, request) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().updateAddendum(
    "addendum_id",
    UpdateCheckoutAddendumBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**currency:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**lineItems:** `Optional<List<CheckoutAddendumLineItem>>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.submitAddendum(addendumId) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().submitAddendum(
    "addendum_id",
    SubmitAddendumCheckoutRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.archiveAddendum(addendumId) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().archiveAddendum(
    "addendum_id",
    ArchiveAddendumCheckoutRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.createQuote(request) -> CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().createQuote(
    CreateCheckoutQuoteBody
        .builder()
        .orderSet(
            CreateCheckoutQuoteBodyOrderSet.singleLabTest(
                CheckoutOrderSetSingleLabTestRequest
                    .builder()
                    .labTestId("lab_test_id")
                    .build()
            )
        )
        .modality(LabTestCollectionMethod.TESTKIT)
        .priority(true)
        .usState("us_state")
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderSet:** `CreateCheckoutQuoteBodyOrderSet` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**modality:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**priority:** `Boolean` 
    
</dd>
</dl>

<dl>
<dd>

**usState:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**checkoutAddendumId:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**walkInCollectionNetworks:** `Optional<List<WalkInCollectionNetworkSlug>>` — The collection network whose PSC the patient will visit, at most one. Required when the lab fee is paid to the lab or the customer, as for Labcorp orders in NY, NJ and RI and for orders on the customer's own lab account elsewhere, since the PSC then decides who is paid the draw fee. Without one, the draw is priced at the highest draw fee across the networks the team can book for the lab and state.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.refineQuote(quoteId, request) -> CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().refineQuote(
    "quote_id",
    RefineCheckoutQuoteBody
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quoteId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `Optional<Boolean>` 
    
</dd>
</dl>

<dl>
<dd>

**walkInCollectionNetworks:** `Optional<List<WalkInCollectionNetworkSlug>>` — Replaces the quote's collection network, at most one, and prices the draw again. A network can't be removed.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.getQuote(quoteId) -> CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.checkout().getQuote(
    "quote_id",
    GetQuoteCheckoutRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quoteId:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Aggregate
<details><summary><code>client.aggregate.queryOne(userId, request) -> AggregationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.aggregate().queryOne(
    "user_id",
    QueryBatch
        .builder()
        .timeframe(
            QueryBatchTimeframe.of(
                RelativeTimeframe
                    .builder()
                    .anchor("anchor")
                    .past(
                        Period
                            .builder()
                            .unit(PeriodUnit.MINUTE)
                            .build()
                    )
                    .build()
            )
        )
        .queries(
            Arrays.asList(
                Query
                    .builder()
                    .select(
                        Arrays.asList(
                            QuerySelectItem.of(
                                AggregateExpr
                                    .builder()
                                    .arg(
                                        AggregateExprArg.of(
                                            SleepColumnExpr
                                                .builder()
                                                .sleep(SleepColumnExprSleep.ID)
                                                .build()
                                        )
                                    )
                                    .func(AggregateExprFunc.MEAN)
                                    .build()
                            )
                        )
                    )
                    .build()
            )
        )
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**accept:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**timeframe:** `QueryBatchTimeframe` 
    
</dd>
</dl>

<dl>
<dd>

**queries:** `List<Query>` 
    
</dd>
</dl>

<dl>
<dd>

**config:** `Optional<QueryConfig>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aggregate.getResultTableForContinuousQuery(userId, queryIdOrSlug) -> AggregationResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.aggregate().getResultTableForContinuousQuery(
    "user_id",
    "query_id_or_slug",
    GetResultTableForContinuousQueryAggregateRequest
        .builder()
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**queryIdOrSlug:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**accept:** `String` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aggregate.getTaskHistoryForContinuousQuery(userId, queryIdOrSlug) -> ContinuousQueryTaskHistoryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```java
client.aggregate().getTaskHistoryForContinuousQuery(
    "user_id",
    "query_id_or_slug",
    GetTaskHistoryForContinuousQueryAggregateRequest
        .builder()
        .nextCursor("next_cursor")
        .limit(1)
        .build()
);
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**queryIdOrSlug:** `String` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `Optional<String>` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `Optional<Integer>` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

