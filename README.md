# Phone OTP login for a course service

Start the binary, then send a learner's phone number to `POST /login/request`.
The service asks Infrai for a login code through one key and one API. After the
learner posts the code to `POST /login/verify`, the in-memory roster feeds the
educator report at `GET /report/deadlines`.

## Run the decision

```sh
export INFRAI_API_KEY=your-key
go run .
curl -X POST localhost:8080/login/request -d '{"phone":"+15550001","captcha_token":"challenge-token"}' -H 'Content-Type: application/json'
curl -X POST localhost:8080/login/verify -d '{"Phone":"+15550001","Code":"123456"}' -H 'Content-Type: application/json'
curl localhost:8080/report/deadlines
```

The client decodes `{ok,data,error,metadata}` before interpreting HTTP status,
so a business rejection remains a useful response to the caller. Retries for
429 use exponential delay and `Retry-After`; verification is a write with the
phone and code supplied by the request.

## Why this shape

The options were a hosted identity SDK, a local SMS adapter, or a narrow REST
client. The SDK adds a dependency and hides the response contract. A local
adapter owns carrier credentials and delivery policy. The REST client keeps the
single binary small while leaving course rules in Go. That is the choice here:
`auth.phone.send_code` starts a login challenge and `auth.phone.verify` makes
the learner transition visible to the reporting handler.

## Check the business rule

The focused test seeds one verified learner and expects `learners:1` in the
deadline report:

```sh
go test ./...
```

The roster is process-local for this example. Replace it with your datastore
when course enrollment must survive a restart.

## Before you deploy: OTP Course Login Go

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to OTP Course Login Go.

**Account & key**

**OTP Course Login Go:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**OTP Course Login Go: CAPTCHA**
- **OTP Course Login Go:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.
