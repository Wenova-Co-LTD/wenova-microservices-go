# wenova-microservices-go

Go client for **Wenova Microservices**: SMS/OTP (`smsotp`) and WENOVA Link **address** APIs — same HTTP behavior as [`npm-package`](../npm-package) and [`wenova-link`](../wenova-link).

**Module:** `github.com/Wenova-Co-LTD/wenova-microservices-go`

## Install

```bash
go get github.com/Wenova-Co-LTD/wenova-microservices-go@v0.1.0
```

Use `@latest` or a concrete tag after you push tags to GitHub.

## Local replace (monorepo / dev)

```go
replace github.com/Wenova-Co-LTD/wenova-microservices-go => ../path/to/Wenova-Microservices-dev-api/wenova-go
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

	_, err = address.GetProvinces(ctx, address.Options{PluginKey: "your-key", KW: "vien"})
	return err
}
```

## Packages

| Import path | Role |
|-------------|------|
| `.../smsotp` | `POST /sms/package` |
| `.../address` | `GET /npm-provinces`, `/npm-districts`, `/npm-vilages`, … |

Shared: env **`WENOVA_API_URL`**, default base `https://apimicroservices.wenova.fun`.

## Publish checklist

1. Push this folder’s contents to [`Wenova-Co-LTD/wenova-microservices-go`](https://github.com/Wenova-Co-LTD/wenova-microservices-go) (root of repo = this `wenova-go` tree, or adjust `module` if you use a subfolder).
2. Tag a release: `git tag v0.1.0 && git push origin v0.1.0`

Do **not** run `echo "# ..." >> README.md` if `README.md` already exists — it would append a second title. Edit the file instead (this repo already has the header above).
