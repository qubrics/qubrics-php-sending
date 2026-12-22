# Changelog

## 3.1.0 (2026-12-23)

### Features

- Send requests to `https://api.qubrics.com/v1` by default. `https://smtp.qubrics.com/api/v1` still works as an explicit base URL.
- Keep sending delegated upload completions to `https://smtp.qubrics.com/api/v1` on the default base URL. If you restrict outbound traffic by host, allow both hosts.

## 3.0.1 (2026-12-21)

### Fixes

- Keep a model's default value when the constructor receives `null` for a field that is not nullable.
- Match attachment ID patterns in UTF-8 mode.
- Accept `smx_int_` integration keys. They need `qubrics/core` 3.1.0 or newer.

## 3.0.0 (2026-11-06)

### Qubrics rename

- Emit both upload-token header names when either token form is supplied.

- Publish as `qubrics/sending` at 3.0.0 with `Qubrics\` namespaces and Qubrics service defaults.
- Keep existing credential prefixes, OAuth/custom URL configuration and compatibility wire names.

### Features

- Add one delivery group or a list of `delivery_group` IDs to email send requests.

## 2.1.1 (2026-09-16)

### Security

- Require Guzzle `^7.15.5`, PSR7 `^2.13.1`, and core `^2.1.1` for HTTP security fixes. If you use a custom persistent cookie jar, follow the [upgrade warning](README.md#installation) before updating.

## 2.1.0 (2026-09-11)

- Add `WithAccessToken` factories for REST OAuth tokens and callable providers.
- Require core 2.1 for OAuth authentication and retry handling.

## 2.0.0 (2026-09-08)

- Add `sendingGetConnection()` for side-effect-free connection checks.
- Include attachment upload clients and current generated models.
- Require core 2.0 for the Sending credential surface and owner-approved agent tokens.
- Reject malformed JSON consistently in synchronous and asynchronous responses.
- Validate missing required fields without passing null to string or pattern constraints.
- Preserve inline and uploaded attachment forms without requiring fields from both variants; nullable attachment getters and omitted encoding defaults are documented in the [migration guide](https://github.com/Sendmux/sendmux-sdk/blob/main/packages/php/UPGRADING.md).
