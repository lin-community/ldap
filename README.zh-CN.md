# ldap

[English](README.md) | 简体中文

纯 Lin LDAPv3 客户端与 Sans-IO RFC 4511/4515 编解码库，复用 `asn1` 与 `tls`。支持 Simple Bind 与 SASL PLAIN/EXTERNAL 帧编码、StartTLS（`1.3.6.1.4.1.1466.20037`）、完整 RFC 4515 过滤器解析/编码、严格过滤器/DN 注入转义、BER 防炸弹限额以及 `defer` 口令字节清零。

## 依赖

- `lin-community/asn1` (`^0.1.3`) — 严格 BER/DER TLV 解析与编码
- `lin-community/tls` (`^0.5.0`) — LDAPS 与 StartTLS TLS 1.3 传输层
- `lin-community/bytes` (`^0.3.6`) — 字节切片、十六进制与克隆工具

## 安装

```toml
[dependencies]
"lin-community/ldap" = "0.1.2"
```

需要 Lin `>=0.22.0`。

## 快速开始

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

## 安全保障

- 直接复用 `asn1.ParseDerWithLimits`（零重复 BER 解析器），拒绝不定长编码并强制执行 `maxMessageBytes`、`maxDepth`、`maxNodes`、`maxAttributes`、`maxValuesPerAttr` 与 `maxEntries` 上限。
- 提供 `EscapeFilterValue`（RFC 4515）与 `EscapeDnValue`（RFC 4514）防止过滤器与 DN 注入。
- `BuildSaslPlainCreds`、`EncodeMessage`、`BindSimple`、`BindSaslPlain` 均通过 `defer ZeroizeBytes(...)` 及时清零口令缓冲。
- 网络传输客户端（`client.lin`）使用 `@file:When(BuildTarget.HAS_NET)` 隔离，Sans-IO 编解码核可跨 `native`、`x86_64-linux`、`wasm32-wasi`、`js-none` 编译。

## 性能基准

在 Apple Silicon (`aarch64-macos`) 上使用 `Lin 0.22.0-rc.1`（`lin bench . --samples 5 --time 200ms`）实测结果：

| 基准项 | `0.1.1` | `0.1.2` | 加速比 | 内存 / 分配（`0.1.2`） |
|---|---|---|---|---|
| `BenchLdapSearchEntryRoundTrip` | `16.8 us`（`7.1 KB / 119a`） | `7.3 us` | **2.30x** | `4.0 KB / 44a`（分配次数减少 `2.7x`） |
| `BenchParseRfc4515Filter` | `4.8 us`（`1.3 KB / 30a`） | `2.6 us` | **1.85x** | `946 B / 17a`（分配次数减少 `1.8x`） |

## 许可证

Apache-2.0 — 见 [LICENSE](LICENSE)。
