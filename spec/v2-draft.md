# OpenCryptoPay v2 — DRAFT

> **DRAFT. THIS IS NOT THE VALID OPENCRYPTOPAY STANDARD.**
>
> This document is a working draft of a possible version 2 of OpenCryptoPay. It has not been adopted. The valid
> standard is **OpenCryptoPay version 1**, described in the [README](../README.md) of this repository. Version 1 stays
> valid and unchanged; this draft does not modify it.
>
> Implementations of this draft are welcome for testing and interoperability, and the conformance set
> `spec/v2-conformance.json` next to it is meant for them. The text may still change until it is adopted; every change
> is announced in this repository.

Status: draft for discussion, 2026-12-21, revised 2026-12-31. The points that only the maintainer of the standard can
decide are listed with a proposed resolution in
[Proposed resolutions (for discussion)](#19-proposed-resolutions-for-discussion). Every rule of the body that applies
such a resolution is marked `(Proposal P<n>, section 19)`. These rules are proposals of this draft for discussion, not
decisions of the maintainer; they are still written with the key words of [1](#1-conventions), so that each can be
adopted as written or changed. Only the three decisions of [2](#2-why-version-2) are settled.

Once adopted, this text moves to `spec/v2.md`, this draft file is removed, and the README links the valid v2 next to
v1; until then the README stays unchanged (Proposal P11, section 19). The steps of that adoption are listed in
[Path to adoption](#path-to-adoption).

## Contents

1. [Conventions](#1-conventions)
2. [Why version 2](#2-why-version-2)
3. [Goals and non-goals](#3-goals-and-non-goals)
4. [Terms](#4-terms)
5. [Flow](#5-flow)
6. [Versioning and negotiation](#6-versioning-and-negotiation)
7. [Pay request](#7-pay-request)
8. [Transaction details (callback)](#8-transaction-details-callback)
9. [Simplified flow](#9-simplified-flow)
10. [Payer data](#10-payer-data)
11. [Crypto transaction and proof](#11-crypto-transaction-and-proof)
12. [Payment status](#12-payment-status)
13. [Errors](#13-errors)
14. [Timing rules](#14-timing-rules)
15. [Refunds and cashback](#15-refunds-and-cashback)
16. [Coexistence with version 1 and migration](#16-coexistence-with-version-1-and-migration)
17. [Security considerations](#17-security-considerations)
18. [Mapping from version 1 to version 2](#18-mapping-from-version-1-to-version-2)
19. [Proposed resolutions (for discussion)](#19-proposed-resolutions-for-discussion)
20. [References](#20-references)

## 1. Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT
RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14
([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only
when, they appear in all capitals, as shown here.

Only these key words make a requirement. A sentence in the indicative that describes what a wallet or a provider does
(for example "the wallet returns to step 3") explains the flow and is not a requirement by itself; where such
behaviour must hold, this draft states it with a key word.

- "v1" means OpenCryptoPay version 1 as described in the [README](../README.md). "v2" means this draft.
- Every timestamp is an ISO 8601 UTC string with milliseconds and `Z`, for example `2026-12-21T10:00:00.000Z`.
- Every **v2 amount** is a JSON string holding a non-negative decimal number in units of its asset (`"0.00015732"` BTC,
  `"15.731204"` USDT): ASCII digits, at most one `.`, no exponent, no sign, no leading `+`, no leading zero before
  another digit of the whole part (`"0.5"` and `"10"`, not `"00.5"` or `"010"`), no trailing zero after the decimal
  point, and no `.` when the value is whole.
- Wherever this draft says that an amount equals another amount (a v2 amount, an amount in a URI or an invoice, an
  immediate amount), they are compared **numerically** as decimal numbers in the same unit, not as strings: a URI that
  writes `0.00001069000` equals the v2 amount `"0.00001069"`.
- Method names and asset names are the registered names of [1.1](#11-registry-of-method-and-asset-names), which are
  the names of v1 (for example `Ethereum`, `BinanceSmartChain`, `USDT`). Responses MUST write them exactly as the
  registry writes them. A wallet MUST send them in its requests (callback, simplified flow, proof) exactly as the pay
  request writes them, or on the simplified flow as the registry writes them. A provider SHOULD match them in requests
  without regard to case. A wallet compares `method` and `asset` of an answer with the names it requested without
  regard to case.
- All examples use invented values (`pay.example.com`, invented IDs, addresses and invoices). They are not real
  endpoints, payments or keys. The one exception are well-known public token contracts (for example the USDT
  contract on Ethereum), which are real so that the examples show what a wallet checks against its own token list.
- Every HTTP call of this document is a `GET` over HTTPS unless stated otherwise. A party MUST ignore JSON fields and
  query parameters it does not know.

### 1.1 Registry of method and asset names

(Proposal P7, section 19.) The table below is the registry of method names and asset names of OpenCryptoPay. It is
kept in this specification in this repository; a new method or a new asset name for a method is added by a pull
request to this repository that changes the table (and, for a method, the tables of [11.2](#112-proof-request)). A
provider MUST NOT list a method in `methods` whose name is not registered, and MUST NOT list an asset under a method
for which that asset name is not registered. A wallet ignores an entry whose method or asset it does not know.

| Method | Registered asset names |
| --- | --- |
| `Lightning` | `BTC` |
| `Bitcoin` | `BTC` |
| `Spark` | `BTC` |
| `Ethereum` | `dEURO`, `ZCHF`, `USDT`, `USDC`, `DAI`, `ETH`, `WBTC` |
| `BinanceSmartChain` | `USDT`, `USDC`, `DAI`, `BNB` |
| `Polygon`, `Arbitrum`, `Optimism`, `Base` | `USDT`, `USDC` (\*) |
| `Solana` | `USDT`, `USDC` (\*) |
| `Tron` | `USDT` (\*) |
| `Firo` | `FIRO` |
| `Monero` | `XMR` |
| `Zano` | `ZANO` |
| `Cardano` | `ADA` |
| `InternetComputer` | `ICP`, `ckBTC`, `ckETH`, `ckUSDC`, `ckUSDT` |
| `BinancePay` | `USDT` |
| `TaprootAsset` | none (v1 lists the method only as unavailable) |

Every method name and every unmarked asset name is written exactly as the v1 README writes it. The v1 README
elides the asset lists of the entries marked (\*); the names there are a starting set, the ones this draft's
examples and known providers use. Further asset names for these methods are added by pull request like every
other entry. An asset name names the asset, not its contract: a wallet still checks a token against its own token
list ([17.4](#174-what-a-wallet-must-verify) item 4).

## 2. Why version 2

In v1 the answer to the scan (the pay request) carries `transferAmounts`: one amount for every method and asset the
provider offers. A provider can give that answer at once only when it knows every amount at once.

A provider that obtains an amount from a third party cannot. Example: a provider that receives bitcoin but lets the
payer pay in a stablecoin obtains, for each stablecoin and network, a quote from a swap service. Such a quote can take
seconds to obtain and is valid for about two minutes for one fixed amount. Obtaining all of them for every scan makes
the scan slow, costs one third-party call per method and asset whether or not the payer ever uses it, and leaves the
wallet with amounts that may expire while the payer is still choosing.

v2 therefore splits the amount from the scan:

- The scan is answered at once, without a call to any price source or third party. It names the price and the
  payment methods with their assets, **without amounts** (except [immediate amounts](#73-immediate-amounts)).
- Only when the payer has chosen one method and one asset does the wallet ask for it. Only then does the provider
  obtain the amount. The answer carries the binding amount, its expiry and the payment data in one.

This draft rests on three decisions of the maintainer of the standard, referred to below as decisions 1 to 3:

1. The scan answer lists the payment methods without amounts: a list `methods`, each entry naming the method and its
   assets. No amount and no third-party quote at this point.
2. In v2, an amount for a method and asset is obtained and shown only when the payer explicitly chooses it: the
   wallet then requests exactly that method and asset, and only then does the provider obtain the amount. The provider
   does not pre-compute or estimate amounts for the v2 scan answer, and this draft defines no indicative amounts.
   This decision governs v2 answers; v1 answers stay as v1 defines them
   ([16.2](#162-what-a-parallel-provider-does-for-v1-wallets)).
3. This is a new version (v2), not a change of v1.

## 3. Goals and non-goals

### Goals

1. The v2 scan answer is fast: a provider answers it within 100 ms without any call to a third party
   ([Timing rules](#14-timing-rules)).
2. In v2, a provider obtains an amount only for the method and asset the payer has explicitly chosen, and never
   pre-computes or estimates amounts for the v2 scan answer. v1 answers and the LUD-06 answers of a v2-only provider
   are outside this goal ([16.2](#162-what-a-parallel-provider-does-for-v1-wallets),
   [16.4](#164-providers-that-serve-v2-only)).
3. The amount a wallet shows for confirmation is binding until its expiry and arrives together with the data needed to
   pay it, so the wallet never compares two amounts from different moments.
4. The static QR code stays exactly as in v1. The same QR serves v2 wallets and plain LNURL wallets at every provider,
   and v1 wallets at every provider that serves v1; a provider may serve v1 and v2 side by side without either
   disturbing the other. At a provider that serves v2 only, a v1 wallet pays over Lightning as a plain LNURL wallet or
   pays nothing, and never loses a payment ([16](#16-coexistence-with-version-1-and-migration)).
5. Every capability of v1 is kept, changed with a reason, or dropped with a reason
   ([Mapping](#18-mapping-from-version-1-to-version-2)).
6. One error body with machine-readable codes for every v2 error answer; v1 and LUD-06 answers keep their own bodies.

### Non-goals

1. v2 does not define indicative or estimated amounts. A wallet does not get an amount for a method and asset before
   the payer has chosen it, except an [immediate amount](#73-immediate-amounts).
2. v2 does not change v1. A v1 wallet and a v1 provider keep working as described in the README.
3. v2 does not define how a provider prices, converts, swaps or settles, which third parties it uses, or its fees.
4. v2 does not add payment methods. Method and asset names are the registered names of
   [1.1](#11-registry-of-method-and-asset-names), which start from the names of v1 (Proposal P7, section 19).
5. v2 does not change the informative web page the QR code opens, and does not change the cash register side (how a
   payment becomes pending at a register).

## 4. Terms

Each term has exactly one meaning in this document.

- **Provider**: the party that serves the OpenCryptoPay endpoints for a cash register or shop and receives the payment.
  By the versions it serves on a pay URL, a provider is one of three kinds:
  - **v1-only provider**: serves v1 only, as the README describes; it does not know this draft.
  - **Parallel provider**: serves v1 and v2 at the same time on the same QR code, pay URL and callback URL
    ([16.2](#162-what-a-parallel-provider-does-for-v1-wallets), [16.5](#165-parallel-operation)).
  - **v2-only provider**: serves v2 and, to requests without `version=2`, only the plain LUD-06 answers of
    [16.4](#164-providers-that-serve-v2-only).

  "A v2 provider" means a parallel or a v2-only provider; "a provider that serves v1" means a v1-only or a parallel
  provider.
- **Wallet**: the application the payer uses to scan and pay.
- **Payer**: the person who pays with the wallet.
- **QR code**: the static code of a cash register, unchanged from v1:
  `https://<host>/pl/?lightning=<LNURL>`, where the LNURL ([LUD-01](https://github.com/lnurl/luds/blob/luds/01.md))
  encodes the pay URL.
- **Pay URL**: the URL encoded in the LNURL. A `GET` to it returns the pay request.
- **Requested URL**: the URL the wallet actually sent its pay request or simplified-flow request to: the pay URL
  (path A of v1, LNURL decoding) or the tweaked QR code URL (path B of v1, URL tweaking).
- **Pending payment**: the payment currently waiting at the cash register, with a fixed price.
- **Pay request**: the provider's answer to a `GET` of the pay URL (the "payment details" of v1). In v2 it lists
  methods without amounts.
- **Method**: a payment network or payment rail with its v1 name (`Lightning`, `Ethereum`, `Spark`, `BinancePay`, ...).
- **Asset**: a currency or token on a method, with its v1 name (`BTC`, `USDT`, `ETH`, ...).
- **Choice**: one method and one asset of the pay request that the payer has explicitly selected in the wallet.
- **Scan quote**: the quote named in the pay request (`quote.id`). It identifies this pay request for the callback and
  expires at `quote.expiration`. In v2 it carries no amounts except immediate amounts.
- **Immediate amount**: an amount the pay request MAY carry for an asset under the strict conditions of
  [7.3](#73-immediate-amounts).
- **Callback**: the `GET` of the `callback` URL with a choice. Its answer is the transaction details.
- **Transaction details** (or **details**): the callback answer: the binding amount, its expiry and the payment data
  (URI or invoice) for one choice.
- **Binding amount**: the `amount` of transaction details. The provider accepts a payment of exactly this amount, made
  as the details describe, until `expiryDate`.
- **Proof**: the wallet's report of the payment it made (transaction hash, signed transaction, user-operation hash,
  transfer ID or principal), sent to the proof URL.
- **Third party**: any service outside the provider's own systems: a price source, an exchange, a swap or bridge
  service, a blockchain node or RPC endpoint operated by someone else, a payment network's API.

## 5. Flow

```text
Wallet                                                Provider
  |  1. scan QR, decode LNURL to the pay URL             |
  |  2. GET pay URL ?version=2&timeout=0 --------------> |  answers within 100 ms, no third-party call
  |  <---------------- pay request: price, methods ----- |
  |  3. show the methods the wallet can pay;             |
  |     the payer chooses one method and one asset       |
  |  4. GET callback ?version=2&quote&method&asset ----> |  obtains the amount for this choice only
  |  <----- details: binding amount, expiry, URI/invoice |  within 10 s
  |  5. show amount, payer confirms, wallet pays         |
  |  6. GET proof URL ?quote&method&asset&<kind>=... --> |
  |  <----------------------------------- { "txId" } --- |
  |  7. optional: GET status URL ---------------------> |
  |  <-------------------------- { "status" } -------- |
```

1. The wallet reads the QR code and decodes the `lightning` parameter (LUD-01) to the pay URL, as in v1.
2. The wallet sends `GET <pay URL>?version=2&timeout=<seconds>` (for example `timeout=0`). A provider that supports
   v2 answers with a v2 [pay request](#7-pay-request): the price (`requestedAmount`), the scan quote and the list
   `methods`. A provider that does not support v2 answers
   with a v1 pay request, and the wallet continues with v1 ([6](#6-versioning-and-negotiation)).
3. The wallet shows the methods and assets it can pay (`available` true, supported by the wallet, and a
   `proofKinds` that is empty or contains a kind the wallet can send). The payer chooses one method and one asset.
4. The wallet calls the callback with `version=2`, the scan quote ID, the method and the asset. The provider obtains
   the amount for exactly this choice and answers with the [transaction details](#8-transaction-details-callback).
   On an error such as `METHOD_UNAVAILABLE` the wallet returns to step 3 and the payer may choose another method.
5. The wallet shows the binding amount, the asset and the method, the payer confirms, and the wallet pays as the
   details describe, before `expiryDate`.
6. For methods that need it, the wallet sends the [proof](#11-crypto-transaction-and-proof).
7. The wallet MAY follow the payment with the [status URL](#12-payment-status).

## 6. Versioning and negotiation

### 6.1 Request parameter

A wallet that supports v2 MUST add the query parameter `version=2` to its first `GET` of the pay URL. The pay URL may
already have a query (path B of v1, URL tweaking); the wallet then appends `&version=2`.

A v2 provider MUST answer a request with `version=2` with a v2 pay request, on the
[simplified flow](#9-simplified-flow) with v2 transaction details, or with a v2 error body ([13](#13-errors)). A
request without `version`, or with `version=1`, is outside v2: a parallel provider MUST answer it exactly as v1
describes, and a v2-only provider MUST answer it with the plain LUD-06 answers of
[16.4](#164-providers-that-serve-v2-only). A v2 provider MUST answer a request with any other value of `version` as if
`version` were absent, so that a later version can be negotiated the same way.

The value of `version` is a single integer (Proposal P10, section 19). A wallet MUST send exactly one `version`
parameter with exactly one value; v2 defines no list syntax (such as `version=3,2`), and a provider treats such a
value like any other value than `2`. A later version defines its own fallback, for example that its wallet repeats
the request with `version=2` when the answer to `version=3` is not a version 3 answer.

### 6.2 Version field

Every v2 answer (pay request, transaction details, error body, proof answer and status answer) MUST carry the field
`version` with the JSON number `2`. A v1 answer and a LUD-06 answer have no `version` field.

The version of a quote is the version of the pay request that issued it, and the provider records it with the quote.
A v2 quote is used only with v2 requests and a v1 quote only with v1 requests ([8.2](#82-provider-behaviour)).

Proof and status requests carry no `version` parameter. The proof takes its version from the `quote` it names: a
proof naming a v2 quote is judged and answered under v2, also when it is shaped like a v1 proof, and a proof naming a
v1 quote is judged and answered under v1, also when it carries parameters only v2 defines
([16.5](#165-parallel-operation)). The status endpoint exists only in v2 and always gives v2 answers, whichever version
completed the payment ([12](#12-payment-status)). A proof whose quote the provider does not know gets the v2 error body
with `QUOTE_EXPIRED`, and a status request for a payment the provider does not know gets the v2 error body with
`UNKNOWN_LINK`, both HTTP 404; a v1 wallet reads that status as it does today.

A wallet that sent `version=2` and receives a pay request without `version` decides by its fields:

- With `transferAmounts` it is a v1 pay request: the wallet MUST treat it as such and continue with the v1 flow of the
  README.
- Without `transferAmounts` it is a plain LUD-06 pay request (from a v2-only provider whose answer lost the
  parameter on its way, or from a plain LNURL server). The wallet MUST NOT treat it as an OpenCryptoPay pay request.
  It MAY pay it as a plain LUD-06 pay request over Lightning ([16.4](#164-providers-that-serve-v2-only)); otherwise it
  shows that it cannot pay this link and pays nothing.

If the answer is an HTTP 400 whose body is neither a v1 nor a v2 body (a provider that refuses unknown parameters),
the wallet SHOULD repeat the request once without `version`, with the same `timeout`. A body is a v2 body when it is
a JSON object with `version` equal to `2`; it is a v1 body when it is a JSON object without `version` that has
`standard`, `possibleStandards` or `tag` (a LUD-06 pay request counts as a v1 body here); anything else (no JSON
object, or none of these fields) is neither.

A wallet that sent a [simplified-flow](#9-simplified-flow) request (`version=2` with `method` and `asset`) and
receives an answer without `version` has received v1 transaction details from a provider that does not support v2.
None of the checks of [17.4](#174-what-a-wallet-must-verify) can run on them, so the wallet MUST NOT pay them. It
continues with the regular flow: it fetches the pay request with `version=2` and without `method` and `asset`, and
falls back to v1 under this section when that answer has no `version`.

The wallet cannot know before the answer whether the provider speaks v2. It therefore sends `timeout` on every pay
request, which v1 also understands, and waits long enough for a v1 answer as well ([7.1](#71-request)).

### 6.3 Why a request parameter and a version field

- **Why not a version field alone.** A provider that answers a v2 pay request to a v1 wallet breaks it: a v1 wallet
  needs `transferAmounts`. The provider can only know which wallet is asking if the wallet says so. The QR code is
  static and printed, so the version cannot be in the QR code.
- **Why not a separate URL.** The pay URL is fixed in printed QR codes. A second URL would need a new QR code or a
  discovery round trip.
- **Why one parameter is enough.** v1 wallets and plain LNURL wallets never send `version`, so they keep getting the
  v1 or LUD-06 answer they get today, and at a v2-only provider the LUD-06 answer of 16.4. v1 providers are expected
  to ignore unknown query parameters, so a v2 wallet that asks a v1-only provider receives a v1 answer at the cost
  of no extra round trip and continues in v1; the fallback of 6.2 covers a provider that refuses the parameter.
- **Why the field as well.** The field tells the wallet without guessing which shape it received, also when a cache
  or a proxy dropped the parameter.

## 7. Pay request

### 7.1 Request

`GET <pay URL>?version=2&timeout=<seconds>`

| Parameter | Presence | Meaning |
| --- | --- | --- |
| `version` | REQUIRED | `2`. |
| `timeout` | REQUIRED for the wallet | Whole number of seconds to wait for a pending payment when none is pending yet, from `0` to `10`. A wallet MUST send it on every pay request, also `timeout=0`, because a v1-only provider treats an absent `timeout` as 10 s. A v2 provider MUST treat an absent, empty or unparseable value as `0` (Proposal P2, section 19) and a value above `10` as `10`. A repeated `timeout` counts as unparseable; a pay request is never refused because of `timeout`. |
| `method`, `asset`, `payerdata` | OPTIONAL | Only for the [simplified flow](#9-simplified-flow). |

While no payment is pending, the provider MUST hold the request until a payment is pending or `timeout` seconds have
elapsed, whichever comes first, and then answer, as v1 already does with its default of 10 s. Once a payment is
pending (or immediately when `timeout` is `0`), the [100 ms rule](#14-timing-rules) applies.

The wallet waits at least `timeout` + 10 s for the answer (20 s with the largest `timeout`). The margin
covers a v1-only provider, which may compute its v1 amounts while the request waits; the wallet cannot know the
version before the answer. If no answer arrives in time, the wallet shows an error, starts no payment and offers the
payer to try again; a new attempt is a new pay request under the same rules.

### 7.2 Response

HTTP 200 with this JSON object. Fields marked "v1" have the meaning of the same field in v1.

| Field | Type | Presence | Meaning |
| --- | --- | --- | --- |
| `version` | number | REQUIRED | `2`. |
| `id` | string | REQUIRED | v1: ID of the payment link (cash register). |
| `externalId` | string | OPTIONAL | v1: the merchant's own ID of the link. |
| `mode` | string | OPTIONAL | v1: the provider's link mode (for example `Single`, `Multiple`). Informative. |
| `tag` | string | REQUIRED | `payRequest`, the LUD-06 tag. A v2 pay request without `minSendable` and `maxSendable` is not a LUD-06 object despite this tag; only v2 wallets receive it, because only they send `version=2`. |
| `callback` | string | REQUIRED | HTTPS URL of the [callback](#8-transaction-details-callback) (LUD-06). |
| `minSendable` | number | CONDITIONAL | LUD-06, millisatoshi. REQUIRED when the `Lightning` method carries an immediate `BTC` amount; it then equals that amount in millisatoshi. Otherwise absent. |
| `maxSendable` | number | CONDITIONAL | Same as `minSendable`, with the same value. |
| `metadata` | string | REQUIRED | LUD-06 metadata, a JSON-encoded array with exactly one `text/plain` entry describing the payment (LUD-06). |
| `payerData` | object | OPTIONAL | [Payer data](#10-payer-data) record (LUD-18 with the v1 kinds). |
| `displayName` | string | REQUIRED | v1: name of the shop or register shown to the payer. |
| `standard` | string | REQUIRED | `OpenCryptoPay`. |
| `possibleStandards` | array of strings | REQUIRED | v1: the standards this link supports; contains `OpenCryptoPay`. |
| `displayQr` | boolean | OPTIONAL | v1: whether the informative web page shows a QR code. |
| `recipient` | object | REQUIRED | v1 recipient object. `name` is REQUIRED; every other v1 field (`address`, `phone`, `mail`, `website`, `registrationNumber`, `storeType`, `merchantCategory`, `goodsType`, `goodsCategory`) is OPTIONAL with its v1 meaning. |
| `route` | string | OPTIONAL | v1: the provider's route label. Informative. |
| `quote` | object | REQUIRED | The scan quote. |
| `quote.id` | string | REQUIRED | ID of the scan quote, sent with the callback. Every pay request answer MUST carry a new `quote.id`, so that two wallets scanning the same payment never share a scan quote ([16.5](#165-parallel-operation); Proposal P14, section 19). A provider that does not store its scan quotes MUST be able to verify that it issued a `quote.id` (for example with a message authentication code in it); a value it cannot verify is unknown and gets `QUOTE_EXPIRED` ([17.3](#173-replay-and-reuse)). |
| `quote.expiration` | string | REQUIRED | Timestamp until which the wallet may call the callback with this `quote.id`. |
| `quote.payment` | string | REQUIRED | ID of the pending payment. Unchanged for the whole payment. |
| `requestedAmount` | object | REQUIRED | The price of the pending payment. |
| `requestedAmount.asset` | string | REQUIRED | Currency of the price (`CHF`, `EUR`, `BTC`, ...). |
| `requestedAmount.amount` | string | REQUIRED | The price as a v2 amount. |
| `methods` | array | REQUIRED | The methods the provider offers for this payment, each once. |
| `methods[].method` | string | REQUIRED | Method name. |
| `methods[].available` | boolean | REQUIRED | `false` when the method is currently not payable. A wallet MUST NOT offer a method with `available` false. |
| `methods[].proofKinds` | array of strings | REQUIRED | The proof parameters the provider accepts on this method, from `hex`, `tx`, `sender` and `userOp` ([11.2](#112-proof-request)); empty for methods without a proof (`Lightning`, `BinancePay`). Static per provider and method; contains no amount. |
| `methods[].assets` | array | REQUIRED | The assets offered on this method, each once. MAY be empty when `available` is false. |
| `methods[].assets[].asset` | string | REQUIRED | Asset name. |
| `methods[].assets[].amount` | string | OPTIONAL | An [immediate amount](#73-immediate-amounts). Absent in every other case. |

The pay request MUST NOT contain `transferAmounts` and MUST NOT contain an amount for a method and asset except an
immediate amount. `minFee` moved to the transaction details ([18](#18-mapping-from-version-1-to-version-2)).

Example, price in CHF, no immediate amounts:

```json
{
  "version": 2,
  "id": "pl_3f9a1c2b7d4e6a80",
  "externalId": "till-7",
  "mode": "Multiple",
  "tag": "payRequest",
  "callback": "https://pay.example.com/lnurlp/cb/pl_3f9a1c2b7d4e6a80",
  "metadata": "[[\"text/plain\", \"Example Store - CHF 12.50\"]]",
  "payerData": {
    "refund": { "mandatory": false },
    "wallet": { "mandatory": false },
    "cashback": { "mandatory": false }
  },
  "displayName": "Example Store",
  "standard": "OpenCryptoPay",
  "possibleStandards": ["OpenCryptoPay"],
  "displayQr": true,
  "recipient": {
    "name": "Example Store Ltd",
    "address": {
      "street": "Sample Road",
      "houseNumber": "1",
      "zip": "8000",
      "city": "Exampletown",
      "country": "CH"
    },
    "website": "https://store.example.com/",
    "storeType": "Physical",
    "merchantCategory": "RetailTradeOthers",
    "goodsType": "Tangible",
    "goodsCategory": "FoodGroceryHealthProducts"
  },
  "route": "Example Route 1",
  "quote": {
    "id": "plq_7b2e9d41a0c35f68",
    "expiration": "2026-12-21T10:05:00.000Z",
    "payment": "plp_c81f04a9e3b2d756"
  },
  "requestedAmount": {
    "asset": "CHF",
    "amount": "12.5"
  },
  "methods": [
    {
      "method": "Lightning",
      "available": true,
      "proofKinds": [],
      "assets": [{ "asset": "BTC" }]
    },
    {
      "method": "Ethereum",
      "available": true,
      "proofKinds": ["tx", "hex"],
      "assets": [{ "asset": "USDT" }, { "asset": "USDC" }, { "asset": "ETH" }]
    },
    {
      "method": "Polygon",
      "available": true,
      "proofKinds": ["tx", "hex"],
      "assets": [{ "asset": "USDT" }, { "asset": "USDC" }]
    },
    {
      "method": "Spark",
      "available": true,
      "proofKinds": ["tx"],
      "assets": [{ "asset": "BTC" }]
    },
    {
      "method": "Monero",
      "available": false,
      "proofKinds": ["tx"],
      "assets": []
    }
  ]
}
```

Example, price in BTC, with immediate amounts (only REQUIRED fields and the fields the immediate Lightning amount
requires):

```json
{
  "version": 2,
  "id": "shop-example",
  "tag": "payRequest",
  "callback": "https://pay.example.com/lnurlp/cb/shop-example",
  "minSendable": 15732000,
  "maxSendable": 15732000,
  "metadata": "[[\"text/plain\", \"Example Cafe - 15732 sats\"]]",
  "displayName": "Example Cafe",
  "standard": "OpenCryptoPay",
  "possibleStandards": ["OpenCryptoPay"],
  "recipient": { "name": "Example Cafe" },
  "quote": {
    "id": "0f6d2c1e-4b7a-4e39-9a51-2d8c6b3f1a07",
    "expiration": "2026-12-21T10:05:00.000Z",
    "payment": "7c1e9a24-5d3b-4f60-8e27-b14a9c0d6f35"
  },
  "requestedAmount": {
    "asset": "BTC",
    "amount": "0.00015732"
  },
  "methods": [
    {
      "method": "Lightning",
      "available": true,
      "proofKinds": [],
      "assets": [{ "asset": "BTC", "amount": "0.00015732" }]
    },
    {
      "method": "Arbitrum",
      "available": true,
      "proofKinds": ["tx", "hex"],
      "assets": [{ "asset": "USDT" }, { "asset": "USDC" }]
    }
  ]
}
```

### 7.3 Immediate amounts

An asset entry MAY carry `amount` only when all of these hold:

1. The method is `Lightning`, `Spark` or `Bitcoin`, and the asset name `assets[].asset` is exactly equal to
   `requestedAmount.asset` (for example a price in `BTC` and the asset `BTC`). The amount is then the price itself,
   written as a v2 amount, without any exchange rate. Other methods and other asset names (for example `WBTC` or
   `ckBTC` for a price in `BTC`) never carry an immediate amount. This holds also when the provider holds a rate or a
   fixed quote for another asset locally, for example one it obtained when the payment became pending: an amount
   converted from the price is a quote, not the price, and is obtained only after the payer's choice (decision 2;
   Proposal P1, section 19).
2. The provider knows the amount without any request to a third party and without any price lookup while it builds
   the answer.
3. The provider will return exactly this amount as the binding amount of the transaction details for this method,
   this asset and this `quote.id`, for every callback made before `quote.expiration`.
4. The amount can be paid exactly on the method: for `Lightning` it has at most 11 decimals (a whole number of
   millisatoshi, as `minSendable`, `maxSendable` and the BOLT11 amount require); for `Bitcoin` and `Spark` it has at
   most 8 decimals (a whole number of satoshi). A price with more decimals gets no immediate amount on that method.

An immediate amount is therefore binding, not indicative. In every other case, including every amount that needs an
exchange rate or a third party, the entry MUST NOT carry `amount`.

A wallet MAY use immediate amounts to decide which methods it can pay (for example whether its balance covers the
amount). It still calls the callback for the payment data, and it shows the binding amount of the transaction details
for confirmation.

Reason: the immediate amount lets a provider whose price already is in the paid asset (a bitcoin-priced shop paid over
Lightning) keep the information in the scan, so a wallet can check its balance without a second round trip. Limiting
it to the asset of the price keeps it inside the rule that no amount is computed for the scan.

### 7.4 No pending payment

When no payment is pending after the wait of `timeout`, the provider answers HTTP 404 with the error body of
[13](#13-errors), code `NO_PENDING_PAYMENT`, extended by the link information so that a wallet can show where it is:

| Field | Type | Presence | Meaning |
| --- | --- | --- | --- |
| `version` | number | REQUIRED | `2`. |
| `status` | string | REQUIRED | `ERROR`. |
| `code` | string | REQUIRED | `NO_PENDING_PAYMENT`. |
| `reason` | string | REQUIRED | Human-readable text. |
| `statusCode` | number | REQUIRED | `404`. |
| `message` | string | REQUIRED | Same text as `reason`. |
| `error` | string | REQUIRED | `Not Found`. |
| `id` | string | REQUIRED | As in the pay request. |
| `externalId` | string | OPTIONAL | As in the pay request. |
| `displayName` | string | REQUIRED | As in the pay request. |
| `standard` | string | REQUIRED | `OpenCryptoPay`. |
| `possibleStandards` | array of strings | REQUIRED | As in the pay request. |
| `displayQr` | boolean | OPTIONAL | As in the pay request. |
| `recipient` | object | REQUIRED | As in the pay request. |

```json
{
  "version": 2,
  "status": "ERROR",
  "code": "NO_PENDING_PAYMENT",
  "reason": "No pending payment found",
  "statusCode": 404,
  "message": "No pending payment found",
  "error": "Not Found",
  "id": "pl_3f9a1c2b7d4e6a80",
  "displayName": "Example Store",
  "standard": "OpenCryptoPay",
  "possibleStandards": ["OpenCryptoPay"],
  "recipient": { "name": "Example Store Ltd" }
}
```

A provider MUST answer a pay URL it does not know with HTTP 404, code `UNKNOWN_LINK` and the plain error body
(without `standard`), so that a wallet can tell an invalid link from a register with nothing to pay. This includes a
URL of its host that is no OpenCryptoPay link at all, also when the request carries `version=2`.

## 8. Transaction details (callback)

### 8.1 Request

`GET <callback>?version=2&quote=<quote.id>&method=<method>&asset=<asset>[&payerdata=<urlencoded JSON>]`

When `callback` already has a query, the wallet appends the parameters with `&`.

| Parameter | Presence | Meaning |
| --- | --- | --- |
| `version` | REQUIRED | `2`. |
| `quote` | REQUIRED | `quote.id` of the pay request. |
| `method` | REQUIRED | The chosen method. |
| `asset` | REQUIRED | The chosen asset. |
| `payerdata` | OPTIONAL | URL-encoded JSON object of [payer data](#10-payer-data). |

Each parameter MUST appear at most once; a repeated parameter is `INVALID_REQUEST`.

A wallet MUST call the callback only for a method and asset the payer has explicitly chosen for this payment, and
MUST NOT call it for several methods or assets in advance or in parallel. Confirming a method the wallet preselected
counts as a choice. The callback is where the provider obtains an amount, possibly at a cost, and decision 2
([2](#2-why-version-2)) keeps that step behind the payer's choice. This rule binds wallets. The provider's own
informative web page (non-goal 5) MAY fetch details for a method whose amount is an immediate amount
([7.3](#73-immediate-amounts)).

A callback request without `version` is outside v2, like a pay request without `version` (6.1). This includes the
LUD-06 path `GET <callback>?amount=<millisatoshi>` without `method`, the second step of LUD-06, and every v1 callback.
A parallel provider answers such a request exactly as v1 defines it, including its v1 error answers (6.1, non-goal 2,
[16.2](#162-what-a-parallel-provider-does-for-v1-wallets)): on the LUD-06 path with `{"pr": "...", "routes": []}` for
the pending payment, independent of any v2 quote, and otherwise with the v1 error answer. A v2-only provider answers
it as [16.4](#164-providers-that-serve-v2-only) defines, including the LUD-06 error bodies of 16.4 item 2 (HTTP 400
for another `amount`, HTTP 404 after the payment is no longer pending; Proposal P13, section 19). v2 error codes and the
v2 error body are never used for such a request. As for the pay request (6.1), a callback with `version=1` or with any
other value than `2` is treated as if `version` were absent.

### 8.2 Provider behaviour

1. The provider MUST check the request in this order and answer the first error that applies: malformed or repeated
   parameter (`INVALID_REQUEST`); unknown, expired or foreign `quote`, or a `quote` issued by a v1 answer
   (`QUOTE_EXPIRED`; a repeat under item 4 is not checked against `quote.expiration` and returns the issued details
   until their `expiryDate`, so that a wallet that lost the answer gets it again; the 30 s minimum of `expiryDate`
   ([14](#14-timing-rules)) counts from when those details were first sent, not from a repeat); payment no longer
   pending (`PAYMENT_NOT_PENDING`, which also wins over item 4: a repeated callback after the payment has ended gets
   `PAYMENT_NOT_PENDING`, not the issued details, so that nobody pays an ended payment); a payment for the pending
   payment has been seen and is not yet decided (`TEMPORARILY_UNAVAILABLE`, HTTP 503 with `retryAfter`, which also
   wins over item 4: no details are handed out while a first payment settles, because they invite a second
   payment); method and asset not in the
   pay request or `available` false (`METHOD_UNAVAILABLE`); payer data (`PAYER_DATA_INVALID`).
2. It obtains the amount for this choice (from its own data or from a third party) and creates the binding offer.
3. If it cannot obtain an amount within the [callback bound](#14-timing-rules), or the third party refuses, it MUST
   answer `METHOD_UNAVAILABLE`. It MUST NOT answer with an amount it will not honour.
4. A repeated callback with the same `quote`, `method`, `asset` and `payerdata` before `expiryDate` of the details
   already issued MUST return the same details (same amount, same `uri` or `pr`, same `expiryDate`), also in the last
   seconds before `expiryDate`. Only after `expiryDate` has passed MAY the provider issue new details. A wallet that
   needs fresh details therefore waits until the current ones have expired before it calls the callback again. The
   one exception: once the provider has answered `PROOF_REJECTED` for the `quote` of these details, they are used up,
   and the next callback for the same choice returns new details with a new `quote` at once
   ([11.4](#114-spark-retries)). `payerdata` counts as the same when both requests lack it, or when both carry it and
   its URL-decoded values parse to equal JSON values (same keys with equal values; key order and whitespace do not
   matter).
5. If the pay request carried an immediate amount for this method and asset, `amount` MUST equal it (numerically,
   [1](#1-conventions)).

The other direction: a callback without `version` that names a quote issued by a v2 pay request is a v1 request
(8.1). A parallel provider MUST answer it as v1 answers a callback with a quote it does not know, with the v1 error
body and HTTP 404, and MUST NOT issue details for it; a v2-only provider answers it under 16.4 item 3, also with HTTP
404 and no details.

Details issued for one quote MUST NOT change, extend or end the quotes and details of other wallets or of the other
version for the same pending payment; all of them end only when the pending payment ends
([16.5](#165-parallel-operation)).

### 8.3 Response

HTTP 200 with this JSON object:

| Field | Type | Presence | Meaning |
| --- | --- | --- | --- |
| `version` | number | REQUIRED | `2`. |
| `quote` | string | REQUIRED | The quote ID the wallet sends with the proof. It MAY differ from the scan `quote.id`. |
| `method` | string | REQUIRED | The method of the request. |
| `asset` | string | REQUIRED | The asset of the request. |
| `amount` | string | REQUIRED | The binding amount as a v2 amount, in units of `asset`. |
| `expiryDate` | string | REQUIRED | Timestamp until which the binding amount and the payment data are valid. |
| `minFee` | number | REQUIRED | v1 meaning: minimum fee rate the payment transaction MUST use (gas price in wei for EVM methods, sat/vB for `Bitcoin`); `0` where it does not apply. It stays a JSON number as in v1, unlike amounts: it is a lower bound on a fee rate, not an amount of an asset to be paid exactly, so a rounding in the last digit cannot make a payment wrong, and v1 parsers can be reused. |
| `uri` | string | CONDITIONAL | REQUIRED for every method except `Lightning`; absent for `Lightning`. The payment URI of v1 for this method. |
| `pr` | string | CONDITIONAL | REQUIRED for `Lightning`, absent otherwise. A BOLT11 invoice for exactly `amount`. |
| `proof` | object or null | REQUIRED | Where and how to send the [proof](#11-crypto-transaction-and-proof); `null` for methods without a proof (`Lightning`, `BinancePay`). |
| `proof.url` | string | REQUIRED in the object | HTTPS URL of the proof endpoint. |
| `proof.accepts` | array of strings | REQUIRED in the object | The proof parameters the provider accepts for this method, from `hex`, `tx`, `sender` and `userOp`. Not empty, and the same set of kinds as `proofKinds` of this method in the pay request; the order of the kinds does not matter in either list. |
| `statusUrl` | string | OPTIONAL | HTTPS URL of the [payment status](#12-payment-status). RECOMMENDED: a provider SHOULD include it (Proposal P9, section 19). |
| `hint` | string | OPTIONAL | Human-readable instructions, as in v1. A wallet MUST NOT derive URLs from it. |
| `displayName` | string | CONDITIONAL | REQUIRED in details answered on the [simplified flow](#9-simplified-flow), with the value the pay request would carry; OPTIONAL otherwise. |
| `metadata` | string | CONDITIONAL | REQUIRED in details answered on the simplified flow, with the `metadata` string the pay request would carry; OPTIONAL otherwise. |

The amount in `uri` or `pr` MUST equal `amount`, compared numerically ([1](#1-conventions)). Where each URI scheme
carries the amount, and in which unit, is listed in [11.2](#112-proof-request) ("Amount in the URI"); for `pr` it is
the amount of the BOLT11 invoice. The one exception is `BinancePay`: its `uri` is a deep link into the Binance app
that carries no amount, and the payer confirms the amount inside that app (17.4 item 3). `expiryDate` MUST NOT be
later than the end of the pending payment and, for `Lightning`, MUST NOT be later than the expiry of the invoice.
When the pending payment ends less than 30 s after the answer would be sent, so that no `expiryDate` can meet both
this rule and the 30 s minimum of [14](#14-timing-rules), the provider MUST NOT issue details and MUST answer
`PAYMENT_NOT_PENDING`.

**Description hash.** A `pr` invoice MUST carry a `description_hash` equal to the SHA-256 hash of the UTF-8 bytes of
the `metadata` string of the pay request (on the simplified flow: of the `metadata` field of these details), metadata
alone, also when the callback carried `payerdata` (Proposal P12, section 19). This is a rule of this draft. The current
text of LUD-06 no longer requires a description hash, and the current text of LUD-18 defines no hash preimage for payer
data. An earlier text of LUD-18 had the hash cover `metadata` followed by the payer data string; this draft does not
follow it, because the OpenCryptoPay payer data kinds (`refund`, `wallet`, `cashback`) are not part of what the payer
confirms, because an invoice minted before or apart from the payer data can then still be used, and because one preimage
for every request keeps the wallet check simple. Implementation note: a known v1 implementation already hashes
`metadata` alone. The wallet's check is a SHOULD ([17.4](#174-what-a-wallet-must-verify)).

A provider whose invoices are minted by another party's LNURL server MUST put that server's `metadata` string
unchanged into the pay request (on the simplified flow: into the `metadata` field of the details), so that the
description hash of the invoice is the hash of the `metadata` the wallet received (Proposal P12, section 19).

**Distinct details per quote.** Details issued for different quotes of the same pending payment SHOULD differ in
deposit address, exact amount or invoice, as v1 recommends for different `refund` values, so that two payments made
under them can be told apart and the second one refunded under [15](#15-refunds-and-cashback)
([16.5](#165-parallel-operation); Proposal P14, section 19). Where a method gives one deposit address to every payment
(for example `Spark`), the reported transfer ID assigns the payment.

`proof.url` and `statusUrl` MUST have the same scheme, host and port as `callback`. In details answered on the
simplified flow they MUST also have the same scheme, host and port as the requested URL of that request, because
the wallet there has no `callback` to compare with. A provider whose `callback` has another scheme, host or port than
the requested URL therefore cannot offer the simplified flow on that URL: it first checks the parameters of a
simplified-flow request (`version=2` with `method` or `asset`) as section 9 says, and MUST answer a request that
passes that check with the plain v2 pay request, as if `method`, `asset` and `payerdata` were absent, and the wallet continues
with the regular flow and the payer's choice ([9](#9-simplified-flow)). That plain v2 pay request is a v2 pay request
in every respect: the [100 ms rule](#14-timing-rules) and the rule against third-party calls bind it, with only the
wait of `timeout` not counted. The requested URL is defined in [4](#4-terms); for path B it is the tweaked URL, not
the pay URL.

Example, USDT on Ethereum:

```json
{
  "version": 2,
  "quote": "plq_7b2e9d41a0c35f68",
  "method": "Ethereum",
  "asset": "USDT",
  "amount": "15.731204",
  "expiryDate": "2026-12-21T10:02:30.000Z",
  "minFee": 1682009661,
  "uri": "ethereum:0xdac17f958d2ee523a2206206994597c13d831ec7@1/transfer?address=0x5a1b2c3d4e5f60718293a4b5c6d7e8f901234567&uint256=15731204",
  "proof": {
    "url": "https://pay.example.com/lnurlp/tx/plp_c81f04a9e3b2d756",
    "accepts": ["tx", "hex"]
  },
  "statusUrl": "https://pay.example.com/lnurlp/status/plp_c81f04a9e3b2d756",
  "hint": "Pay the URI, then send the transaction hash as tx or the signed raw transaction as hex to the proof URL."
}
```

Example, Lightning, for the same CHF 12.50 payment (the BOLT11 amount `133630n` is 0.00013363 BTC):

```json
{
  "version": 2,
  "quote": "plq_7b2e9d41a0c35f68",
  "method": "Lightning",
  "asset": "BTC",
  "amount": "0.00013363",
  "expiryDate": "2026-12-21T10:05:00.000Z",
  "minFee": 0,
  "pr": "lnbc133630n1pexampleinvoicedoesnotdecode",
  "proof": null,
  "statusUrl": "https://pay.example.com/lnurlp/status/plp_c81f04a9e3b2d756"
}
```

Example, Spark, for the same payment (the `amount` in `uri` is in BTC):

```json
{
  "version": 2,
  "quote": "plq_7b2e9d41a0c35f68",
  "method": "Spark",
  "asset": "BTC",
  "amount": "0.00013363",
  "expiryDate": "2026-12-21T10:02:30.000Z",
  "minFee": 0,
  "uri": "spark:spark1pexampleaddressdoesnotdecode?amount=0.00013363",
  "proof": {
    "url": "https://pay.example.com/lnurlp/tx/plp_c81f04a9e3b2d756",
    "accepts": ["tx"]
  },
  "statusUrl": "https://pay.example.com/lnurlp/status/plp_c81f04a9e3b2d756",
  "hint": "Send exactly this amount to the Spark address of the URI, then send the transfer ID as tx to the proof URL."
}
```

Example, USDT on Polygon, answered on the [simplified flow](#9-simplified-flow) to a request to the pay URL
`https://pay.example.com/lnurlp/pl_3f9a1c2b7d4e6a80` for the same payment. It carries `displayName` and `metadata`,
and its `quote` is the new scan quote this request created:

```json
{
  "version": 2,
  "quote": "plq_e4a90c7d2b6f1835",
  "method": "Polygon",
  "asset": "USDT",
  "amount": "15.731204",
  "expiryDate": "2026-12-21T10:02:30.000Z",
  "minFee": 36000000139,
  "uri": "ethereum:0xc2132d05d31c914a87c6611c10748aeb04b58e8f@137/transfer?address=0x5a1b2c3d4e5f60718293a4b5c6d7e8f901234567&uint256=15731204",
  "proof": {
    "url": "https://pay.example.com/lnurlp/tx/plp_c81f04a9e3b2d756",
    "accepts": ["tx", "hex"]
  },
  "statusUrl": "https://pay.example.com/lnurlp/status/plp_c81f04a9e3b2d756",
  "displayName": "Example Store",
  "metadata": "[[\"text/plain\", \"Example Store - CHF 12.50\"]]"
}
```

### 8.4 Wallet behaviour

1. While the callback runs, the wallet shows that it is getting the amount and lets the payer cancel. It waits at
   least 12 seconds for the answer ([14](#14-timing-rules)).
2. On a timeout the wallet MAY repeat the identical request once; the provider returns the same details if it issued
   any (8.2 item 4). After that it treats the choice as unavailable. On `TEMPORARILY_UNAVAILABLE` it waits
   `retryAfter` and then fetches the pay request again: a payment may be settling (8.2 item 1).
3. On `METHOD_UNAVAILABLE` the wallet returns to the method list of the pay request and lets the payer choose another
   method; it SHOULD NOT offer the same choice again for this scan quote.
4. On `QUOTE_EXPIRED` or `PAYMENT_NOT_PENDING` it fetches the pay request again.
5. On success it performs the checks of [17.4](#174-what-a-wallet-must-verify), shows `amount`, `asset` and `method`
   and asks the payer to confirm. It MUST NOT compare `amount` with any earlier value; the binding amount is the
   amount to pay.
6. If its balance does not cover `amount` plus the network fee, it MUST NOT send and SHOULD offer another method.

## 9. Simplified flow

As in v1, a wallet MAY combine the pay request and the callback in one call:

`GET <pay URL>?version=2&timeout=<seconds>&method=<method>&asset=<asset>[&payerdata=<urlencoded JSON>]`

A request with `version=2` that carries `method` or `asset` is a simplified-flow request. The provider first checks
the parameters as 8.2 item 1 does (a missing, repeated or malformed `method`, `asset` or
`payerdata` gets `INVALID_REQUEST` with `field`), then applies the pay request rules (including `timeout` and
`NO_PENDING_PAYMENT`), creates the scan quote, and then answers as the callback would answer for that quote, method
and asset. The answer is transaction details or
an error body. Details answered on this path carry `displayName` and `metadata` (8.3), and their `proof.url` and
`statusUrl` have the scheme, host and port of the requested URL, because the wallet has seen no pay request: it uses
these in place of the pay request's `displayName`, `metadata` and `callback` for the checks of
[17.4](#174-what-a-wallet-must-verify). The 100 ms rule does not apply to an answer with transaction details or an
error body on this path. The provider answers within `timeout` + 10 s, and the wallet waits at least `timeout` + 12 s
([14](#14-timing-rules)). When the provider answers with the plain v2 pay request instead (below), that answer is
bound by the 100 ms rule like every v2 pay request (8.3).

A repeated simplified-flow request for the same pending payment, `method`, `asset` and `payerdata`, made before
`expiryDate` of details already issued on this path for it, MUST return those same details, with their `quote`,
instead of creating a new scan quote and new details. This extends 8.2 item 4 to the simplified flow, with the same
comparison of `payerdata` and the same exception after `PROOF_REJECTED`.

A provider whose `callback` has another scheme, host or port than the requested URL cannot meet the origin rule of
8.3 on this path. It still checks the parameters first, as above; a missing, repeated or malformed `method`, `asset`
or `payerdata` gets `INVALID_REQUEST` with `field` there too. It answers a request that passes this check with the
plain v2 pay request, as if `method`, `asset` and `payerdata` were absent; the wallet then continues with the regular flow for the payer's choice. The wallet tells the two v2 answers
apart by their fields: a v2 pay request has `tag` and `methods`; v2 transaction details have `amount` and `proof`
and no `methods`.

A wallet MUST use the simplified flow only when the payer has chosen the method and asset for this payment before the
scan (for example the wallet asked "pay with USDT on Polygon?" before opening the camera). A method and asset that
the payer has explicitly set in the wallet as their standing choice for such payments (for example a setting "always
pay with USDT on Polygon" that the payer turned on) counts as such a choice. A default that the wallet picked by itself
(for example the method used last, or the asset with the largest balance) is not a choice, and the wallet MUST NOT
use the simplified flow for it (Proposal P6, section 19).

In the simplified flow the wallet has not seen the `payerData` record yet. The v1 rule applies: it MAY attach
`payerdata` with `wallet`, with `refund` where `refund` applies to the method, or with both, but no other kind. On an
error the wallet falls back to the regular flow. It does the same when the answer has no `version` (v1 transaction
details of a provider without v2): it MUST NOT pay them and continues with the regular flow, which falls back to v1
under [6.2](#62-version-field). An answer without `version` that is a LUD-06 pay request (it has `tag` and no `uri`
or `pr`) is handled the same way: the wallet pays nothing on it and continues with the regular flow.

A simplified-flow request without `version` (the v1 simplified flow) is outside v2: a parallel provider answers it with
v1 transaction details or a v1 error as the README defines, and a v2-only provider answers it like any pay request
without `version`, with the plain LUD-06 answers of [16.4](#164-providers-that-serve-v2-only), ignoring `method` and
`asset`. A simplified-flow request with `version=2` is answered identically by a parallel and a v2-only provider.

## 10. Payer data

The `payerData` record, its kinds `refund`, `wallet` and `cashback`, their value formats per method, and every
MUST and SHOULD of the README sections "Payer Data", "Wallet", "Cashback" and of step 3 about payer data apply to v2
unchanged, with these substitutions:

- "the response from step 2" means the v2 pay request;
- "step 3" and "the call that fetches the transaction details" mean the v2 callback;
- "transaction details" means v2 transaction details.

When a listed mandatory kind is missing, or a listed kind that applies to the chosen method is malformed, the provider
answers HTTP 400 with code `PAYER_DATA_INVALID` and names the kind in `field` (v1 asked for an HTTP 400 "with a message
that names the missing or malformed kind").

`refund` is part of the choice: details issued with one `refund` value are a different request from details issued
with another (8.2 item 4 compares `payerdata`). A provider SHOULD issue details that differ in deposit address, exact
amount or invoice for requests with different `refund` values, as v1 recommends.

## 11. Crypto transaction and proof

### 11.1 The transaction

The wallet builds and sends the transaction from `uri` or `pr` exactly as v1 section "4. Crypto Transaction"
describes for the method (EVM chains, Bitcoin and Firo; Monero, Zano, Solana, Tron and Cardano; Spark; Internet
Computer; Lightning; BinancePay), with these changes:

- The fee rate comes from `minFee` of the transaction details, not of the pay request.
- The wallet MUST finish sending before `expiryDate` (for `hex`: the provider must receive the signed transaction
  before `expiryDate`). The proof of a payment made in time, and every repeat of it, is answered within the proof
  window of [11.3](#113-proof-response), up to 15 minutes after `expiryDate`; a wallet that has sent a payment (11.3)
  never pays again for the same pending payment.
- The proof URL is `proof.url`. The wallet MUST NOT derive it from `callback` (v1: replace `/cb` with `/tx`) or from
  `hint`.

### 11.2 Proof request

`GET <proof.url>?quote=<quote>&method=<method>&asset=<asset>&<kind>=<value>`

| Parameter | Presence | Meaning |
| --- | --- | --- |
| `quote` | REQUIRED | The `quote` of the transaction details. |
| `method` | REQUIRED | The method of the transaction details. |
| `asset` | REQUIRED | The asset of the transaction details (v1 required it only for `InternetComputer`). |
| `hex` | ONE OF | The raw signed transaction in hexadecimal, not broadcast by the wallet. |
| `tx` | ONE OF | The transaction hash after the wallet broadcast it; for `Spark` the transfer ID; for `InternetComputer` the transaction ID of a direct transfer. On EVM methods always the hash of a transaction, also of a bundle transaction that carried the payment as an ERC-4337 user operation; never a user-operation hash. |
| `sender` | ONE OF | For `InternetComputer` with ICRC-2 approve: the payer's Principal ID. |
| `userOp` | ONE OF | For EVM methods: the ERC-4337 user-operation hash of the payment, for a wallet that paid from a smart account and holds no transaction hash yet (Proposal P8, section 19). |

Exactly one of `hex`, `tx`, `sender` and `userOp` MUST be present, and it MUST be one that `proof.accepts` lists. The
pay request already names the same kinds per method in `methods[].proofKinds`, so a wallet MUST NOT offer a method whose
non-empty `proofKinds` contains no kind it can send; it then never spends a callback on a method it cannot prove. If
`proof.accepts` of the details nevertheless differs from `proofKinds` and contains no kind the wallet can send, the
wallet MUST NOT pay and offers another method.

Per method:

| Method | Proof kinds a provider MAY list | Notes |
| --- | --- | --- |
| `Ethereum`, `Arbitrum`, `Optimism`, `Polygon`, `Base`, `BinanceSmartChain` | `hex`, `tx`, `userOp` | v1 named `hex`; known providers also accept `tx`. A provider SHOULD list both `hex` and `tx`. `userOp` is OPTIONAL (Proposal P8, section 19; see smart-account payments below). `BinanceSmartChain` uses `ethereum:` with chain ID 56, as in v1. |
| `Bitcoin`, `Firo` | `hex`, `tx` | As for EVM. |
| `Monero`, `Zano`, `Solana`, `Tron`, `Cardano` | `tx` | As in v1. |
| `Spark` | `tx` | The transfer ID. The proof is REQUIRED; the acceptance rules of v1 section "Spark" apply, with "step 3" meaning the v2 callback. Retries follow [11.4](#114-spark-retries). |
| `InternetComputer` | `sender`, `tx` | ICRC-2 approve (`sender`) or direct transfer (`tx`), as in v1. |
| `Lightning` | none (`proof` is `null`) | Paying `pr` completes the payment. |
| `BinancePay` | none (`proof` is `null`) | The deep link in `uri` completes the payment in the Binance app. |
| `TaprootAsset` | none (`proofKinds` is `[]`) | v1 lists it only as unavailable and defines no details; v2 keeps that. A `TaprootAsset` entry in `methods` carries `"proofKinds": []`. |

**Smart-account payments (Proposal P8, section 19).** A wallet may pay on an EVM method from an ERC-4337 smart
account through a bundler. The payment then sits as a user operation inside a bundle transaction that the bundler
sends, and that transaction can carry the transfers of several payers.

- A provider that lists `tx` MUST accept the hash of a bundle transaction: it identifies the payment by the token
  transfer (for a token, the `Transfer` log of the token contract) or the native value transfer to the deposit address
  of the details inside that transaction, not by the sender or the recipient of the transaction itself. A
  native-coin transfer from a smart account is an internal call of the bundle transaction and emits no log, so
  finding it needs call tracing of that transaction (for example `debug_traceTransaction` or `trace_transaction` on a
  node that offers it).
- A wallet that holds the transaction hash of its payment sends it as `tx`. A wallet that holds only the
  user-operation hash sends it as `userOp` when `proof.accepts` lists `userOp`; otherwise it waits until the bundle
  transaction is known (for example from the user-operation receipt) and sends that transaction hash as `tx`. A wallet
  MUST NOT send a user-operation hash as `tx`.
- A provider that lists `userOp` MUST resolve it with the bundler method `eth_getUserOperationReceipt` (or an
  equivalent source), judge the payment by the user operation's own success and its own logs (not by the status of
  the bundle transaction, which can succeed while one of its user operations fails), and record the hash of the
  bundle transaction as `txId` ([11.3](#113-proof-response)).
- A provider MAY also resolve a `tx` value that is no transaction hash as a user-operation hash, for robustness; a
  wallet cannot rely on it.

Amount in the URI, per scheme (used by 8.3 and 17.4 item 3; every comparison is numeric):

| Method | URI scheme | Where the amount is | Unit |
| --- | --- | --- | --- |
| `Ethereum`, `Arbitrum`, `Optimism`, `Polygon`, `Base`, `BinanceSmartChain` | `ethereum:` (EIP-681) | Token transfer (`.../transfer?address=...&uint256=...`): `uint256`. Native coin: `value`. | `uint256`: smallest token unit (`amount` times 10 to the power of the token's decimals). `value`: wei. |
| `Bitcoin` | `bitcoin:` | `amount` | BTC |
| `Firo` | `firo:` | `amount` | FIRO |
| `Monero` | `monero:` | `tx_amount` | XMR |
| `Zano` | `zano:` | `amount` | units of `asset` |
| `Solana` | `solana:` | `amount` | units of `asset` |
| `Tron` | `tron:` | `amount` | units of `asset` |
| `Cardano` | `cardano:` | `amount` | ADA |
| `Spark` | `spark:` | `amount` | BTC |
| `InternetComputer` | `icp:` | `amount` | units of `asset` |
| `BinancePay` | `bnc:` deep link | none; the payer compares in the Binance app (17.4 item 3) | - |
| `Lightning` | none (`pr`) | the BOLT11 amount | BTC |

### 11.3 Proof response

HTTP 200 when the provider accepted the payment:

| Field | Type | Presence | Meaning |
| --- | --- | --- | --- |
| `version` | number | REQUIRED | `2`. |
| `txId` | string | REQUIRED | The transaction hash or transfer ID the provider recorded for this payment; for a `userOp` proof the hash of the bundle transaction that carried the user operation (11.2). |

```json
{
  "version": 2,
  "txId": "0x8f3c2a1b9d7e6f5041322e1d0c9b8a7f6e5d4c3b2a1908f7e6d5c4b3a2918070"
}
```

Errors: `PROOF_PENDING` (HTTP 503, the provider cannot decide yet; the wallet MAY send the same proof again after
`retryAfter`, on every method until 15 minutes after it sent the payment, as [11.4](#114-spark-retries) states for
Spark; after that it stops and relies on the [payment status](#12-payment-status) or the register),
`PROOF_REJECTED` (HTTP 400, final), `QUOTE_EXPIRED`, `INVALID_REQUEST`, and the codes 13.2 allows on every endpoint:
`UNKNOWN_LINK` (HTTP 404, the proof URL names no payment the provider knows), `RATE_LIMITED` and
`TEMPORARILY_UNAVAILABLE` (HTTP 503) and `INTERNAL_ERROR` (HTTP 500). After any answer of HTTP 500 or above the
wallet MAY repeat the same proof under the same 15-minute limit as after `PROOF_PENDING`; it never pays again for it
(see "No second payment" below). A provider MUST answer a repeated identical proof from what it already recorded
(`PROOF_PENDING` until it decides, then 200 or `PROOF_REJECTED`), so that a retry after a lost answer is safe; inside
the proof window the recorded result wins over items 6 to 12 below; after the window item 3 applies.

The provider takes the version of the proof from its `quote` (6.2). It MUST check a proof in this order and answer
the first result that applies:

1. The proof URL names no payment it knows: `UNKNOWN_LINK`.
2. `quote` is missing or repeated: `INVALID_REQUEST`, `field` `quote`.
3. `quote` is unknown, belongs to another payment or is past the proof window: `QUOTE_EXPIRED`.
4. `quote` was issued under v1: the whole request is judged and answered under v1, with v1 bodies.
5. The provider has a recorded result for this identical proof: that result.
6. `method` or `asset` is missing, repeated, malformed or not the one of the details: `INVALID_REQUEST`, `field`
   `method` or `asset` (in this order).
7. The proof kind: none or more than one of `hex`, `tx`, `sender` and `userOp` (`INVALID_REQUEST`, `field` `proof`),
   or one that `proof.accepts` does not list (`INVALID_REQUEST`, `field` naming that kind).
8. A first `hex` submission while another payment for the pending payment has been seen and is not yet decided
   (neither booked nor refused):
   `PROOF_REJECTED`. The provider MUST NOT broadcast that transaction; nothing was paid.
9. The provider cannot see the reported transaction, user operation, transfer or approval yet, or cannot decide on
   it yet: `PROOF_PENDING`, on every method (as [11.4](#114-spark-retries) states for Spark), also when the pending
   payment was completed by another payment meanwhile. A provider MUST NOT answer `PROOF_REJECTED` for a
   transaction or transfer it cannot see yet; an unseen transaction always gets `PROOF_PENDING` first. A `hex`
   proof carries the transaction itself, so the provider sees it on receipt; it may still answer `PROOF_PENDING`
   while it cannot decide.
10. The pending payment was completed by another payment: the proof is a double payment. Once the provider sees it,
    it does not book it, answers `PROOF_REJECTED`, also for a `hex` proof received after `expiryDate`, and refunds
    funds it received under [15](#15-refunds-and-cashback) ([16.5](#165-parallel-operation); Proposal P14,
    section 19). A double payment therefore gets `PROOF_PENDING` while unseen and `PROOF_REJECTED` once seen.
11. A `hex` proof whose signed transaction the provider had not received before `expiryDate`: `QUOTE_EXPIRED`
    (below).
12. Otherwise the payment itself decides: 200, or `PROOF_REJECTED` when it fails the rules of the details.

**Proof window.** The `quote` of issued details stays valid at the proof endpoint until 15 minutes after their
`expiryDate` for a payment made in time, which means:

- a `tx`, `userOp` or `sender` proof of a payment the wallet sent before `expiryDate`;
- a `hex` proof whose signed transaction the provider received before `expiryDate`, including every later repeat of
  that same proof.

Which evidence decides "sent before `expiryDate`", so that implementations agree at the edge: the earliest of these
times that the provider can establish, compared with `expiryDate`:

- for an on-chain transaction (also a bundle transaction): the time the provider first saw it, in the mempool through
  its own node or a node it uses, or else the timestamp of the block that included it;
- for a `Spark` transfer: its creation time as the Spark network records it;
- for `InternetComputer`: the timestamp of the ledger transaction, or of the ICRC-2 approval for `sender`.

The wallet cannot see these times. The provider therefore SHOULD set `expiryDate` with the margin of
[14](#14-timing-rules) (row "`expiryDate` leaves the provider room"), so that a payment the wallet sends before
`expiryDate` is seen before it.

Within the window the provider MUST NOT answer `QUOTE_EXPIRED` to such a proof; it answers `PROOF_PENDING` until it
can decide, and then 200 or `PROOF_REJECTED`. The window matches the 15-minute repetition limit above and covers
wallets that wait minutes for an on-chain hash.

The provider answers `QUOTE_EXPIRED` at the proof endpoint only when the `quote` is unknown, belongs to another
payment, or is past that window, or for a `hex` proof whose signed transaction it had not received before
`expiryDate`. Such a `hex` transaction was never broadcast, so nothing was paid, and the provider MUST NOT broadcast
it.

**No second payment.** On every method, a wallet that has sent a payment for some details MUST NOT pay again for that
pending payment, whatever a later proof answer says (`PROOF_PENDING`, `PROOF_REJECTED`, `QUOTE_EXPIRED`) and also
after a timeout. A wallet has sent a payment when it broadcast a transaction, submitted a user operation to a
bundler, made a transfer, approved an allowance, paid an invoice or opened the BinancePay deep link, and, for a `hex`
proof, as soon as any submission of that signed transaction was answered 200 or with any HTTP status of 500 or above
(`PROOF_PENDING`, `RATE_LIMITED`, `TEMPORARILY_UNAVAILABLE`, `INTERNAL_ERROR` or another), or got no answer, because
the provider may have broadcast it. The wallet then follows `statusUrl` ([12](#12-payment-status)) or leaves the
decision to the register; refunds follow [15](#15-refunds-and-cashback). For Spark, [11.4](#114-spark-retries)
describes how the same transfer may be reported again.

A provider MUST NOT broadcast a signed transaction of a `hex` proof whose first submission it answers with an error
status below 500 (a 4xx status), and MUST NOT answer the first submission with a 4xx status once it has broadcast that
transaction (it answers 200 or `PROOF_PENDING` then; a later `PROOF_REJECTED`, for example after the transaction
failed on chain, comes only on a repeat). So a wallet whose `hex` proof was answered on its first submission with a
4xx status (`PROOF_REJECTED`, `QUOTE_EXPIRED`, `INVALID_REQUEST` or `UNKNOWN_LINK`) has paid nothing; it MUST NOT
broadcast that signed transaction itself, and it MAY fetch the pay request again and start over. This is the only case
in which a wallet that made a proof submission may pay again. In this section and in [13](#13-errors), "below 500" for a
proof answer always means an error status from 400 to 499, never 200.

### 11.4 Spark retries

v1 says: if the Spark proof call returns an error, do not send a second transfer; to retry, fetch the payment details
again and report the same transfer ID with the quote ID returned there; a quote that has rejected a transfer cannot be
used again. v2 replaces that procedure as follows:

1. While the provider cannot see the reported transfer yet, or it is still settling, the provider MUST answer
   `PROOF_PENDING` (HTTP 503), not `PROOF_REJECTED`. The wallet repeats the identical proof (same `quote` of the
   details, same transfer ID) after `retryAfter`, until 15 minutes after it sent the transfer. That limit wins in
   both directions: the wallet keeps repeating after `expiryDate` when that comes earlier (a transfer sent in time
   stays valid), and it stops at 15 minutes even when `expiryDate` is later. No new quote is needed for this case,
   which was the usual reason for the v1 retry.
2. The provider answers `PROOF_REJECTED` only when it has seen the transfer and it fails a v1 acceptance rule (wrong
   address, wrong amount, created outside the validity of any Spark details of this payment, or assigned to another
   quote), or when it has seen the transfer and the pending payment was completed by another payment (a double
   payment, 11.3 item 10, refunded under [15](#15-refunds-and-cashback)). The quote of these details cannot be used
   again for a Spark proof, as in v1.
3. After `PROOF_REJECTED` or `QUOTE_EXPIRED` the wallet MUST NOT send a second transfer. It MAY report the same
   transfer ID once more under new details: it fetches the v2 pay request again, calls the callback for `Spark` and
   `BTC`, and sends the same transfer ID with the `quote` of the new details. The provider accepts it there if the
   transfer meets the v1 acceptance rules for this payment (in particular its address and exact amount match Spark
   details of this payment and it was created within their validity, as stated below). This is the v1 procedure
   with "the quote ID returned there" read as the `quote` of the new transaction details. The new details come at
   once: after `PROOF_REJECTED` the rejected details are used up and the provider issues new ones (exception of 8.2 item
   4); after `QUOTE_EXPIRED` the earlier details are no longer valid in any case.
   The transfer matches the new details only if its amount equals their `amount`. With a price in `BTC` that is the
   rule; with a price in another currency the new `amount` has usually moved with the rate, and the transfer no
   longer matches it. The provider then judges the transfer under the v1 Spark rules against every Spark details it
   issued for this payment, not only the new ones: when the transfer went to the address and has the exact amount of
   earlier Spark details of this payment and was created within their validity, the provider accepts it under the new
   `quote` (it fulfils the binding offer of those details, [17.1](#171-binding-quote)). When it matches no Spark
   details of this payment, the provider answers `PROOF_REJECTED`, and the funds are refunded under
   [15](#15-refunds-and-cashback). In neither case does the wallet send a second transfer.
4. The payer's earlier choice of Spark for this payment covers the new callback of item 3; the wallet MUST NOT use
   this procedure to obtain details for any other method.

## 12. Payment status

When the transaction details carry `statusUrl`, the wallet MAY follow the payment with

`GET <statusUrl>[?wait=<seconds>]`

`wait` is a whole number from `0` to `25`; absent means `0`. A provider MUST treat a value above `25` as `25` (the
request is answered as usual, HTTP 200 with the status, after at most 25 s). While the status is `Pending`, the
provider MUST hold the request until the status changes or `wait` seconds have elapsed, whichever comes first, and
then answer. A status request for a payment the provider does not know MUST get the v2 error body with
`UNKNOWN_LINK` (HTTP 404). The wallet waits at least
`wait` + 10 s for the answer; a wallet whose HTTP client cannot wait that long chooses a smaller `wait`. On a timeout
it MAY ask again; a timeout says nothing about the payment.

| Field | Type | Presence | Meaning |
| --- | --- | --- | --- |
| `version` | number | REQUIRED | `2`. |
| `status` | string | REQUIRED | `Pending`, `Completed`, `Cancelled` or `Expired`. Every value except `Pending` is final. `Pending` may last longer than the callback's `PAYMENT_NOT_PENDING`, until the provider's final settlement read; after that read the status MUST be final. |

```json
{
  "version": 2,
  "status": "Completed"
}
```

A provider SHOULD offer `statusUrl`; it is RECOMMENDED, not REQUIRED (Proposal P9, section 19). Without it, a wallet MAY
use the v1 practice of fetching the pay URL again with `timeout=0`: a `NO_PENDING_PAYMENT` answer or a different
`quote.payment` means the register no longer waits for this payment. The register, not the wallet, is the authority on
whether the payment is booked.

The status belongs to the pending payment, not to a version or a quote. The status endpoint is a v2 endpoint and
MUST always answer with the v2 body, also when the payment was completed by a v1 payment or by a LUD-06 Lightning
payment: `Completed` means that some payment completed it, whatever version it was made under, and a wallet whose own
payment lost to another one ([16.5](#165-parallel-operation)) learns that from its proof answer, not from the status
(methods without a proof: 16.5 item 6). The same
holds for polling the pay URL: a request with `version=2` and a request without it show the same pending payment, and
once it has ended, by a payment of either version, both answer that no payment is pending (v2 `NO_PENDING_PAYMENT`, or
the v1 or LUD-06 404 answer) or show the next pending payment. `wait` exists only on the status endpoint, and the
`timeout` of a pay request follows the version of that request (7.1 for `version=2`, v1 for a request without it at a
parallel provider, 16.4 at a v2-only provider).

## 13. Errors

### 13.1 Error body

Every v2 error answer of every endpoint uses one body. It is readable by LUD-06 wallets (`status`, `reason`), by
clients of existing providers (`statusCode`, `message`, `error`) and by v2 wallets (`code`).

| Field | Type | Presence | Meaning |
| --- | --- | --- | --- |
| `version` | number | REQUIRED | `2`. |
| `status` | string | REQUIRED | `ERROR` (LUD-06). |
| `code` | string | REQUIRED | Machine code from 13.2. |
| `reason` | string | REQUIRED | Human-readable text (LUD-06). |
| `statusCode` | number | REQUIRED | The HTTP status of the answer. |
| `message` | string | REQUIRED | Same text as `reason`. |
| `error` | string | REQUIRED | The HTTP reason phrase of `statusCode` (`Bad Request`, `Not Found`, `Service Unavailable`, ...). |
| `field` | string | CONDITIONAL | REQUIRED for `INVALID_REQUEST` and `PAYER_DATA_INVALID`: the parameter or payer data kind at fault (for the proof kind see 11.3 item 7). Absent for other codes. |
| `retryAfter` | number | OPTIONAL | For HTTP 503: seconds the wallet SHOULD wait before it repeats the request. |

The `NO_PENDING_PAYMENT` answer adds the link fields of [7.4](#74-no-pending-payment).

A request outside v2 never gets this body: a pay request, simplified-flow request or callback without `version=2`
gets v1 bodies at a parallel provider and LUD-06 bodies at a v2-only provider
([16.4](#164-providers-that-serve-v2-only)), and a proof naming a v1 quote gets v1 bodies (6.2). A proof naming an
unknown quote and a status request get this body at every v2 provider.

```json
{
  "version": 2,
  "status": "ERROR",
  "code": "QUOTE_EXPIRED",
  "reason": "Quote expired",
  "statusCode": 404,
  "message": "Quote expired",
  "error": "Not Found"
}
```

```json
{
  "version": 2,
  "status": "ERROR",
  "code": "PAYER_DATA_INVALID",
  "reason": "Malformed refund address for method Polygon",
  "statusCode": 400,
  "message": "Malformed refund address for method Polygon",
  "error": "Bad Request",
  "field": "refund"
}
```

### 13.2 Codes

The HTTP status of each code is fixed. A wallet decides by `code`; a wallet that does not know a code decides by the
HTTP status: an error status from 400 to 499 is final for this request, 500 and above MAY be retried.

The twelve codes are the maximum set; a provider uses only those its behaviour can produce. A provider that lists no
`payerData` never answers `PAYER_DATA_INVALID`.

| Code | HTTP | Endpoints | Meaning | Wallet action |
| --- | --- | --- | --- | --- |
| `NO_PENDING_PAYMENT` | 404 | pay request, simplified flow | No payment is pending at this register. | Tell the payer; MAY ask again with `timeout`. |
| `UNKNOWN_LINK` | 404 | all | The link or payment ID does not exist. | Show an invalid link. |
| `QUOTE_EXPIRED` | 404 | callback, proof | Callback: the quote is unknown, expired or belongs to another payment, or was issued by a v1 answer (8.2 item 1). Proof: the quote is unknown, belongs to another payment or is past the proof window, or a `hex` proof whose signed transaction the provider had not received before `expiryDate` (11.3); never, inside the proof window, for a repeat of a proof received in time, which gets the recorded result. | Callback: fetch the pay request again. Proof: a wallet that has sent a payment MUST NOT pay again; it follows `statusUrl` or the register (Spark: 11.4). A `hex` wallet has sent a payment once any submission of that signed transaction was answered 200 or 500 and above, or got no answer. A `hex` proof answered with an error status from 400 to 499 (this code included) on its first submission paid nothing; then the wallet MAY fetch the pay request again (11.3). |
| `PAYMENT_NOT_PENDING` | 404 | callback, simplified flow | The payment was completed (also by a payment of another wallet or of the other version, 16.5), cancelled or expired, or it ends too soon for details valid at least 30 s (8.3). | Fetch the pay request again. |
| `METHOD_UNAVAILABLE` | 400 | callback, simplified flow | The method and asset are not offered, currently not available, or the provider could not obtain an amount in time. | Offer another method. |
| `PAYER_DATA_INVALID` | 400 | callback, simplified flow | A mandatory kind is missing or a kind is malformed; `field` (REQUIRED) names the kind. | Correct the payer data or give up. |
| `INVALID_REQUEST` | 400 | all | A parameter is missing, repeated or malformed; `field` (REQUIRED) names it. | Final. |
| `PROOF_REJECTED` | 400 | proof | The provider refuses the proof for good, only for a transaction or transfer it has seen, also for a payment made after the pending payment was completed by another payment, and for a first `hex` submission while another payment settles (11.3 items 8 to 10, 16.5). | Do not pay again; show the failure. Exception: a `hex` proof answered so on its first submission was never broadcast, and the wallet MAY fetch the pay request again (11.3). |
| `PROOF_PENDING` | 503 | proof | The provider cannot decide on the proof yet, in particular while it cannot see the reported transaction or transfer, also a double payment (11.3 item 9). | Repeat the same proof after `retryAfter`, at most until 15 minutes after the payment was sent; the payment counts as sent (also for `hex`), so the wallet MUST NOT pay again (11.3). |
| `TEMPORARILY_UNAVAILABLE` | 503 | all | The provider cannot serve the request now; on the callback also while a payment for the pending payment has been seen and is not yet decided (8.2 item 1), with `retryAfter`. | Retry later or choose another method. On the callback: wait `retryAfter`, then fetch the pay request again (8.4 item 2). On the proof: repeat the same proof as after `PROOF_PENDING`; never pay again (11.3). |
| `RATE_LIMITED` | 503 | all | Too many requests. | Retry after `retryAfter`. On the proof: as for `TEMPORARILY_UNAVAILABLE`. |
| `INTERNAL_ERROR` | 500 | all | Unexpected provider error. | Retry later. On the proof: as for `TEMPORARILY_UNAVAILABLE`. |

The statuses follow what existing wallets already read: on the callback, 404 means an expired quote and 400 means an
unavailable rail; on the proof, any error status from 400 to 499 is final. Rate limiting uses 503, not 429, because
existing wallets read 429 as a final refusal.

## 14. Timing rules

| Rule | Bound | Strength |
| --- | --- | --- |
| Pay request (v2) | The provider sends the complete answer within **100 ms** of receiving the request, measured at its own server, for every single request. Averages or percentiles never excuse an overrun. The only time not counted is the wait of `timeout` while no payment is pending. | MUST |
| Pay request (v2) | While building the answer, the provider makes no request to a third party and no price lookup. | MUST |
| Pay request (v2), simplified-flow fallback | The plain v2 pay request answered to a simplified-flow request (8.3, 9) is bound by both rules above. | MUST |
| Pay request (v1 answer of a parallel provider) | Within 100 ms as above, as far as the provider can meet it while keeping the v1 answer valid ([16.2](#162-what-a-parallel-provider-does-for-v1-wallets); Proposal P4, section 19). | SHOULD |
| Pay request (LUD-06 answer of a v2-only provider) | Within 100 ms as above, from the provider's own price data ([16.4](#164-providers-that-serve-v2-only); Proposal P13, section 19). | SHOULD |
| `timeout` | At most 10 s. | MUST |
| Pay request, wallet | The wallet sends `timeout` on every pay request and waits at least `timeout` + 10 s for the answer, which also covers a v1 answer; on a timeout it shows an error, starts no payment and offers a retry. | MUST |
| Callback | The provider answers (details or error) within **10 s** of receiving the request (Proposal P5, section 19). | MUST |
| Callback | Within 3 s. Within 1 s when the amount needs no third party (Proposal P5, section 19). | SHOULD |
| Callback, wallet | The wallet waits at least 12 s before it gives up (Proposal P5, section 19). | MUST |
| Simplified flow | The provider answers within `timeout` + 10 s. | MUST |
| Simplified flow, wallet | The wallet waits at least `timeout` + 12 s before it gives up. | MUST |
| `expiryDate` | At least 30 s after the details are first sent (a repeat under 8.2 item 4 returns the same `expiryDate`). | MUST |
| `expiryDate` | At least 60 s after the details are first sent. | SHOULD |
| `expiryDate` | Leaves the provider room to receive a payment sent just before it (for example a funding margin before a third party's own deadline). | SHOULD |
| `quote.expiration` | At least 60 s after the pay request is sent, unless the pending payment ends earlier. | SHOULD |
| Proof | The provider answers within 15 s, otherwise `PROOF_PENDING`; the wallet waits at least 20 s. | MUST |
| Proof window | The `quote` of issued details stays valid at the proof endpoint until 15 minutes after `expiryDate` for a payment made in time: a `tx`, `userOp` or `sender` proof of a payment sent before `expiryDate` (judged by the evidence 11.3 names), or a `hex` proof whose signed transaction the provider received before `expiryDate`, with all its repeats. Inside the window no `QUOTE_EXPIRED`; a repeated proof gets the recorded result ([11.3](#113-proof-response)). | MUST |
| Status | `wait` at most 25 s. | MUST |
| Status, wallet | The wallet waits at least `wait` + 10 s, choosing `wait` so that this fits its HTTP client. | MUST |
| Proof repetition, wallet | After `PROOF_PENDING` the wallet repeats the same proof at most until 15 minutes after it sent the payment (for Spark the transfer), on every method ([11.3](#113-proof-response), [11.4](#114-spark-retries)). | MUST |

Rationale: the 100 ms bound makes the scan as fast as a plain LNURL request, so the slowest third party never delays
the first screen. A provider meets it by keeping what it needs for the answer (the pending payment, its methods and
assets, the price) in its own store, and by doing every third-party call in the callback.

## 15. Refunds and cashback

The README section "Refunds" and the cashback rules apply to v2 unchanged, with "transaction details" meaning v2
transaction details and "step 2" meaning the v2 pay request. In particular:

- A refund to the `refund` address applies only to funds that match transaction details the provider issued, under
  the matching rules of v1 (deposit address, asset and exact amount; the invoice for Lightning; the exact amount for
  Spark), whether or not those details have expired.
- The `InternetComputer` pull rule (refund to the account the provider pulled from) stays.
- A provider MUST NOT assume that the on-chain sender of other funds is the payer.
- A reward to the `cashback` address requires that every request for which matching details were returned carried
  the same `cashback` address.

## 16. Coexistence with version 1 and migration

### 16.1 One QR code, three kinds of wallets, three kinds of providers

| Wallet | Request | v1-only provider | Parallel provider | v2-only provider |
| --- | --- | --- | --- | --- |
| Plain LNURL wallet | `GET <pay URL>` | The v1 answer, which is a LUD-06 pay request where Lightning is offered; it pays through the LUD-06 callback. | Same as the v1-only provider (16.2 item 2). | The plain LUD-06 answer of 16.4; it pays through the LUD-06 callback. |
| v1 wallet | `GET <pay URL>` (optionally `timeout`, `method`, `asset`) | The v1 answer as in the README. | The v1 answer as in the README (16.2). | The plain LUD-06 answer of 16.4: the wallet pays over Lightning as a plain LNURL wallet or pays nothing. |
| v2 wallet | `GET <pay URL>?version=2&timeout=<seconds>` | The v1 answer; the wallet continues in v1 (6.2). | The v2 answer. | The v2 answer. |
| v2 wallet, simplified flow | `GET <pay URL>?version=2&timeout=<seconds>&method=<method>&asset=<asset>` | v1 transaction details (no `version`), which the wallet MUST NOT pay: it continues with the regular v2 request above (6.2, 9). | v2 transaction details. | v2 transaction details. |

Every case in which one provider meets requests of both versions for the same payment is listed with its one result
in [16.6](#166-cases-of-parallel-operation).

### 16.2 What a parallel provider does for v1 wallets

v1 requires `transferAmounts`, an amount for every method and asset, in the scan answer. Decision 2 and goal 2
govern v2 answers only; v1 answers stay as v1 defines them. The 100 ms rule of [14](#14-timing-rules) binds v2
answers (MUST); for v1 answers it is RECOMMENDED (SHOULD) (Proposal P4, section 19). A parallel provider:

1. MUST answer requests without `version` with v1 answers, for as long as it serves v1 (16.3).
2. MUST keep its v1 answers payable by plain LNURL wallets wherever it offers Lightning: a v1 answer of a provider
   that offers Lightning for the payment is a valid LUD-06 `payRequest` with `tag`, `callback`, `metadata`,
   `minSendable` and `maxSendable`, and carries the `Lightning` entry with its `BTC` amount in `transferAmounts`. It
   computes these amounts from its own price data, as today. The README shows `minSendable` and `maxSendable` in its
   example without mandating them; this draft requires them in v1 answers only when the provider offers Lightning,
   because only then can a plain LNURL wallet pay, and plain LNURL wallets depend on this answer.
3. MUST NOT put an amount into a v1 answer that it will not honour for that quote.
4. For an asset whose amount needs a third party, it uses one of these options in its v1 answers
   (Proposal P4, section 19):
   - **(a)** RECOMMENDED: leave the asset out of `transferAmounts`; a method with no asset left is listed with
     `available` false and an empty `assets` array, as v1 already shows for unavailable methods. This keeps the v1
     answer within the 100 ms rule and obtains no amount the payer did not choose;
   - **(b)** NOT RECOMMENDED: list the asset only when it already holds a valid amount for it, obtained in the
     background (for example right after the payment became pending), and leave it out otherwise as in (a). This is
     the closest to the pre-computation that decision 2 rejects for v2: it obtains third-party amounts for every
     payment whether or not the payer uses them;
   - **(c)** MAY, during a transition: keep serving v1 as before, obtaining the amounts while the request waits, at the
     latency of v1. A provider that uses (c) does not meet the SHOULD of the 100 ms rule for those answers.

All three keep every existing wallet working: v1 wallets offer a rail only when `transferAmounts` has an entry with
that asset and `available` true, so a left-out asset hides that rail without any error, while every other rail,
including Lightning for plain LNURL wallets, keeps working. v1 wallets that need a left-out rail get it by moving to
v2.

### 16.3 Migration path

Providers that serve v1 today (they become parallel providers):

1. Implement the v2 pay request next to v1 on the same pay URL, selected by `version=2`.
2. Implement the v2 callback on the same callback URL; the callback tells v2 requests apart by `version=2` and by the
   scan quote, which records the version it was issued for.
3. Add `proof.url` and, recommended, `statusUrl` (Proposal P9, section 19).
4. Move every third-party call out of the v2 scan into the v2 callback. For v1 answers, use option (a) of 16.2, or
   option (c) during a transition; avoid option (b) (Proposal P4, section 19).
5. Keep serving v1. v1 stays a valid version: while v2 is a draft it has no end date, and once v2 is adopted any end
   of v1 as a version is announced in this repository at least 12 months before it takes effect. A provider that
   serves v1 on a pay URL MUST keep answering v1 requests on it until at least 12 months after it has announced
   publicly (in its own documentation and to the merchants of that pay URL) that it stops; only then MAY it serve
   that pay URL as a v2-only provider (Proposal P3, section 19).

New providers, and providers after such a notice, MAY serve v2 only on a pay URL and then follow 16.4 (Proposal P3,
section 19).

Wallets:

1. Send `version=2` on the first request of every scan.
2. Read `version` in the answer; without it, continue in v1 exactly as today.
3. Replace the v1 checks as [18.2](#182-what-replaces-the-checks-of-an-existing-v1-wallet) states.
4. Keep the v1 flow for providers that answer v1.

### 16.4 Providers that serve v2 only

A v2-only provider answers every request with `version=2` exactly as this draft defines for a v2 provider; a v2
wallet cannot tell it from a parallel provider. To every request without `version=2` (6.1, 8.1) it MUST give only the
plain LUD-06 answers below, so that plain LNURL wallets keep paying over Lightning and no wallet can mistake such an
answer for an OpenCryptoPay pay request (Proposal P13, section 19).

1. **Pay request without `version`**, also with `version=1` or another value than `2`, and also a v1 simplified-flow
   request, whose `method`, `asset` and `payerdata` the provider ignores. The wait follows 7.1: an absent, empty or
   unparseable `timeout` is `0`, and a value above `10` is `10`. Then:
   - **a. A payment is pending and the provider offers `Lightning` with `BTC` for it, available:** HTTP 200 with a
     LUD-06 pay request: `tag` (`payRequest`), `callback`, `minSendable` and `maxSendable`, both equal to the price in
     millisatoshi, computed from the provider's own price data without a third party, and `metadata` with exactly one
     `text/plain` entry (LUD-06). The provider MUST NOT put an amount into it that it will not honour (item 2). It MAY
     add fields that other LUDs define, with their LUD meaning (for example `commentAllowed` of LUD-12, or `payerData`
     of LUD-18 with LUD-18 kinds only). It MUST NOT carry any other field of [7.2](#72-response): no `version`,
     `standard`, `possibleStandards`, `transferAmounts`, `quote`, `requestedAmount`, `methods`, `id`, `externalId`,
     `mode`, `displayName`, `displayQr`, `recipient` or `route`, and no payer-data kind `refund`, `wallet` or
     `cashback`.
   - **b. A payment is pending, but the provider offers no available `Lightning` for it:** HTTP 400 with the LUD-06
     error body. Its `reason` SHOULD tell the payer that this payment needs a wallet with OpenCryptoPay version 2.
   - **c. No payment is pending after the wait:** HTTP 404 with the LUD-06 error body.
   - **d. The pay URL is unknown:** HTTP 404 with the LUD-06 error body.

   The LUD-06 error body is the JSON object `{"status": "ERROR", "reason": "<text>"}`: exactly these two fields, no
   `version`, no `code` and none of the fields 7.4 adds.
2. **Callback without `version` with `amount`** (the LUD-06 second step; the provider ignores every other parameter):
   while the payment is pending and `amount` equals `minSendable` of a LUD-06 answer the provider gave for this
   pending payment and still honours, HTTP 200 with `{"pr": "<invoice>", "routes": []}`, a BOLT11 invoice for exactly
   that amount whose `description_hash` is the SHA-256 hash of the `metadata` string of that answer; for any other
   amount HTTP 400 with the LUD-06 error body; when the payment is no longer pending HTTP 404 with the LUD-06 error
   body.
3. **Callback without `version` and without `amount`** (a v1 callback with `quote`, `method` and `asset`, also one
   naming a v2 quote): HTTP 404 with the LUD-06 error body. The provider issues no details.
4. **Proof shaped like a v1 proof.** Every quote of a v2-only provider is a v2 quote, so it judges every proof under v2
   (11.3): a quote it does not know gets `QUOTE_EXPIRED` (HTTP 404, v2 body), and a v2 quote without `asset` gets
   `INVALID_REQUEST` (HTTP 400, `field` `asset`). In neither case does it broadcast a `hex` transaction.
5. **Status:** as at every v2 provider ([12](#12-payment-status)).
6. A Lightning payment made through items 1 and 2 completes the pending payment like any other payment, and 16.5
   items 4 to 6 apply to it as to a payment of another version.

**What a v1 wallet experiences.** A v1 wallet that scans the QR code of a v2-only provider receives an answer without
`standard`, `possibleStandards` and `transferAmounts`. This draft does not change v1 wallets; the expected behaviour,
which the answers above are built for, is: a v1 wallet that can pay Lightning treats the answer as a plain LUD-06 pay
request and pays the fixed amount over Lightning through the LUD-06 callback; a v1 wallet that cannot shows that it
cannot pay this link and pays nothing. In neither case is a payment lost: the Lightning payment completes the pending
payment, and otherwise nothing was paid. The v2-only provider gives a v1 wallet no quote and no deposit address
(items 1 and 3), so a v1 wallet cannot send funds under an OpenCryptoPay quote there, and a v1 proof gets a v2 error
without effect (item 4). A v2 wallet whose answer arrives without `version` follows 6.2.

### 16.5 Parallel operation

A parallel provider serves v1 and v2 for the same pending payment at the same time. The two versions are two views of
one pending payment and do not disturb each other. A parallel provider MUST give the results this section states
(Proposal P14, section 19, where this section goes beyond 6.2 and 8.2):

1. **Version of a request.** A pay request, a simplified-flow request and a callback have the version their `version`
   parameter names (6.1, 8.1); a proof has the version of its quote (6.2, 11.3); the status endpoint is always v2
   (12). The `timeout` of a pay request follows the version of that request (12).
2. **Quotes of the other version.** Every quote is issued under one version, records it, and is valid only in
   requests of that version (8.2, 17.3). A v2 callback naming a v1 quote gets `QUOTE_EXPIRED`; a v1 callback naming a
   v2 quote gets HTTP 404 with the v1 error body; neither issues details.
3. **Several open quotes.** Every v2 pay request answer carries its own scan quote (7.2), and v1 answers carry their
   quotes as v1 defines. Details issued under different quotes, of either version, are independent binding offers,
   each valid until its own `expiryDate` ([17.1](#171-binding-quote)); issuing, repeating or using one never changes,
   extends or ends another (8.2), and they SHOULD differ (8.3). So two wallets, of the same or of different versions,
   can hold valid details for the same pending payment at the same time.
4. **The first booked payment wins.** The pending payment is completed by the first payment the provider books for
   it, whatever version, quote or wallet it was made under: for `Lightning` the first invoice settled, for every other
   method the first payment the provider accepts. The provider's own booking decides the order.
5. **After the payment has ended.** Every other quote and details of the payment end with it: a v2 callback gets
   `PAYMENT_NOT_PENDING`, or `QUOTE_EXPIRED` once its scan quote is past `quote.expiration` (8.2 item 1 checks the
   quote first); a v1 callback and the LUD-06 callback get the v1 error answer, HTTP 404 with the v1 error body
   (8.1; at a v2-only provider the LUD-06 error body, 16.4 item 2); a pay request gets
   `NO_PENDING_PAYMENT` (v2) or the v1 404 answer, or shows the next pending payment with another `quote.payment`.
6. **A second payment is a double payment and is never lost.** A payment made under any other quote of the ended
   payment is not booked for it. Its proof gets `PROOF_PENDING` under v2 while the provider cannot see the payment
   yet and then `PROOF_REJECTED` (11.3 items 9 and 10), or a v1 error with HTTP 400 under v1, also inside the proof
   window ([17.1](#171-binding-quote)). The provider MUST NOT broadcast the `hex` transaction of such
   a proof, so a wallet whose `hex` proof was refused this way on its first submission has paid nothing (11.3). Funds
   that did arrive (an on-chain, Spark or ICP transfer, a paid invoice, a Binance Pay payment) are handled as a refund
   under [15](#15-refunds-and-cashback). On methods without a proof (`Lightning`, `BinancePay`) the provider SHOULD
   prevent a second payment where it can, for example by cancelling the open invoices and Binance Pay orders of the
   payment once it is completed.
7. **Proof and status across versions.** A proof is judged under the version of its quote: a proof shaped like a v1
   proof that names a v2 quote is a v2 proof (without `asset` it gets `INVALID_REQUEST` with `field` `asset`; with it,
   it is judged like any v2 proof), and a proof with v2 parameters that names a v1 quote is a v1 proof with v1
   answers. The status endpoint and the pay URL show the one pending payment, whichever version completed it (12).

### 16.6 Cases of parallel operation

Each case has exactly one result, and a provider of the named kind MUST give it. "v1 body" is the error body of v1
(`statusCode`, `message`, `error`); "LUD-06 body" is the LUD-06 error body of 16.4. The cases `PC-*` concern a parallel
provider, the cases `OC-*` a v2-only provider. The conformance set `spec/v2-conformance.json` tests every case.

| Case | Situation | Result |
| --- | --- | --- |
| `PC-01` | v1 scan, then a v2 callback with the v1 quote. | `QUOTE_EXPIRED`, HTTP 404, v2 body; no details (8.2). |
| `PC-02` | v2 scan, then a v1 callback (no `version`) with the v2 quote. | HTTP 404, v1 body; no details (8.2). |
| `PC-03` | v2 scan, then the LUD-06 callback `?amount=` (no `version`). | Answered as LUD-06 for the pending payment, independent of the v2 quote: `pr` for the LUD-06 amount of the v1 answer, otherwise the v1 error answer (8.1). |
| `PC-04` | Pay request or callback with `version=1` or `version=3`. | Treated as without `version`: v1 answer (6.1, 8.1). |
| `PC-05` | One wallet asks v1, another v2, for the same pending payment. | Each gets its own quote and, after its callback, its own details; both stay valid until their own expiry (16.5 item 3). |
| `PC-06` | Two wallets of the same version scan the same payment at once. | Each gets its own scan quote and its own details (7.2, 16.5 item 3). |
| `PC-07` | Both wallets pay. | The first payment the provider books completes the payment (16.5 item 4). |
| `PC-08` | The losing wallet calls the callback after the payment ended. | v2: `PAYMENT_NOT_PENDING`, HTTP 404, or `QUOTE_EXPIRED`, HTTP 404, once its scan quote has expired. v1: HTTP 404, v1 body (16.5 item 5). |
| `PC-09` | The losing wallet fetches the pay request after the payment ended. | v2: `NO_PENDING_PAYMENT`, HTTP 404, or the next payment; v1: the v1 404 answer, or the next payment (16.5 item 5). |
| `PC-10` | The losing wallet had already paid and sends its proof. | v2: `PROOF_PENDING`, HTTP 503, while the provider cannot see the payment yet (11.3 item 9), then `PROOF_REJECTED`, HTTP 400, as the final answer, also for a `hex` proof received after `expiryDate` (11.3 item 10); v1: v1 error, HTTP 400. A `hex` transaction is not broadcast; received funds are refunded under 15 (16.5 item 6). |
| `PC-11` | The same payment is paid once under a v1 quote and once under v2 details. | The first booked completes it; the second is handled as `PC-10`: under v2 `PROOF_PENDING` while unseen, then `PROOF_REJECTED`, and a refund under 15 (16.5 items 4 and 6); payments without a proof: refund (16.5 item 6). |
| `PC-12` | A proof shaped like v1 (no `asset`) names a v2 quote. | Judged as v2: `INVALID_REQUEST`, HTTP 400, `field` `asset`; nothing broadcast (11.3, 16.5 item 7). |
| `PC-13` | A proof with v2 parameters names a v1 quote. | Judged and answered as v1, without `version` (6.2, 16.5 item 7). |
| `PC-14` | A proof names a quote the provider does not know. | `QUOTE_EXPIRED`, HTTP 404, v2 body (6.2). |
| `PC-15` | The status URL is read after a v1 payment completed the payment. | v2 body with `Completed` (12). |
| `PC-16` | A wallet polls the pay URL after a payment of the other version completed the payment. | v2 request: `NO_PENDING_PAYMENT` or another `quote.payment`; v1 request: the v1 404 answer or another payment (12). |
| `PC-17` | `timeout` on requests of both versions; `wait` on the status. | `timeout` follows the version of each request (v2: absent is `0`, at most 10 s; v1: as v1); `wait` exists only on the v2 status and is the same whatever version paid (12). |
| `PC-18` | A v1 simplified-flow request (no `version`, with `method` and `asset`). | v1 transaction details or a v1 error as the README defines (9). |
| `PC-19` | The LUD-06 callback `?amount=` after the payment ended. | The v1 error answer: HTTP 404, v1 body (8.1, 16.5 item 5). |
| `OC-01` | v2-only provider: pay request without `version` (or `version=1`, `version=3`), payment pending, Lightning offered. | HTTP 200, plain LUD-06 pay request without OpenCryptoPay fields (16.4 item 1a). |
| `OC-02` | Same, Lightning not offered. | HTTP 400, LUD-06 body (16.4 item 1b). |
| `OC-03` | Same, no payment pending after the wait. | HTTP 404, LUD-06 body (16.4 item 1c). |
| `OC-04` | Same, unknown pay URL. | HTTP 404, LUD-06 body (16.4 item 1d). |
| `OC-05` | v1 simplified-flow request (no `version`, with `method` and `asset`). | As `OC-01` to `OC-04`; `method` and `asset` are ignored, no details (9, 16.4 item 1). |
| `OC-06` | LUD-06 callback with `amount`. | `pr` for the LUD-06 amount; another amount HTTP 400, LUD-06 body; payment ended HTTP 404, LUD-06 body (16.4 item 2). |
| `OC-07` | v1 callback (no `version`, no `amount`), also with a v2 quote. | HTTP 404, LUD-06 body; no details (16.4 item 3). |
| `OC-08` | v1 proof. | Unknown quote: `QUOTE_EXPIRED`, HTTP 404; v2 quote without `asset`: `INVALID_REQUEST`, HTTP 400, `field` `asset`; nothing broadcast (16.4 item 4). |
| `OC-09` | A v1 OpenCryptoPay wallet scans. | It pays the LUD-06 amount over Lightning as a plain LNURL wallet, or pays nothing; no payment is lost (16.4). |
| `OC-10` | A v2 wallet receives an answer without `version` and without `transferAmounts`. | Not an OpenCryptoPay answer: the wallet pays it as plain LUD-06 over Lightning or pays nothing (6.2). |
| `OC-11` | A LUD-06 Lightning payment and a v2 payment for the same pending payment. | The first booked completes it; the second is handled as `PC-10`: `PROOF_PENDING` while unseen, then `PROOF_REJECTED`, and a refund under 15 (16.4 item 6); payments without a proof: refund (16.5 item 6). |
| `OC-12` | Every request with `version=2`. | Identical to a parallel provider's v2 answers (16.4). |

## 17. Security considerations

### 17.1 Binding quote

The transaction details are an offer the provider is bound to: a payment of exactly `amount` of `asset` on `method`,
made as `uri` or `pr` describes and sent before `expiryDate` (for `hex`: received by the provider before
`expiryDate`), MUST be accepted by the provider for the pending payment unless the payment was already completed by
other funds (also funds paid by another wallet or under the other version, [16.5](#165-parallel-operation)); in that
case the provider answers its proof with `PROOF_PENDING` while it cannot see the payment yet and then with
`PROOF_REJECTED`, and the refund rules apply. A first `hex` submission while another payment for the pending
payment has been seen and is not yet decided (neither booked nor refused) is also refused with `PROOF_REJECTED` and
not broadcast, so nothing is paid (11.3 item 8). The proof of a payment made in time, and every repeat of it, is answered within the proof window
of [11.3](#113-proof-response), up to 15 minutes after `expiryDate`, with `PROOF_PENDING`, 200 or `PROOF_REJECTED`,
never with `QUOTE_EXPIRED`, and with `PROOF_PENDING`, never `PROOF_REJECTED`, while the provider cannot see the
payment yet, also for a double payment (11.3 items 9 and 10). A provider MUST NOT issue details whose amount it cannot
honour, and MUST answer `METHOD_UNAVAILABLE` instead. A wallet that has sent a payment, including a `hex` proof once any
submission was answered 200 or with HTTP 500 or above or got no answer, MUST NOT pay again for the same pending
payment, on any method (11.3).

### 17.2 Expiry

A wallet MUST NOT start a payment after `expiryDate` and SHOULD NOT start one in the last 10 seconds before it on an
on-chain method (every method except `Lightning`, `Spark` and `BinancePay`). Because a repeated callback returns the
same details until they expire (8.2 item 4), the wallet then waits until `expiryDate` has passed before it calls the
callback again for new details, or it fetches the pay request again. A provider SHOULD set `expiryDate` early enough
that a payment sent at `expiryDate` still reaches it in time.

### 17.3 Replay and reuse

- Quote IDs and payment IDs MUST be unguessable (at least 64 bits of randomness), because whoever knows a quote ID can
  send proofs for it.
- A provider that does not store its scan quotes MUST be able to verify that it issued a quote ID (for example with
  a message authentication code in it). A quote ID it cannot verify is unknown: `QUOTE_EXPIRED` (7.2).
- A repeated callback returns the same details (8.2 item 4); a repeated proof returns the recorded result (11.3).
  Both make retries safe.
- A transaction hash, signed transaction, user-operation hash or transfer ID completes at most one payment. On EVM
  methods the unit is the transfer inside the transaction: a transaction that carries transfers to the deposit
  addresses of several quotes (for example an ERC-4337 bundle transaction, 11.2) completes each of those quotes once.
  A provider MUST reject a proof whose transfer it has already assigned to another quote (`PROOF_REJECTED`), except a
  repeat of the same proof for the same quote.
- A scan quote and its details belong to one pending payment. A provider MUST reject them for any other payment
  (`QUOTE_EXPIRED`).
- A quote belongs to one version. A parallel provider MUST NOT accept a v1 quote in a v2 callback or a v2 quote in a
  v1 callback (8.2), and judges every proof under the version of its quote (6.2), so that no request of one version
  can obtain details or complete a payment under the rules of the other.
- Each callback may cost the provider a third-party call. A provider MUST limit callbacks per payment and per client
  and SHOULD answer over the limit with `RATE_LIMITED`. A wallet MUST NOT call the callback speculatively (8.1).

### 17.4 What a wallet MUST verify

Before it asks the payer to confirm, a wallet MUST check that:

1. every URL it uses (`callback`, `proof.url`, `statusUrl`) is HTTPS, and `proof.url` and `statusUrl` have the scheme,
   host and port of `callback`; on the simplified flow, which has no `callback`, they have the scheme, host and port
   of the requested URL (the URL the wallet sent the simplified-flow request to, [4](#4-terms));
2. `method` and `asset` of the details equal the choice it requested, compared without regard to case
   ([1](#1-conventions));
3. the amount encoded in `uri` (at the place [11.2](#112-proof-request) names for its scheme) or in `pr` equals
   `amount`, compared numerically. For `BinancePay`, whose deep link carries no amount, the
   wallet instead checks that `uri` is a Binance Pay deep link it recognises, shows `amount` and `asset` to the payer
   before it opens the link, and tells the payer to compare them with the amount the Binance app shows; the Binance
   app is where that payment is confirmed. A wallet SHOULD recognise the deep-link form v1 documents
   (`bnc://app.binance.com/payment/secpay?tempToken=...`) and MAY recognise other deep-link forms that Binance
   documents for Binance Pay; it MUST NOT open a `uri` it does not recognise as a Binance Pay deep link;
4. the URI is a complete payment URI of the chosen method: for EVM methods an EIP-681 URI with the chain ID of the
   method, and for a token the contract the wallet itself knows for that asset on that chain (the wallet MUST NOT
   trust a contract only because the provider names it);
5. for `Lightning`, the invoice is for the Bitcoin mainnet and not expired (its amount is checked by item 3);
6. `expiryDate` has not passed;
7. its balance covers `amount` plus the network fee at a rate of at least `minFee`.

In addition, a wallet SHOULD check for `Lightning` that the invoice's `description_hash` is the
[description hash of 8.3](#83-response): the SHA-256 hash of the `metadata` string of the pay request (on the
simplified flow: of the `metadata` field of the details), metadata alone, also when payer data was sent. A wallet
that checks it MUST NOT pay an invoice that fails the check. This is a rule of this draft, not of LUD-06 (see 8.3;
Proposal P12, section 19).

It MUST show `amount`, `asset`, `method` and `displayName` (of the pay request, or on the simplified flow of the
details) and get the payer's confirmation before it sends. It MUST NOT compare `amount` with an amount from an
earlier answer: in v2 there is no earlier amount for this choice, and an
immediate amount is binding and equal by rule 8.2 item 5. If a provider breaks that rule, the wallet still shows only
the binding amount for confirmation.

### 17.5 Privacy

The pay request reveals nothing about the payer. Payer data is sent only to the callback, only for listed kinds, and
only in the forms of v1. The status URL reveals only the status of one payment to whoever knows its URL.

## 18. Mapping from version 1 to version 2

### 18.1 Capabilities

| v1 capability | v2 | Reason |
| --- | --- | --- |
| Static QR with `lightning` LNURL (LUD-01) | Kept unchanged. | Printed codes must keep working. |
| Path A (LNURL decoding) and path B (URL tweaking) | Kept. | Path A requests the pay URL, path B the tweaked QR code URL, a different requested URL ([4](#4-terms)) that returns the same answer; `version=2` is appended to either. |
| Pay request fields `id`, `externalId`, `mode`, `tag`, `callback`, `metadata`, `displayName`, `standard`, `possibleStandards`, `displayQr`, `recipient` (all subfields), `route` | Kept with the v1 meaning; `externalId`, `mode`, `displayQr`, `route` and recipient fields except `name` are OPTIONAL. | Implementations already omit them where they have no meaning. |
| `minSendable`, `maxSendable` | Changed: present only with an immediate Lightning amount. | Otherwise they would require a converted amount in the scan, which decision 2 forbids. Plain LNURL wallets never send `version=2` and keep getting them in the v1 answer, or at a v2-only provider in its LUD-06 answer (16.4). |
| `quote {id, expiration, payment}` | Kept; `quote.expiration` now bounds the callback. Details carry their own `quote` and `expiryDate`. | The scan quote carries no amounts; the binding expiry belongs to the binding amount. |
| `requestedAmount {asset, amount}` | Kept; `amount` is a string. | Exact decimal without float rounding. |
| `transferAmounts[]` with amounts | Changed to `methods[]` without amounts (immediate amounts excepted). | Decisions 1 and 2. |
| `transferAmounts[].available` | Kept as `methods[].available`. | Same meaning. |
| `transferAmounts[].minFee` | Moved to the transaction details. | A fee rate can need a node call (third party) and belongs to the chosen method only. |
| Quote expiry and re-fetch | Kept: an expired scan quote means fetching the pay request again. | Same. |
| Payer data (LUD-18, `refund`, `wallet`, `cashback`, value formats, mandatory rules) | Kept unchanged; malformed or missing kinds get code `PAYER_DATA_INVALID` with `field`. | Only the error body is unified. |
| Exceptions: wait with `timeout` (default 10 s, no upper bound) | Changed: default 0 (Proposal P2, section 19), at most 10 s. | The scan answers at once by default; the cap bounds held requests. A wallet that wants to wait says so. |
| Exceptions: HTTP 404 body with link information | Kept, with the unified error fields and code `NO_PENDING_PAYMENT`. | One error body. |
| Step 3 callback with `quote`, `method`, `asset` | Kept, with `version=2`. | Same call, now the only place an amount is obtained. |
| Transaction details `expiryDate`, `uri`, `pr`, `hint` | Kept; `amount`, `quote`, `method`, `asset`, `minFee`, `proof`, `statusUrl`, `version` added, and `displayName` and `metadata` (REQUIRED on the simplified flow, OPTIONAL otherwise); `blockchain` dropped. | The details are now the single source of the binding amount; `blockchain` duplicated `method`. |
| Proof URL derived by replacing `/cb` with `/tx` | Changed to the explicit `proof.url`. | Rewriting URLs is fragile (wallets cut it from `hint`); an explicit URL is unambiguous. |
| Proof parameters `quote`, `method`, `hex`/`tx`/`sender`, `asset` for ICP | Kept; `asset` REQUIRED for all methods; accepted kinds listed per method in `methods[].proofKinds` of the pay request and again in `proof.accepts`; `userOp` added as an OPTIONAL kind for ERC-4337 user-operation hashes on EVM methods, while `tx` stays a transaction hash (Proposal P8, section 19). | Existing wallets already send `asset`; providers differ in `hex`/`tx` support, and a wallet learns before any callback whether it can prove a method. One meaning per kind keeps two implementations interoperable. |
| Lightning invoice description (v1 sets no rule) | Added: `description_hash` is SHA-256 of `metadata` alone (provider MUST); the wallet SHOULD check it (Proposal P12, section 19). | Lets the wallet tie the invoice to what it showed; the current LUD-06 no longer requires it, so the draft states it itself. |
| LUD-06 callback with `amount` (millisatoshi) | Kept outside v2 (no `version`): LUD-06 answers; v1 error answers at a parallel provider, LUD-06 error bodies at a v2-only provider (8.1, 16.4). | Plain LNURL wallets depend on it. |
| Crypto transaction per chain (EVM, Bitcoin, Firo, Monero, Zano, Solana, Tron, Cardano, Spark, ICP, Lightning, BinancePay) | Kept as in v1, with `minFee` from the details. | No reason to change chain handling. |
| `TaprootAsset` | Kept as a name without defined details. | Unchanged from v1. |
| Spark acceptance rules and required proof | Kept. | Unchanged. |
| Spark retry (on error: no second transfer; re-fetch and report the same transfer ID under the new quote) | Changed: a transfer not yet visible gets `PROOF_PENDING` and the same proof is repeated; after `PROOF_REJECTED` or `QUOTE_EXPIRED` the same transfer ID MAY be reported under the quote of new Spark details ([11.4](#114-spark-retries)). | v2 details carry their own quote; the retryable case no longer needs a new quote. |
| ICP approve and direct transfer | Kept. | Unchanged. |
| Lightning: paying the invoice completes the payment | Kept; `proof` is `null`. | Unchanged. |
| BinancePay deep link | Kept; `proof` is `null`. | Unchanged. |
| Simplified flow | Kept, limited to a choice the payer made before the scan, for this payment or as an explicit standing choice in the wallet (Proposal P6, section 19). | Decision 2: no amount without an explicit choice. |
| Refunds | Kept unchanged. | Unchanged. |
| Error bodies (v1 example `statusCode`, `message`, `error`) | Changed, in v2 answers, to one body with `status`, `reason`, `code` added; v1 and LUD-06 answers keep their bodies. | LUD-06 and v2 wallets read it without breaking clients of existing providers. |
| Payment completion check (not specified in v1) | Added: `statusUrl`, RECOMMENDED, not REQUIRED (Proposal P9, section 19). | Wallets today poll the pay URL; a status URL says it directly. |

### 18.2 What replaces the checks of an existing v1 wallet

Existing wallets (a deployed stablecoin wallet was examined) do three checks around the amount. v2 replaces each:

| v1 wallet check | v2 replacement |
| --- | --- |
| Offers a rail only when `transferAmounts` has an entry with that method, that asset and `available` true. | Offers a rail only when `methods` has an entry with that method, `available` true, that asset in `assets`, and a `proofKinds` that is empty or contains a kind the wallet can send. |
| Asks for the details only when its balance covers the amount and the fee. | Without an amount in the scan, the wallet offers every rail it holds the asset for, asks for the details only after the payer's choice, and then checks that the balance covers `amount` plus the fee (8.4 item 6, 17.4 item 7) before it sends. With an immediate amount it MAY check before the callback. |
| Checks before sending that the amount still matches the URI (amount changed). | The amount and the URI arrive in one answer; the wallet checks that the amount encoded in `uri` or `pr` equals `amount` (17.4 item 3; for `BinancePay` the payer compares in the Binance app) and that `expiryDate` has not passed. There is no earlier amount to compare with. |

Other observed wallet behaviour and how v2 keeps it:

| Behaviour | v2 |
| --- | --- |
| 404 on the callback means "quote expired", 400 means "rail unavailable". | Kept by the fixed statuses of `QUOTE_EXPIRED` and `METHOD_UNAVAILABLE`. |
| A proof error status below 500 (4xx) is final; only 5xx is retried. | Kept: `PROOF_PENDING`, `RATE_LIMITED` and `TEMPORARILY_UNAVAILABLE` are 503. |
| 20 s request timeout. | The callback is bounded at 10 s and the proof at 15 s. |
| Proof URL taken from `hint` or by the `cb`→`tx` rewrite. | Replaced by `proof.url`. |
| Settlement by polling the pay URL with `timeout=0`. | Still works; `statusUrl` is the direct way. |
| Pays from an ERC-4337 smart account through a bundler; sends the hash of the bundle transaction as `tx`, and a user-operation hash as `tx` only when it holds no transaction hash. | A bundle transaction hash is a valid `tx` on every provider (11.2). A user-operation hash goes into `userOp` where the provider lists it, never into `tx`; a v2 wallet without that option waits for the transaction hash (Proposal P8, section 19). In v1, which v2 does not change, a provider keeps handling such a wallet as it does today. |

## 19. Proposed resolutions (for discussion)

These points need a decision of the maintainer of the standard. For each, this draft proposes a resolution and
already writes the body text that way; every such rule of the body carries the mark `(Proposal P<n>, section 19)`.
A proposal is not a decision: each can be adopted, changed or dropped, and the marked rules change with it. The three
decisions of [2](#2-why-version-2) are not open here.

**P1. Immediate amounts beyond the asset of the price.**

- Question: may the scan carry an amount for an asset other than the price currency when the provider holds a rate
  locally?
- **Proposal:** No. Immediate amounts stay limited as in [7.3](#73-immediate-amounts): `Lightning`, `Spark` or
  `Bitcoin`, with the asset equal to `requestedAmount.asset`.
- Reason: decision 2; an amount converted with a rate is a quote, not the price, even when the rate is held locally.

**P2. Default of `timeout`.**

- Question: does a v2 provider wait 10 s by default, as v1 does, or answer at once?
- **Proposal:** In v2 an absent, empty or unparseable `timeout` is `0`, and every value is capped at 10 s
  ([7.1](#71-request)); wallets send `timeout` explicitly in any case.
- Reason: the v2 scan answer is meant to be instant, and a wallet that wants to wait says so.

**P3. End of v1 and providers that serve v2 only.**

- Question: whether and when v1 ends, whether a provider must serve v1 next to v2, and whether a provider may stop
  serving v1 answers.
- **Proposal:** v1 has no end date while v2 is a draft; once v2 is adopted, any end of v1 as a version is announced in
  this repository at least 12 months before it takes effect. A v2 provider need not serve v1: it MAY serve v2 only
  ([16.4](#164-providers-that-serve-v2-only)). A provider that serves v1 on a pay URL keeps serving it there until at
  least 12 months after it has announced publicly that it stops ([16.3](#163-migration-path)).
- Reason: printed QR codes and deployed wallets depend on v1 for years, so a pay URL that serves v1 keeps it for a
  long notice; a new provider without v1 wallets to serve gains nothing from building v1, and plain LNURL wallets keep
  paying it over Lightning through the LUD-06 answers of 16.4.

**P4. Third-party assets in v1 answers of a parallel provider.**

- Question: which option of 16.2 does a parallel provider use for assets whose amount needs a third party, and does
  the 100 ms rule bind v1 answers?
- **Proposal:** Option (a), leaving such assets out (or listing the method with `available` false), is RECOMMENDED;
  option (c), the old latency, MAY be used during a transition; option (b), amounts obtained in the background, is NOT
  RECOMMENDED. The 100 ms rule binds v2 answers (MUST) and is RECOMMENDED for v1 answers (SHOULD)
  ([16.2](#162-what-a-parallel-provider-does-for-v1-wallets), [14](#14-timing-rules)).
- Reason: (b) is the closest to the pre-computation that decision 2 rejects for v2, while (a) keeps every wallet working
  and obtains no amount without a choice.

**P5. Callback bound.**

- Question: are 10 s (MUST) and 3 s (SHOULD) the right bounds for obtaining an amount in the callback?
- **Proposal:** Keep 10 s MUST and 3 s SHOULD (1 s without a third party); the wallet waits at least 12 s
  ([14](#14-timing-rules)).
- Reason: third-party quotes take seconds, and 10 s covers them while staying below common client timeouts.

**P6. Stored default in the simplified flow.**

- Question: may a wallet use a stored default method and asset in the simplified flow?
- **Proposal:** A method and asset the payer explicitly set in the wallet as their standing choice counts as a choice;
  a default the wallet picked by itself does not ([9](#9-simplified-flow)).
- Reason: decision 2 requires an explicit choice of the payer, and a standing choice the payer made is one.

**P7. Registry of method and asset names.**

- Question: where are method and asset names registered, and by whom?
- **Proposal:** The table of [1.1](#11-registry-of-method-and-asset-names) in this specification is the registry; new
  names are added by pull request to this repository; a provider MUST NOT use an unregistered method name, or an asset
  name not registered for that method, in `methods`.
- Reason: two names for the same method or asset break interoperability, and the registry starts from the v1 names, so
  nothing changes for names that v1 already uses.

**P8. ERC-4337 user-operation hashes.**

- Question: how does a wallet that pays from a smart account prove a payment for which it may hold only a
  user-operation hash?
- **Proposal:** A separate, OPTIONAL proof kind `userOp` for EVM methods, listed in `proofKinds` and `proof.accepts` by
  providers that resolve it; `tx` stays a transaction hash, and every provider that lists `tx` accepts the hash of a
  bundle transaction by finding the transfer inside it ([11.2](#112-proof-request), [17.3](#173-replay-and-reuse)).
- Reason: one meaning per kind keeps two implementations interoperable; a deployed stablecoin wallet that pays through
  a bundler sends the bundle transaction hash in the normal case, which this keeps payable everywhere, and its rare
  user-operation hash gets a kind that a provider can opt into instead of an ambiguous `tx`. Finding a native-coin
  transfer inside a bundle transaction needs call tracing, because such a transfer is an internal call without a log.

**P9. Status endpoint.**

- Question: is `statusUrl` REQUIRED?
- **Proposal:** RECOMMENDED (SHOULD), not REQUIRED; polling the pay URL with `timeout=0` stays the fallback
  ([12](#12-payment-status)).
- Reason: the fallback already works with every v1 provider, so requiring the URL would block providers for no gain in
  safety.

**P10. Version number and later versions.**

- Question: is a single integer `version` enough, and can a wallet offer several versions?
- **Proposal:** `version` is a single integer; a wallet sends exactly one version; a later version defines its own
  fallback (for example a retry with `version=2`); v2 has no list syntax ([6.1](#61-request-parameter)).
- Reason: one value keeps negotiation simple for providers, and the cost of a later version is at most one retry.

**P11. Location of the final text.**

- Question: when v2 is adopted, does it replace the README or does the README link a versioned specification?
- **Proposal:** Once adopted, this text moves to `spec/v2.md`, this draft file is removed, and the README links it as
  the valid v2 next to v1. The README is not changed while v2 is a draft.
- Reason: v1 stays valid next to v2, so each version needs its own stable text.

**P12. Lightning description hash.**

- Question: keep the draft's own `description_hash` rule, drop it, or follow the earlier LUD-18 preimage?
- **Proposal:** Keep it: the provider MUST issue invoices whose `description_hash` is the SHA-256 hash of `metadata`
  alone, also when payer data was sent, and the wallet SHOULD check it ([8.3](#83-response)). A provider whose
  invoices are minted by another party's LNURL server MUST pass that server's `metadata` through unchanged (8.3).
- Reason: one preimage ties the invoice to what the wallet showed, keeps the wallet check simple, and matches what a
  known v1 implementation already does.

**P13. Answers of a v2-only provider outside v2.**

- Question: what does a provider that serves v2 only answer to a request without `version=2`?
- **Proposal:** Only plain LUD-06 answers, without any OpenCryptoPay field: a LUD-06 pay request with
  `minSendable` equal to `maxSendable` when it offers Lightning for the pending payment, otherwise the LUD-06 error body
  with HTTP 400 (no Lightning) or 404 (no pending payment, unknown link); `timeout` as in 7.1; the LUD-06 callback with
  `amount` and nothing else outside v2; the 100 ms rule as a SHOULD ([16.4](#164-providers-that-serve-v2-only),
  [14](#14-timing-rules)). On the LUD-06 path a wrong `amount` gets HTTP 400 and a request after the payment ended
  HTTP 404, both with the LUD-06 error body; a parallel provider keeps its v1 error answers there (8.1).
- Reason: plain LNURL wallets keep paying over Lightning; a v1 wallet cannot mistake the answer for an OpenCryptoPay
  pay request without amounts and gets no quote under which it could lose funds; the LUD-06 error body is the one
  error form every LNURL wallet reads; the HTTP statuses follow what existing wallets read (404 nothing to pay, 400
  this rail is unavailable).

**P14. Concurrent quotes and payments.**

- Question: what happens when several wallets, of the same or of different versions, hold quotes for one pending
  payment, and when more than one of them pays?
- **Proposal:** Every v2 pay request answer carries its own scan quote; details of different quotes are independent and
  SHOULD differ in deposit address, amount or invoice; the first payment the provider books completes the pending
  payment; every later payment is a double payment whose proof gets `PROOF_PENDING` while the provider cannot see
  it yet and then `PROOF_REJECTED` (v1: an error with HTTP 400),
  whose `hex` transaction is not broadcast, and whose funds are refunded under 15; the status belongs to the payment
  and is always answered in v2 ([7.2](#72-response), [8.3](#83-response), [11.3](#113-proof-response),
  [12](#12-payment-status), [16.5](#165-parallel-operation)).
- Reason: a parallel provider meets both versions on the same payment every day; one result per case lets two
  implementations agree, and refusing the second payment before a `hex` broadcast prevents most double payments
  instead of refunding them.

### Path to adoption

This draft becomes the valid OpenCryptoPay version 2 only by these steps, in this order. None of them is taken by this
draft.

1. **Decision of the maintainer.** The maintainer of the standard decides to adopt the text, and decides each open
   proposal P1 to P14: adopted as written, changed, or dropped. The marks `(Proposal P<n>, section 19)` then go.
2. **Reference test.** The conformance set `spec/v2-conformance.json`, aligned with the adopted text, becomes the
   reference test of v2: a provider conforms to a profile (`v2`, `parallel`, `v2-only`) when it passes every case of
   that profile that its methods and fixtures allow.
3. **Two independent implementations.** At least two independent implementations pass the conformance set: at least
   one parallel provider and at least one v2-only provider, each run by a different party, with the results recorded
   in this repository.
4. **Moves of P11.** The text moves to `spec/v2.md`, this draft file is removed, the conformance set moves with it, and
   the README links the valid v2 next to v1. The change is announced in this repository.

## 20. References

- OpenCryptoPay version 1: [README](../README.md) of this repository.
- [LUD-01](https://github.com/lnurl/luds/blob/luds/01.md): base LNURL encoding.
- [LUD-06](https://github.com/lnurl/luds/blob/luds/06.md): `payRequest` base spec.
- [LUD-16](https://github.com/lnurl/luds/blob/luds/16.md): paying to static internet identifiers (Lightning Address).
- [LUD-18](https://github.com/lnurl/luds/blob/luds/18.md): payer identity in `payRequest` protocol.
- [EIP-681](https://eips.ethereum.org/EIPS/eip-681): URL format for transaction requests.
- [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337): account abstraction using alt mempool (user operations,
  bundlers).
- [BOLT11](https://github.com/lightning/bolts/blob/master/11-payment-encoding.md): invoice protocol for Lightning
  payments.
- [LUD-12](https://github.com/lnurl/luds/blob/luds/12.md): comments in `payRequest`.
- [BCP 14](https://www.rfc-editor.org/info/bcp14): RFC 2119 and RFC 8174.
