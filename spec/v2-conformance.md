# OpenCryptoPay v2 draft — conformance set

`v2-conformance.json` is a machine-readable set of test cases for the OpenCryptoPay v2 draft
(`spec/v2-draft.md`). Like the draft it is not part of the valid standard; it may change with the draft, and every
change is announced in this repository. It is plain JSON so that every implementation can load it without extra
tooling. All values are invented (`pay.example.com`, invented quotes and hashes); the set names no real endpoint,
holds no secret and never requires real money.

This file describes every field, constraint, function, action and hook the set uses.

## Top level

| Field | Meaning |
| --- | --- |
| `version` | Version of the set (semantic versioning). |
| `spec` | The document the set tests: `spec/v2-draft.md`. |
| `specRevision` | The revision date of the draft the set was written against. |
| `description` | One paragraph about the set. |
| `profiles` | The four profiles with their meaning: `v2`, `v1`, `parallel` (v1 and v2 by one provider), `v2-only`. |
| `providerKinds` | Which profiles a provider of each kind runs: v1-only `v1`; parallel `v2`, `v1`, `parallel`; v2-only `v2`, `v2-only`. |
| `errorCodes` | The error codes of section 13.2 with their HTTP status. |
| `registry` | `methods`: the registered method names (1.1); `assets`: per method name, its registered asset names (1.1); `proofKinds`: the proof kinds (11.2). |
| `bodyKinds` | Named body shapes, below. |
| `fixtures` | What a case may need from the test environment, below. |
| `actions` | Steps that are not HTTP requests, below; the value of each entry is its description. |
| `cases` | The test cases. |

### Body kinds

Each entry of `bodyKinds` (`v2-pay-request`, `v2-details`, `v2-error`, `v2-no-pending`, `v2-proof-ok`,
`v2-status`, `v1-pay-request`, `v1-details`, `v1-error`, `v1-no-pending`, `lud06-pay-request`, `lud06-error`,
`lud06-invoice`, `neither-v1-nor-v2`) has the fields below. `neither-v1-nor-v2` is the body of 6.2 that is neither
a v1 nor a v2 body (the answer of a provider that refuses unknown parameters): no JSON object at all, or a JSON
object without `version`, `standard`, `possibleStandards` and `tag`.

| Field | Meaning |
| --- | --- |
| `section` | The section of the draft that defines the shape. |
| `required` | Path to constraint, as in a step (below). |
| `forbidden` | Paths that must be absent. |
| `extends` | Another kind whose rules apply as well (`v2-no-pending` extends `v2-error`). |
| `requiredOneOf` | A list of path lists: the body must contain every path of at least one of the lists (`v1-details`: `uri` or `pr`). |
| `exactFields` | The body must have exactly these top-level fields and no other (`lud06-error`: `status` and `reason`). |
| `allowNonJson` | `true`: a body that is no JSON object also matches the kind; the other rules apply only to a JSON object (`neither-v1-nor-v2`). |

### Fixtures

Each entry of `fixtures` has a `description` and `provides`, the variables the test environment supplies for it
(for example `payUrl`, `evmMethod`, `v1Method`). A case that names a fixture in `needs` is skipped when the
environment does not offer it. The fixtures are:

| Fixture | Short meaning |
| --- | --- |
| `pending-payment` | A pay URL with a pending payment priced in a fiat currency, offering Lightning. |
| `pending-payment-btc-price` | A pay URL with a pending payment priced in BTC. |
| `no-pending-payment` | A known pay URL with nothing pending. |
| `unknown-link` | URLs of the provider's host that name no link or payment, and one that is no OpenCryptoPay link at all. |
| `evm-token`, `evm-native` | An ERC-20 token, or the native coin, offered on an EVM method. |
| `utxo-method` | Bitcoin or Firo offered on chain. |
| `spark`, `binancepay` | Spark BTC, or BinancePay USDT, offered. |
| `payer-data-refund` | The pay request lists `refund` for the chosen method. |
| `unavailable-method`, `unoffered-method` | A method listed with `available` false; a registered method that is not listed. |
| `immediate-amounts` | The BTC-priced pay request carries an immediate Lightning amount. |
| `status-url` | The provider offers `statusUrl`. |
| `onchain-v1` | An on-chain asset the parallel provider lists with an amount in v1 and offers in v2. |
| `onchain-v1-proof-tx` | The v2 pay request lists `tx` among the proof kinds of the `onchain-v1` method. |
| `evm-proof-hex`, `evm-proof-tx`, `evm-proof-userop` | The v2 pay request lists `hex`, `tx` or `userOp` among the proof kinds of the EVM method. |
| `erc4337-testnet` | An ERC-4337 smart account of the test wallet and a bundler on the EVM testnet. |
| `simplified-flow` | The callback URL has the same origin as the pay URL, so the simplified flow of section 9 applies. |
| `v1-only-provider` | The provider under test is a v1-only provider. |
| `provider-fixture` | Test hooks of the provider (below). |
| `testnet-payment` | A funded test wallet on test networks; never real money. |

The fixtures `immediate-amounts` (7.3 MAY), `status-url` (12, RECOMMENDED), `onchain-v1` (an asset a parallel
provider lists with an amount in v1, 16.2), the proof-kind fixtures (11.2 lets the provider choose its proof kinds),
`erc4337-testnet` and `simplified-flow` (section 9 applies only when the callback shares the origin of the pay URL)
exist because the draft allows a provider to lack them; a provider without them skips those cases and still
conforms.

## A case

| Field | Meaning |
| --- | --- |
| `id` | Stable ID, for example `V2-SCAN-001`. IDs are never reused for another meaning. |
| `profiles` | The profiles the case belongs to (at least one). |
| `section` | The section of the draft the case tests. |
| `title` | One line. |
| `strength` | `MUST` (a failure is a conformance failure) or `SHOULD` (a failure is reported as a warning). |
| `needs` | Fixtures the case needs. A runner without one of them skips the case and reports it as skipped. |
| `fixture` | Text that describes the provider test hook or setting the case expects. |
| `providerKinds` | Only for cases that apply to some provider kinds within a profile (for example `v1-only`). |
| `covers` | The cases of the table in section 16.6 (`PC-*`, `OC-*`) that this case tests. |
| `walletExpectation` | What a wallet is expected to do with the answer; informative, the set tests providers. |
| `steps` | Ordered steps, run one after the other; a failed step ends the case. |

## A step

Every step has a `name`. A step is one of:

- **request step**: `request` and `expect`, optionally `expectIf`, `repeat` and `retryOn503`;
- **action step**: `action` (a key of `actions`) and `args`;
- **assert step**: `assert`, a list of relations (below) evaluated on captured values only;
- **derive step**: `derive` with `var` (the variable to set), `fn` (a function, below) and `from` (an operand).

Step-level fields of a request step:

| Field | Meaning |
| --- | --- |
| `request` | The HTTP request, below. |
| `expect` | What the answer must meet, below. |
| `expectIf` | For a step whose `expect.status` allows several values: a list of entries, each with `status` and `body` (as in `expect.body`); the entry whose `status` equals the answer's status applies in addition to `expect`. An entry may add `when`, a relation (below) on captured values, `$sentAt` or `$receivedAt`; it then applies only when that relation holds, so that two entries with the same status can pin one result by time. It stands at step level, next to `expect`. |
| `repeat` | `{"max": n, "intervalMs": t}`: send the request up to `max` times, `intervalMs` (default 0) apart, until `expect` (and `expectIf`) holds; fail if it never holds. `{$iteration}` is the number of the current repetition (1, 2, ...). |
| `retryOn503` | `{"untilMs": t}`: while the answer is HTTP 503 (`PROOF_PENDING` or another), repeat the same request after `retryAfter` (default 1 s), for at most `untilMs` ms from the first submission; then judge the last answer. |

### `request`

| Field | Meaning |
| --- | --- |
| `method` | HTTP method, always `GET` in this draft. |
| `url` | URL template; `{name}` is replaced by a fixture variable or a captured value (`{payUrl}`, `{callback}`, `{proofUrl}`, `{statusUrl}`, `{quote}`, ...). |
| `query` | Query parameters, appended with `?` or `&`. A value that is a JSON object is JSON-encoded and then URL-encoded (`payerdata`; its keys are payer data kinds of section 10, data rather than schema). |
| `rawQuery` | A literal query string, for requests a map cannot express (a repeated parameter). |

### `expect`

| Field | Meaning |
| --- | --- |
| `status` | The HTTP status: a number, `{"oneOf": [...]}` or `{"range": [low, high]}` (`range`: both bounds inclusive). |
| `body` | Body rules: `kind`, `required`, `forbidden`, `errorCode`, `equals`. |
| `kind` | (in `body`) A key of `bodyKinds`: all its rules apply. |
| `required` | (in `body`) Path to constraint (below). The field must be present and meet the constraint, unless the constraint has `"optional": true`. |
| `forbidden` | (in `body`) Paths that must be absent. |
| `errorCode` | (in `body`) The v2 error code; implies the `v2-error` kind with `code` equal to it and `statusCode` equal to the HTTP status. |
| `equals` | (in `body`) Relations (below) between this answer, earlier steps and captured values. |
| `timing` | Bounds: `maxServerMs`, `maxMs`, `minMs`, `shouldMaxMs`, `strength`. |
| `maxServerMs` | (in `timing`) Bound measured at the provider's own server (section 14). A runner that cannot measure server time (no `Server-Timing` header, not run next to the server) reports the client time and marks the check as not measured. |
| `maxMs`, `minMs` | (in `timing`) Bounds of the round trip measured by the runner. |
| `shouldMaxMs` | (in `timing`) A SHOULD bound, reported as a warning. |
| `strength` | (in `timing`) `SHOULD` when the timing of an otherwise MUST step is only RECOMMENDED. |
| `capture` | Variable name to path of the answer; special paths: `$status` (the HTTP status), `$receivedAt` (the time the runner received the answer) and `$sentAt` (the time the runner sent the request). |

## Paths

Dot paths into the JSON body: `quote.id`; `methods[*].method` (every element); `methods[method=Lightning]` (the
elements whose field equals the value); `methods[method!=Lightning&method!=Spark]` (the elements matching every
condition). A required path with `[*]` must hold for every element; a forbidden path must match nothing. A
condition value may be a variable: `methods[method={evmMethod}]` selects the element of the method the fixture
names; the runner substitutes `{name}` before it reads the path.

## Constraints

| Constraint | Meaning |
| --- | --- |
| `type` | One of `string`, `number`, `integer`, `boolean`, `array`, `object`, `null`, `amount` (a v2 amount of section 1), `timestamp` (ISO 8601 UTC with milliseconds and `Z`), `https-url`; or a list of these. |
| `equals` | Equal to a literal, or to `$status` (the HTTP status of the answer) or `$reasonPhrase` (its HTTP reason phrase). |
| `equalsPath` | Equal to another field of the same body. |
| `oneOf` | One of the listed values. |
| `pattern` | Matches the regular expression, after variable substitution. |
| `ignoreCase` | With `pattern`: `true` matches regardless of letter case (an EVM address may come with or without its mixed-case checksum). |
| `contains` | An array that contains the value. |
| `subsetOf` | An array whose elements are all in the list. |
| `minItems`, `maxItems` | Array length bounds. |
| `registeredAssets` | `true` on a `methods[*]` element: its `method` is in `registry.methods` and every `assets[*].asset` is in `registry.assets` of that method, compared without regard to case (1.1). |
| `sameOrigin` | A URL with the same scheme, host and port as the URL in the variable. |
| `notBefore` | A timestamp not earlier than `var` plus `offsetMs`; `var` is a captured variable, `$sentAt` (the time the runner sent the current request) or `$receivedAt` (the time it received the current answer). Bounds of the draft that run from the moment the provider answers use `$sentAt`, which is never later than that moment, so network time never counts against the provider. |
| `optional` | The constraint applies only when the field is present. |

## Relations

A relation is an object with `left` and `right` (two operands) and `compare`, optionally with `strength` `SHOULD`
(a failed relation is then a warning, not a failure). `compare` is one of `exact`, `numeric` (decimal comparison,
section 1), `set` (same elements, order ignored), `notEqual`, `after`, `notAfter` (timestamps).

An operand has one of `path` (a path of the current answer, or with `step` of the earlier step of that name), `var`
(a captured variable) or `value` (a literal), optionally with `fn` and its `args` (`decimals` for `uriAmount`):

| `fn` | Result |
| --- | --- |
| `uriAmount` | The amount of a payment URI at the place and in the unit the table "Amount in the URI" of 11.2 names, in units of the asset. For EIP-681, `args.decimals` converts `uint256` (smallest token unit) or `value` (wei, decimals 18) into units of the asset. EIP-681 allows a number with an exponent (`value=2.014e18`, also `2014e15`): the runner reads mantissa and exponent as an exact decimal (`2.014e18` = 2014000000000000000), requires the result to be a whole number of smallest units, and then divides by 10 to the power of `args.decimals`. |
| `bolt11Amount`, `bolt11AmountMsat` | The amount of a BOLT11 invoice in BTC or in millisatoshi. |
| `bolt11DescriptionHash` | The `description_hash` of a BOLT11 invoice, lower-case hex. |
| `bolt11Expiry` | The expiry time of a BOLT11 invoice (timestamp plus expiry), as a timestamp. |
| `sha256` | SHA-256 (lower-case hex) of the UTF-8 bytes of a string. |
| `btcToMsat` | A BTC amount in millisatoshi. |
| `forgeQuote` | A quote ID the provider never issued, shaped like a real one: the part after the last `.` (without a `.`, the last half) is replaced by random characters of the same length and alphabet; used by derive steps (7.2, 17.3). |
| `v1ProofUrl` | The v1 proof URL derived from a v1 callback URL as the README defines (`/cb` replaced by `/tx`); used by derive steps. |

## Variables

`{name}` in a URL, a query value, an argument, a pattern or a path condition is replaced by a fixture variable, a
value captured earlier, a derived value or a value an action captured; a literal around it stays
(`com.example.w{$iteration}`). Every variable a case uses is set before the step that uses it.
`$status`, `$reasonPhrase`, `$sentAt`, `$receivedAt` and `$iteration` are set by the runner as described above.

## Actions

The entries of `actions` describe each action; their arguments (`args`) are:

| Action | Arguments |
| --- | --- |
| `wait` | `ms`. |
| `waitUntil` | `var` (a captured timestamp), `offsetMs`. |
| `fixture` | `hook` (below), the hook's own arguments, and optionally `capture` (the variable for the value the hook returns). |
| `payInvoice` | `pr`. |
| `signTransaction` | `uri`, optionally `amountDelta` (smallest units added to the amount, for a wrong payment); captures `hex` and `txHash`. |
| `broadcast` | `hex`; captures `txHash`. |
| `payUri` | `uri`, optionally `via` (`erc4337-bundler`: pay as an ERC-4337 user operation through a bundler; also captures `userOpHash` and `bundleTxHash`) and `capture` (the variable for the proof value instead of `proofValue`). |
| `assertNotBroadcast` | `txHash`, `ms`, optionally `ifFirstStatus` (`{step, status}`: check only when the first submission of that step got that status). |
| `assertRefund` | `proofValue`. |

### Provider hooks (`fixture` action, fixture `provider-fixture`)

| `hook` | Effect and arguments |
| --- | --- |
| `third-party-stall` | The swap or price source of `method` and `asset` answers no request within 15 s. |
| `payer-data-mandatory` | The link lists the kind `payerDataKind` with `mandatory` true. |
| `cancel-payment` | The register cancels the pending payment. |
| `end-payment-in` | The pending payment ends in `ms` milliseconds. |
| `callback-limit` | Lowers the callback limit per payment to `perPayment`. |
| `maintenance` | The provider serves no callback for now. |
| `internal-fault` | The next callback fails unexpectedly. |
| `create-payment` | The register creates a new pending payment at the same pay URL. |
| `spark-transfer` | Sends a Spark regtest transfer to the address of the details, the amount changed by `amountDelta` satoshi; returns the transfer ID. |
| `callback-other-origin` | The callback URL gets another host than the pay URL. |
| `payment-without-lightning` | The pending payment offers no Lightning. |
| `payment-settling` | A payment for the pending payment is seen by the provider and not yet decided (booked or refused), for as long as the case runs. |
| `hold-visibility` | From now on the provider does not see new transactions and transfers of `method`, as if its node had not received them yet (for example by pausing the node's peer connections in the test network), until `release-visibility`. Lets a case send a proof for a payment the provider cannot see yet. |
| `release-visibility` | Ends `hold-visibility` for `method`; the provider then sees the held transactions as its node receives them. |
| `refund-report` | Reports how received funds were handled (booked for the payment or refunded); read by `assertRefund`. |

## Running the set

1. Pick the provider kind; `providerKinds` gives the profiles to run.
2. Provide the fixtures your test environment offers: the variables of each fixture in `fixtures`, test hooks for
   `provider-fixture`, a funded test wallet on test networks for `testnet-payment`. Skip every case whose `needs` you
   cannot provide, and report it as skipped, not as passed.
3. Run every case of the chosen profiles whose `providerKinds` is absent or names your kind, step by step.
4. Report per case: passed, failed (with the step and the rule), warning (`SHOULD`), or skipped (with the missing
   fixture).

A provider conforms to a profile when no `MUST` case of it fails. The path to adoption in section 19 of the draft
names this set as the reference test.

## Checks of the set itself

Before a change of the set is merged, check that the JSON parses, that every `id` is unique, that every `section`
exists in the draft, that every `errorCode` exists in 13.2 with the same HTTP status, that every case has at least one
profile, that every case of the table in 16.6 is named in `covers` of at least one case, that every field name,
function, comparison, action, hook and type the JSON uses is described in this file, that every hook a case names
is in the hooks table, that every variable a step uses is set by a fixture of the case's `needs`, an earlier capture,
derive step or action, or the runner, and that no paragraph of this file follows a table without a blank line.
Every `MUST` check rests on a MUST rule of the draft; a check that rests on SHOULD, MAY or OPTIONAL has strength
`SHOULD` or needs a fixture.
