# wenova-microservices-go

Go client for **Wenova Microservices**: SMS/OTP (`smsotp`) and WENOVA Link **address** APIs — same HTTP behavior as `wenova-sms-otp` and `wenova-address` from `Wenova-Microservices-dev-api`.

**Module:** `github.com/Wenova-Co-LTD/wenova-microservices-go`

## Install

```bash
go get github.com/Wenova-Co-LTD/wenova-microservices-go@v0.1.0
```

Use `@latest` or a concrete tag after you push tags to GitHub.

## Local replace (monorepo / dev)

```go
replace github.com/Wenova-Co-LTD/wenova-microservices-go => ../path/to/wenova-microservices-go
```

## Use both packages

```go
import (
	"context"

	"github.com/Wenova-Co-LTD/wenova-microservices-go/address"
	"github.com/Wenova-Co-LTD/wenova-microservices-go/smsotp"
)

func example(ctx context.Context) error {
	_, err := smsotp.SendOtp(ctx, smsotp.SendOtpRequest{
		Header: "WNV-OTP", PhoneNumber: "2012345678",
		Message: "Code: 123456", Token: "...", UsePackage: true,
	})
	if err != nil {
		return err
	}

	_, err = address.GetProvinces(ctx, address.Options{
		PluginKey: "your-key",
		KW:        "vien",
		Lang:      "lao",
	})
	return err
}
```

### Address options (maps to `wenova-address`)

- `PluginKey` -> query param `key` (required)
- `KW` -> `kw` (optional)
- `Lang` -> `lang` (optional: `lao`|`lo`|`en`|`english`|`eng`)
- `BaseURL` -> overrides `WENOVA_API_URL` / default

### SMS/OTP request (maps to `wenova-sms-otp`)

- Provide at least one of `Token` or `ScriptID`
- `UsePackage` deducts from SMS package
- `BaseURL` is optional

## Packages

| Import path | Role |
|-------------|------|
| `.../smsotp` | `POST /sms/package` |
| `.../address` | `GET /npm-provinces`, `/npm-provinces/{id}`, `/npm-districts/by-province/{provinceId}`, `/npm-districts/{id}`, `/npm-vilages/by-district/{districtId}`, `/npm-vilages/{id}` |

Shared: env **`WENOVA_API_URL`**, default base `https://apimicroservices.wenova.fun`.

## Publish checklist

1. Push this folder’s contents to [`Wenova-Co-LTD/wenova-microservices-go`](https://github.com/Wenova-Co-LTD/wenova-microservices-go) (root of repo = this `wenova-go` tree, or adjust `module` if you use a subfolder).
2. Tag a release: `git tag v0.1.0 && git push origin v0.1.0`

Do **not** run `echo "# ..." >> README.md` if `README.md` already exists — it would append a second title. Edit the file instead (this repo already has the header above).
