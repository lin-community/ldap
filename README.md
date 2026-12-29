# ldap

English | [简体中文](README.zh-CN.md)

Pure-Lin LDAPv3 client and Sans-IO RFC 4511/4515 codec reusing `asn1` and `tls`. Includes Simple Bind & SASL PLAIN/EXTERNAL framing, StartTLS (`1.3.6.1.4.1.1466.20037`), complete RFC 4515 filter parser/encoder, strict filter/DN injection escaping, BER anti-bomb limits, and `defer` password byte zeroization.

## Dependencies

- `lin-community/asn1` (`^0.1.3`) — strict BER/DER TLV parser & encoder
- `lin-community/tls` (`^0.5.0`) — LDAPS and StartTLS TLS 1.3 transport
- `lin-community/bytes` (`^0.3.6`) — byte-slice, hex, and cloning helpers

## Installation

```toml
[dependencies]
"lin-community/ldap" = "0.1.0"
```

Requires Lin `>=0.22.0`.

## Quick Start

```lin
let safe = EscapeFilterValue(userInput)
let filter = try ParseFilter("(&(objectClass=person)(uid=${safe}))")
let wire = try EncodeMessage(LdapMessage{
	messageId: 1
	op: .SearchRequest(SearchRequest{
		baseObject: "dc=example,dc=com"
		filter: filter
		attributes: ["cn", "mail"]
	})
})
```

## Security Guarantees

- Reuses `asn1.ParseDerWithLimits` — zero duplicate BER parser; rejects indefinite length and enforces `maxMessageBytes`, `maxDepth`, `maxNodes`, `maxAttributes`, `maxValuesPerAttr`, and `maxEntries`.
- `EscapeFilterValue` (RFC 4515) and `EscapeDnValue` (RFC 4514) defend against filter and DN injection.
- `ZeroizeBytes` runs via `defer` on credential/password buffers in `BuildSaslPlainCreds`, `EncodeMessage`, `BindSimple`, and `BindSaslPlain`.
- Transport client (`client.lin`) is guarded with `@file:When(BuildTarget.HAS_NET)` so the Sans-IO codec stays portable across `native`, `x86_64-linux`, `wasm32-wasi`, and `js-none`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
