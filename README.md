# wenova-microservices-go

Go client for **Wenova Microservices**: SMS/OTP (`smsotp`) and WENOVA Link **address** APIs — same HTTP behavior as `wenova-sms-otp` and `wenova-address` from `Wenova-Microservices-dev-api`.

**Module:** `github.com/Wenova-Co-LTD/wenova-microservices-go`

## Features

- Send SMS/OTP via `POST /sms/package`
- Query provinces, districts, and villages via WENOVA Link address endpoints
- Support custom base URL and `WENOVA_API_URL` environment variable

## Installation

```bash
go get github.com/Wenova-Co-LTD/wenova-microservices-go@v0.1.0
```

Use `@latest` or a concrete tag after you push tags to GitHub.

## Usage

### SMS/OTP

```go
import (
	"context"

	"github.com/Wenova-Co-LTD/wenova-microservices-go/address"
	"github.com/Wenova-Co-LTD/wenova-microservices-go/smsotp"
)

func example(ctx context.Context) error {
	// Use token
	_, err := smsotp.SendOtp(ctx, smsotp.SendOtpRequest{
		Header: "WNV-OTP", PhoneNumber: "2012345678",
		Message: "Code: 123456", Token: "...", UsePackage: true,
	})
	if err != nil {
		return err
	}

	// Or use ScriptID
	_, err = smsotp.SendOtp(ctx, smsotp.SendOtpRequest{
		Header: "WNV-OTP", PhoneNumber: "2012345678",
		Message: "Code: 123456", ScriptID: 1, UsePackage: true,
	})
	if err != nil {
		return err
	}

	// Address example
	_, err = address.GetProvinces(ctx, address.Options{
		PluginKey: "your-key",
		KW:        "vien",
		Lang:      "lao",
	})
	return err
}
```

### Address

Use:

- `address.GetProvinces`
- `address.GetProvinceById`
- `address.GetDistrictsByProvince`
- `address.GetDistrictById`
- `address.GetVillagesByDistrict`
- `address.GetVillageById`

`PluginKey` is required, with optional `KW` and `Lang`.

## API Reference

### SMS/OTP

- `smsotp.SendOtp(ctx, smsotp.SendOtpRequest{...})`
- At least one of `Token` or `ScriptID` is required
- `UsePackage` deducts from SMS package

### Address

- `address.Options{PluginKey, KW, Lang, BaseURL}`
- `PluginKey` is required
- `KW` and `Lang` are optional

## Base URL

Set `WENOVA_API_URL`, or pass `BaseURL` in `smsotp.SendOtpRequest` and `address.Options`.

## Error Handling

- Returns `error` when request fails (non-2xx or network error)
- Returns `error` if both `Token` and `ScriptID` are missing
- Returns `error` if `PluginKey` is missing

## Wenova business codes (request rejected)

When Wenova rejects a request by business rule, SDKs return the API error message.

### wenova-address HTTP errors (request rejected)

| Code | Message (EN) | Cause | What to do |
| --- | --- | --- | --- |
| 60101 | Plugin key (key) query parameter is required | Query parameter key is missing or empty. | Pass pluginKey as key on every request (NPM does this automatically). |
| 60102 | Plugin key is valid but not enabled for address API | activationKey belongs to another plugin, not the address plugin. | Buy or activate the Address plugin in Dashboard → Plugin and use its activationKey. |
| 60103 | User plugin subscription is not active | key is not a valid activationKey, API token, or script token. | Check the key in Dashboard → Plugin or Dashboard → Key; renew token if needed. |
| 60104 | Invalid province, district, or village id in URL | :id, :provinceId, or :districtId in the URL is not a positive integer. | Use numeric IDs returned from a previous list response. |
| 90101 | Request validation failed | Other DTO / query validation failures. | Fix request per endpoint documentation. |
| 30501 | SMS rate limit exceeded | Rate limit exceeded. | Slow down and retry after a short wait. |
| 90901 | Internal server error | Unexpected server failure. | Retry later; contact support if it persists. |

### Common SDK-side validation messages

| Message | Meaning | Action |
| --- | --- | --- |
| `either token or scriptId is required` | SMS/OTP request is missing both auth options | Provide `Token` or `ScriptID` |
| `pluginKey is required` | Address request has no plugin key | Provide a valid `PluginKey` |

### wenova-sms-otp HTTP errors (request rejected)

| Code | Message (EN) | Cause | What to do |
| --- | --- | --- | --- |
| 30101 | Either token or scriptid is required | POST `/sms/package` body has neither token nor scriptId. | Send token or scriptid from Dashboard -> Key (at least one). |
| 30102 | Links are not allowed in SMS messages | Message contains URL, www., domain, or short link. | Remove links from the message body. |
| 90101 | Request validation failed | DTO validation (e.g. phoneNumber must start with 20, message max 500 chars). | Fix fields per API schema; see details in response when present. |
| 30105 | SMS package quota is insufficient | usePackage is true but active SMS package has insufficient segments. | Buy or renew a package, or set usePackage to false and use wallet balance. |
| 30106 | Wallet balance is insufficient for SMS segments | usePackage is false and wallet balance is below segment charge (250 LAK per segment). | Top up wallet in Dashboard -> Top-up. |
| 30107 | User must be verified before sending SMS | POST `/sms` only: account identity not verified. | Complete verification at `/verify` before using Bearer SMS API. |
| 30108 | User account is not active | Account has been deactivated. | Contact support to restore the account. |
| 10201 | Authorization header is required | POST `/sms` or other protected routes without Bearer header. | Set Authorization: Bearer YOUR_ACCESS_TOKEN. |
| 10202 | Access token has expired | JWT expired. | Log in again or refresh token via POST `/auth/refresh-token`. |
| 10203 | Access token is invalid | JWT signature invalid or malformed. | Obtain a new token from login. |
| 30307 | SMS API token not found | token in body does not match any script record. | Copy a valid token from Dashboard -> Key; renew if needed. |
| 30308 | SMS scriptId not found | scriptId in body does not match any script record. | Copy Script ID from Dashboard -> Key. |
| 30302 | Wallet not found for user | User has no wallet record. | Ensure wallet exists; contact support if missing. |
| 30303 | SMS package not found | usePackage is true but user has no active SMS package. | Purchase a package in Dashboard -> OTP SMS Package. |
| 30305 | User not found | POST `/sms`: invalid authenticated user. | Ensure account exists and session is valid. |
| 30306 | User has no API token; complete verification first | POST `/sms`: verified user but script token not generated. | Complete verification so API token is issued in Dashboard -> Key. |
| 30501 | SMS rate limit exceeded | Rate limit exceeded (Throttler). | Slow down requests and retry after a short wait. |
| 90901 | Internal server error | Unexpected server failure. | Retry later; contact support if it persists. |

### SMS delivery status (in response data)

After POST `/sms/package` or POST `/sms` succeeds at HTTP level, the data object includes `resultCode` and `resultDesc` from the SMS gateway. Wallet or package is deducted only when sending succeeds.

| Status | Message (EN) | Cause | What to do |
| --- | --- | --- | --- |
| 20000 | success (or resultDesc contains `success`) | SMS gateway accepted and sent the message. | Treat as delivered; wallet or package was charged. |
| (empty / null) | No resultCode yet | Gateway did not return a result, request failed before LTC, or SMS is scheduled for later. | If scheduleAt is set, wait for the cron job; otherwise retry or call POST `/sms/check-error`. |
| Other | resultDesc / developerMessage from gateway | Operator rejected or failed the message (invalid header, blocked number, etc.). | Read resultDesc and developerMessage; fix header/number/message and retry. |

## Parity with Node Packages

- SMS/OTP matches `wenova-sms-otp` from `Wenova-Microservices-dev-api/npm-package`
  - Endpoint: `POST /sms/package`
- Address matches `wenova-address` from `Wenova-Microservices-dev-api/wenova-link`
  - Endpoints: `GET /npm-provinces`, `/npm-provinces/{id}`, `/npm-districts/by-province/{provinceId}`, `/npm-districts/{id}`, `/npm-vilages/by-district/{districtId}`, `/npm-vilages/{id}`
