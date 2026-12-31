# OpenCryptoPay v2 draft — conformance set

`v2-conformance.json` is a machine-readable set of test cases for the OpenCryptoPay v2 draft
(`spec/v2-draft.md`). Like the draft it is not part of the valid standard; it may change with the draft, and every
change is announced in this repository. It is plain JSON so that every implementation can load it without extra
tooling. All values are invented (`pay.example.com`, invented quotes and hashes); the set names no real endpoint,
holds no secret and never requires real money.

## Top level

| Field | Meaning |
| --- | --- |
| `version` | Version of the set (semantic versioning). |
| `spec` | The document the set tests: `spec/v2-draft.md`. |
| `specRevision` | The revision date of the draft the set was written against. |
| `profiles` | The four profiles with their meaning: `v2`, `v1`, `parallel` (v1 and v2 by one provider), `v2-only`. |
| `providerKinds` | Which profiles a provider of each kind runs: v1-only `v1`; parallel `v2`, `v1`, `parallel`; v2-only `v2`, `v2-only`. |
| `errorCodes` | The error codes of section 13.2 with their HTTP status. |
| `registry` | The registered method names (1.1) and proof kinds (11.2). |
| `bodyKinds` | Named body shapes (`v2-pay-request`, `v2-details`, `v2-error`, `v1-pay-request`, `lud06-pay-request`, `lud06-error`, ...), each with `required` and `forbidden` fields and the section that defines it. |
| `fixtures` | What a case may need from the test environment, with the variables each fixture provides. |
| `actions` | Steps that are not HTTP requests (pay an invoice, sign a transaction, drive a provider test hook, wait). |
| `cases` | The test cases. |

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

A step is one of:

- **request step**: `name`, `request`, `expect`, optionally `repeat` or `retryOn503`;
- **action step**: `name`, `action` (a key of `actions`), `args`;
- **assert step**: `name`, `assert` (a list of relations, below), evaluated on captured values only;
- **derive step**: `name`, `derive` with `var`, `fn` and `from`: computes a variable (for example `v1ProofUrl`, the v1
  proof URL from the v1 callback, `/cb` replaced by `/tx`).

`request`:

| Field | Meaning |
| --- | --- |
| `method` | HTTP method, always `GET` in this draft. |
| `url` | URL template; `{name}` is replaced by a fixture variable or a captured value (`{payUrl}`, `{callback}`, `{proofUrl}`, `{statusUrl}`, `{quote}`, ...). |
| `query` | Query parameters, appended with `?` or `&`. A value that is a JSON object is JSON-encoded and then URL-encoded (`payerdata`). |
| `rawQuery` | A literal query string, for requests a map cannot express (a repeated parameter). |

`{$iteration}` is the number of the current repetition of a step with `repeat`.

`expect`:

| Field | Meaning |
| --- | --- |
| `status` | The HTTP status: a number, `{"oneOf": [...]}` or `{"range": [low, high]}`. |
| `body.kind` | A key of `bodyKinds`: all its `required` and `forbidden` rules apply (and those of the kind it `extends`). |
| `body.required` | Path to constraint (below). The field must be present and meet the constraint, unless the constraint has `"optional": true` (then it applies only when present). |
| `body.forbidden` | Paths that must be absent. |
| `body.errorCode` | The v2 error code; implies the `v2-error` kind with `code` equal to it and `statusCode` equal to the HTTP status. |
| `body.equals` | Relations (below) between this answer, earlier steps and captured values. |
| `timing.maxServerMs` | Bound measured at the provider's own server (section 14). A runner that cannot measure server time (no `Server-Timing` header, not run next to the server) reports the client time and marks the check as not measured. |
| `timing.maxMs`, `timing.minMs` | Bounds of the round trip measured by the runner. |
| `timing.shouldMaxMs` | A SHOULD bound, reported as a warning. |
| `timing.strength` | `SHOULD` when the timing of an otherwise MUST step is only RECOMMENDED. |
| `capture` | Variable name to path; special paths: `$status`, `$receivedAt` (the time the runner received the answer). |
| `expectIf` | For a step whose `status` allows several values: one `{status, body}` expectation per status. |

`repeat` `{"max": n}` sends the request up to n times until `expect` holds. `retryOn503` `{"untilMs": t}` repeats
the same request after `retryAfter` while the answer is `PROOF_PENDING` or another 503, for at most t ms.

### Paths

Dot paths into the JSON body: `quote.id`; `methods[*].method` (every element); `methods[method=Lightning]` (the
elements whose field equals the value); `methods[method!=Lightning&method!=Spark]` (the elements matching every
condition). A required path with `[*]` must hold for every element; a forbidden path must match nothing.

### Constraints

`type` (`string`, `number`, `integer`, `boolean`, `array`, `object`, `null`, a list of these, `amount` = a v2 amount
of section 1, `timestamp` = ISO 8601 UTC with milliseconds and `Z`, `https-url`), `equals` (a literal, or `$status`,
`$reasonPhrase`), `equalsPath` (equal to another field of the same body), `oneOf`, `pattern` (regular expression after
variable substitution), `contains`, `subsetOf`, `minItems`, `maxItems`, `sameOrigin` (same scheme, host and port as the
URL in the variable), `notBefore` (`{"var", "offsetMs"}`, for timestamps), `optional`.

### Relations

`{"left": operand, "right": operand, "compare": c}` with `c` one of `exact`, `numeric` (decimal comparison, section
1), `set` (same elements, order ignored), `notEqual`, `after`, `notAfter` (timestamps). An operand is
`{"path": ..., "step": ...}` (a path of the current answer, or of an earlier step), `{"var": ...}` or
`{"value": ...}`, optionally with `fn`:

| `fn` | Result |
| --- | --- |
| `uriAmount` | The amount of a payment URI at the place and in the unit the table "Amount in the URI" of 11.2 names; `args.decimals` converts EIP-681 `uint256` or `value` into units of the asset. |
| `bolt11Amount`, `bolt11AmountMsat` | The amount of a BOLT11 invoice in BTC or millisatoshi. |
| `bolt11DescriptionHash`, `bolt11Expiry` | The `description_hash` (hex) and the expiry time of a BOLT11 invoice. |
| `sha256` | SHA-256 (hex) of the UTF-8 bytes of a string. |
| `btcToMsat` | A BTC amount in millisatoshi. |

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
profile, and that every case of the table in 16.6 is named in `covers` of at least one case.
