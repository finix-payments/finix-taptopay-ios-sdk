# Changelog

All notable changes to FinixTapToPaySDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.4.3] - 2026-12-15

### Added

- The SDK sends five client headers on every Finix API request: `X-Finix-App-Version` (the `CFBundleShortVersionString` of your app), `X-Finix-Referrer-Source-Version` (the SDK version), `X-Finix-Client-Platform` (`ios`), `X-Finix-OS-Version` (for example `18.2`) and `X-Finix-Device-Model` (the hardware model identifier, for example `iPhone15,2`). The headers carry no personal data. You do not need to change your integration.

### Changed

- The `Response status:` log now also carries the request path and the `logref` in its message, for example `Response status: 200 /card_reader/transfers [logref: 8f1c2e7a-…]`. The path has no host and no query string.
- The SDK logs `finix_application_id` on every log once the merchant response returns it. No public API change.

### Fixed

- `TapToPayError.logref` and the `logref` log attribute held the ID twice (`<id>, <id>`) for responses that carry the `x-request-id` header twice. They now hold it once.

## [1.4.2] - 2026-12-01

### Added

- `TapToPayTransactionResult.isPending`: `true` when the transfer state is `PENDING`.

### Changed

- A transfer in the `PENDING` state now returns a result and emits `.success`. Before, the SDK threw `.transactionFailed("Transaction failed")` for `PENDING`, although the backend had created the transfer. The Finix backend can return `PENDING` for any refund. This matches the PAX SDK. A returned result now has `transferState` `SUCCEEDED` or `PENDING`. If your app treats every returned result as paid, check `isPending` first. `FAILED` and unknown states still throw `.transactionFailed`.

## [1.4.1] - 2026-11-09

### Added

- `TapToPayConfiguration(consoleNetworkLoggingEnabled:)`: set it to `true` to print each Finix API request and response (method, URL, headers, status, duration and JSON body) to the Xcode console. The output stays on the device and never goes to Finix. The SDK redacts the `Authorization` header, tokens and the encrypted card data. The default is `false`. Enable it in debug builds only.
- `TapToPaySDKMetadata.version`: the SDK version string, for example to include in your own logs or support requests.

### Changed

- The SDK's remote logs follow consistent conventions. Each message starts with a tag that names the SDK area, such as `[READER]`, `[LINK]` or `[TXN]`, and variable data moves into attributes. Some setup and lifecycle messages are now `debug` level, so they no longer leave the device. `LOGGING.md` lists the tags.
- The SDK prints its logs to the Xcode console in debug builds of your app only. Release builds no longer print them. The console output comes from the `FinixTapToPaySDKDatadog` adapter.

## [1.4.0] - 2026-10-30

### Changed

- CI/CD migrated from Xcode Cloud to Fastlane with GitHub Actions. Unit tests now run on every PR.
- Reduced verbose logging. Sensitive data (JWTs, device IDs, transaction IDs) no longer appears in remote logs. Transfer IDs and logrefs are preserved as DataDog attributes for support correlation.

## [1.3.0] - 2026-10-15

### Added

- `FinixTapToPay.configurationProgress`: the reader configuration progress (0–100) that Apple reports. While values arrive, show a determinate progress indicator, as Apple's Tap to Pay on iPhone guidelines require. The SDK reads these values from Apple's `PaymentCardReader.events`.
- `TapToPayError.Code` cases for reader-state failures: `readerBusy`, `sessionInvalidated`, `requestInterrupted`, `prepareExpired`, `readerMemoryFull` and `passcodeDisabled`. Several of these Apple errors previously arrived as `unknown`. The README's error table lists the recommended handling for each. Add `@unknown default` to switches over `error.code` so future codes do not break your build.

### Fixed

- The SDK builds on Xcode 26.3. 1.2.0 and 1.2.1 were compiled with a newer Swift toolchain, and Xcode 26.3 rejected their module interface with errors such as `Expected '{' in struct`.
- `prepareReader()`, `isAccountLinked()`, `linkAccount()` and the card read in `startTransaction` now run one at a time, across every `FinixTapToPay` instance in the app. Overlapping calls, such as a warm-up prepare during a transaction, no longer fail because the reader is busy.

## [1.2.1] - 2026-10-05

### Added

- `TapToPayError.logref`: the Finix `logref` (the `x-request-id` header) of the API response behind the error (`nil` for reader-side failures and when no response arrived). Quote it to Finix support.

### Changed

- **Breaking:** `TapToPayError` is now a struct. Its `code` (a `TapToPayError.Code`) holds the error cases with unchanged payloads, and `logref` sits beside it. Switch over `error.code` instead of `error`, for example `if case .transactionCancelled = error.code` or `catch let error as TapToPayError where error.code == .accountAlreadyLinked`. `error as? TapToPayError`, `catch let error as TapToPayError` and `localizedDescription` are unchanged.
- Datadog is no longer built into the binary. The package now depends on `dd-sdk-ios` (from 3.6.1), which Swift Package Manager adds for you. An app that also uses Datadog no longer loads a second copy from this SDK, the source of the "Class … is implemented in both" warnings. The SDK logs to its own Datadog instance and never touches the app's.

### Fixed

- A transfer that Finix returns as `FAILED` now produces a single `.failure` event and a single `Transaction failed:` prefix; previously the SDK emitted the failure twice and doubled the prefix.

## [1.2.0] - 2026-10-01

### Added

- Optional `tipAmount`, `surchargeAmount` and `promptForSignature` on `startTransaction`, sent to Finix as `tip_amount`, `surcharge_amount` and `signature_pending` alongside the base `amount` — the same breakdown the PAX SDK sends; Apple's tap sheet shows `amount + tipAmount`
- Automatic MID resolution. The SDK now fetches the merchant's processor MID from the Finix
  merchants API and caches it per merchant. The fetch starts during reader preparation, in
  parallel with the token fetch.
- New `TapToPayError.midResolutionFailed` error. `startTransaction` throws it when the SDK
  cannot resolve the MID.

### Changed

- The SDK now sends `X-Finix-Referrer-Source: CARD_PRESENT_IOS_TAP_TO_PAY_SDK` on Finix API
  requests. The Finix API records this value as `created_via` on Transfer and Authorization
  resources. The previous value was `CARD_PRESENT_IOS_APP`.
- `tip_amount` and `surcharge_amount` are now always present in the transfer request (`0` when not provided), matching the PAX SDK
- Integrations on the deprecated initializer no longer control the MID. The SDK always uses
  the value it fetches from the Finix API.
- A MID fetch failure now fails the transaction with `TapToPayError.midResolutionFailed`.
- `TapToPayError` gained a case. Add `@unknown default` to switches over `TapToPayError` so
  future cases do not break your build.

### Deprecated

- `MerchantInfo.init(merchantId:merchantMid:merchantName:)` and the `merchantMid` property.
  The SDK ignores the supplied value. The next major version removes both. Use
  `init(merchantId:merchantName:)` and remove the `merchantMid:` argument.

## [1.0.1] - 2026-08-07

Initial public release.

### Added

- Tap to Pay on iPhone payments via Apple's `ProximityReader`, for iOS 18.1+ on iPhone XS and newer
- Sale, authorization and refund transaction types
- `async`/`await` API with a Combine `transactionEvents` publisher reporting transaction progress
- Apple ID account linking with cached status, force-refresh and cache clearing
- Automatic reader preparation on app foreground, and automatic re-preparation after each transaction
- Finix transfer submission built in — results carry `transferId` and `transferState`
- Optional `identityId` on `startTransaction` to associate a payment with a Finix Identity
- Buyer-facing UI localization through a BCP-47 language tag
- Privacy manifest (`PrivacyInfo.xcprivacy`) declaring collected diagnostics and required-reason API use
- `crashReportingEnabled` configuration flag to opt out of crash reporting
- `Sendable` and `Equatable` conformances across the public models
- Swift Package Manager distribution as a binary xcframework

### Security

- Payment tokens are never written to logs at any level
- Remote log threshold raised so on-device debug logging is not transmitted
- Merchant diagnostics attached per log entry, leaving a host app's own Datadog user info untouched
