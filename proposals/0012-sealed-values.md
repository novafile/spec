# NOVA Proposal 0012: Sealed values

| | |
| --- | --- |
| Status | Draft proposal for discussion. Not normative until merged into SPEC.md. |
| Targets | §2 (reserved `@` tags), §4 (the `@sealed` literal and the `@seal` directive), §5.4 (the `SEAL` frame flag), §6.3 and §6.4 (resolution of sealed values), §11.1 (`$sealed` and `$seal` in JSON), §12 (security), §13.1 (NOVA language 0.2), Appendix E (lints), proposal 0009 (0009.3, 0009.10), conformance suite (`sealed/`, `schema/sealed`, `text/`) |
| New kinds / tags / directives | none in the value model. A literal `@sealed("…")`, the one `@` tag allowed in stored data; a header directive `@seal` |
| Date | 2026-12-17 |
| Reference implementation | nova `novafile-seal` (key-level core, `age` provider), `novafile-schema` (`Schema::classify_stable`, sealed resolution), `novafile-text`, `novafile-value` and the binary codec (`@sealed`), `nvf seal`/`unseal`/`edit`/`secret set`, sealing in `nvf patch`, unsealing for `--reveal`, `novafile-serde` and `novafile-facet` (`from_str_with_schema_unseal`, feature `seal`), `novafile-wasm` (`sealWithKey`, `unsealWithKey`, `ageWrap`, `ageUnwrap`, `stanzas`, `merge`, `validatePartial`), JSON export, lint `classified-in-clear`, `nvf keygen`, `novafile-lsp` (the requests of 0012.7.1, hover), the VS Code extension, write-only values (`nvf secret set --write-only`), `@seal` lines in frames and JSON, the NOVA 0.2 gate, lints `sealed-key-mismatch` and `sealed-write-only` |

---

## 0012.0 Summary

Proposal 0009 redacts classified values in everything NOVA tools print. Agents do not only use NOVA tools. They `grep` the repository and `cat` files, and both put every secret into the model's context, whatever the schema says. 0009.3 states the gap itself: redaction "does not stop `cat file.nova`".

This proposal closes it by **sealing**: the schema decides what is classified, and sealing stores each `@secret` value **encrypted in place**. The file then holds no secret in clear, so `grep`, `cat`, commits, backups and pastes see only ciphertext. Applications get the typed clear values back in one call.

```
@schema acme.example/ops@1.0.0
@seal age YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBw… age1jysc4hy9723wlcccnq4ytk4snh98kd6jcytf6cag29magmuj2q8sk3qrys
@seal aws-kms AQICAHh4… arn:aws:kms:eu-central-1:111122223333:key/1234

services:
  - id: api
    db_url: @sealed("AbfD8gxONGitA69Y9AHDPy5zZ2rPTPBxSlnGBDVl4oKRCRgwPW0gpGxx…")
    pin: @sealed("AXLEnq4huQ+TvVFxXzRB29JwCd8DRTxAaB8YSpfQdlD76crbZf0X")
    replicas: 3
```

| Facet | Recommendation |
| --- | --- |
| What is sealed | Exactly the values the schema classifies: every `@secret` value, `@personal` ones on request. Classified containers are sealed whole. Sealing an unclassified value is invalid |
| Where | In place, in the document. Comments, layout and unclassified values stay readable and diffable |
| Encryption | Envelope encryption as in sops: one random 256-bit data key per document, XChaCha20-Poly1305 per value |
| Plaintext | The canonical binary encoding (§5.2) of the clear value, so its kind survives: a sealed `u16` unseals to an `int` |
| Binding | The associated data names the schema and the value's **stable path**, so a ciphertext cannot be moved to another field, or to a document of another schema or data key |
| Key distribution | `@seal <kind> <wrapped key> [<label>]` header lines, one per recipient. `age` is the built-in kind; KMS, vaults and password managers plug in as other kinds |
| Typing | A sealed value satisfies its classified type during validation; unsealing checks the clear value against the type |
| Applications | Key-level core without I/O: read the `@seal` lines, unwrap the key (with age, a KMS call, anything), unseal. One-call loaders for serde and facet, the same calls in WebAssembly |
| Cleartext never touches the folder | `nvf secret set` reads stdin, `nvf edit` uses a private temporary file outside the project, `nvf unseal` never writes in place, `nvf patch` seals what it writes |
| Overlays | A clear secrets layer outside the repository, merged with 0010's `Value::merge`, remains the alternative for secrets that must not be in the repository even encrypted |

## 0012.1 Motivation

- **Redaction is a property of reading through NOVA tools.** A coding agent with a shell reads files directly. Its first move on an unfamiliar repository is a recursive search, and a search for `postgres` or `token` prints every match in clear. Tier 1 of 0009 cannot prevent that, because the value is in the file.
- **Separate secret files move the problem.** A `secrets.nova` next to the configuration is found by the same search. A file outside the repository works, but then every deployment needs a second distribution channel, and the schema no longer describes one document.
- **The schema already knows.** 0009 made classification a schema property with defined paths, inheritance and forbidden positions. Sealing reuses exactly that, so nothing new has to be marked and nothing can be sealed by accident.
- **Typing must survive.** A string-only scheme (`ENC[…]` in sops) turns every secret into a string. Ports, PINs, durations and whole credential records are classified too, and applications want them back with their types.

## 0012.2 Prior art

| System | Mechanism | Lesson |
| --- | --- | --- |
| Mozilla sops ○ | Values encrypted in place in YAML/JSON/ENV, a data key wrapped per recipient (age, PGP, KMS) in a `sops:` metadata block, the path bound into the associated data, a MAC over all values | The model this proposal follows. The metadata lives in the data, which NOVA avoids with a directive; the MAC is left open (0012.11) |
| age ○ | Small file format, X25519 and SSH recipients, stanzas, plugins for hardware keys | Recipients and identities as files outside the repository; stanza-shaped key wrapping |
| git-crypt, transcrypt ○ | Whole files encrypted by a git filter | Too coarse: the file stops being diffable and readable, so people decrypt it locally, and then grep finds it |
| Kubernetes Sealed Secrets ○ | Values sealed to a cluster's public key, opened only in the cluster | Write-only sealing is useful (suite 3, 0012.4.4) |
| Rails encrypted credentials, dotenvx ○ | One key file outside the repository, encrypted values in it | The key file is the only secret to distribute; its location must not be inside the project |
| Ansible Vault ○ | Inline `!vault` tagged values | Inline tags work, but without a schema every writer decides what is secret |
| Terraform `sensitive` ○ | Redacted output, clear state | The gap 0009 inherited: redaction is not storage protection |

Entries marked ○ are from background knowledge and were not re-read for this draft, as in 0003 and 0009.

## 0012.3 Threat model

Sealing adds a third tier to 0009.3.

- **Tier 0: storage.** Anyone or anything that reads the file without a key: `grep`, `cat`, an indexer, a backup, a pasted snippet, a fine-tuning crawl of a public repository. Sealing protects confidentiality here, and against moving a ciphertext to another place. It does not hide **that** a value is set, which field it is in, or the approximate length of the clear value.
- **Tier 1 and 2** as in 0009. A process that holds an identity can unseal. In agent mode (`--agent`, or a detected coding agent), tools MUST NOT use the user's own identity file: only an identity the host configured for the agent (`NOVA_IDENTITY` in the reference implementation). The identity's location is user or host configuration, never a request parameter, never a file inside the project and never a catalog entry. When agent mode is turned off while a coding agent is detected, tools SHOULD ask the user on the terminal (not on standard input) before they read the user's own identity, and refuse without a terminal. This rule prevents accidents. It is not a boundary against an agent that runs as the user and wants the key: such an agent can read the user's files and set the environment of the tools it runs. Keys that agents must not reach belong in an encrypted identity, a keyring or hardware, not in a plain file of that user.
- **Writers without a key.** Sealing gives confidentiality, not authenticity of who sealed. Anyone who can write the file can replace a sealed value with a clear one, or replace the `@seal` lines with a data key wrapped for the old recipients **and** for themselves, and then read every value sealed into the file later; nothing in the file can tell. Tools therefore:
- **References.** Such a writer can also replace a sealed value with an `@file` or `@env` reference (proposal 0013), which readers do not refuse. 0013.7 describes what that reaches and how to bound it.
  - MUST refuse, when reading a sealed document, a clear value where sealing would seal one (`@secret`, and `@personal` where the document seals it), rather than pass it on as the secret; tools that seal the result again (an editor of the clear document) may accept it;
  - SHOULD remember each document's **key id** outside the project, trust on first use, and refuse to seal new values under another data key until the user accepts it (`nvf secret trust`); a read under a changed key warns;
  - MUST NOT wrap a new data key, or a write-only value key (0012.4.4), for recipients taken from `@seal` labels without the user naming them or confirming them (0012.4.3), and SHOULD refuse when the label of the line the user's own identity opens names another recipient: someone edited the header.

  The key id is `k:` and the first 12 bytes of SHA-256(`"nova-data-key-id/1" %x00` ‖ data key), in unpadded base64url. It names the key and reveals nothing about it.

Out of scope: protecting values from a process that holds the key, rollback of a sealed value to an older ciphertext of the same place, and removal of one (0012.12), and key management beyond wrapping.

## 0012.4 Format

### 0012.4.1 The literal

`@sealed("BASE64")` is a typed literal whose argument is standard base64 (RFC 4648 §4, with padding). Its value is a variant with the tag `@sealed` and a `bytes` payload. It is the one `@` tag (§2) that may appear in stored data:

- Text parsers accept `@sealed("…")` and reject an invalid base64 argument. `!"@sealed"(…)` is still rejected: only the literal writes the tag.
- Binary decoders accept a variant with tag `@sealed` only when its payload is `bytes`. A unit `@sealed`, or one with another payload, is rejected as before.
- JSON and binary frames carry sealed values and `@seal` lines (0012.4.5), so a sealed document survives conversion.

### 0012.4.2 The payload

```
payload   = suite suite-data
suite     = 1 byte                        ; the cipher suite, registered below
plaintext = canonical binary encoding of the clear value (§5.2)
padded    = plaintext %x80 *%x00          ; the fewest zero bytes that make its length a multiple of 32
aad(n)    = "nova-sealed/" n %x00 schema-name %x00 stable-path     ; n is the suite number in decimal
key-id    = the first 12 bytes of SHA-256("nova-data-key-id/1" %x00 data-key)

; suite 2: XChaCha20-Poly1305 under the data key, with its id and padding (written by default)
suite-data = key-id nonce ciphertext
nonce      = 24 random bytes
ciphertext = XChaCha20-Poly1305(key = data key, nonce, padded, aad("2"))   ; includes the 16-byte tag

; suite 3: written without the data key, for the document's age recipients (0012.4.4)
suite-data = count 1*255(length age-file) nonce ciphertext   ; count age files
count      = 1 byte, 1 to 255
length     = u32 big-endian, the length of the age-file after it
age-file   = an age file (binary format) for one recipient, whose plaintext is the value key: 32 random bytes
ciphertext = XChaCha20-Poly1305(key = value key, nonce, padded, aad("3"))

; suite 1: XChaCha20-Poly1305 without key id or padding (written by nova 0.8.4; read only)
suite-data = nonce ciphertext
ciphertext = XChaCha20-Poly1305(key = data key, nonce, plaintext, aad("1"))
```

- **Cipher suites.** The first byte names how the value is encrypted, so a document can say which mechanism was used and a new one can be added without guessing:

  | Suite | Value encryption | Data key |
  | --- | --- | --- |
  | `%x00` | reserved, never valid | |
  | `%x01` | XChaCha20-Poly1305, 24-byte random nonce, unpadded. Read, never written | 32 bytes |
  | `%x02` | XChaCha20-Poly1305 with the data key's id and padding | 32 bytes |
  | `%x03` | XChaCha20-Poly1305 under a value key wrapped for the age recipients (write-only, 0012.4.4) | none |
  | `%x04`–`%x7F` | reserved for this specification | |
  | `%x80`–`%xFF` | private use, between parties that agree on it | |

  Readers MUST reject a suite they do not implement and SHOULD name its number in the error. Writers write suite 2, and suite 3 only when they do not hold the data key. A reseal keeps the ciphertext of unchanged values in suites 1 and 2 and never keeps a suite 3 ciphertext; a writer that holds the data key SHOULD replace every suite 3 value it can open with a suite 2 one. Suite 3 has one age file per recipient because age does not mix post-quantum and X25519 recipients in one file; a reader tries its identities on each. Every suite takes the same plaintext and an `aad` with its own number, so the place binding and the typing are the same for all of them and one suite's ciphertext never opens as another's. The suite is not a parameter of the data key: wrapping (0012.4.3) is the same for every suite.
- **Padding.** Suites 2 and 3 pad the plaintext to a multiple of 32 bytes (ISO/IEC 7816-4: one `%x80`, then zeros), so a ciphertext tells the length of its clear value only to within 32 bytes: every PIN and short password looks alike. A reader MUST reject a padded plaintext that does not end in `%x80` followed by fewer than 32 zero bytes. Values longer than 32 bytes still reveal their length roughly; a secret whose length matters pads itself.
- **Key id.** A suite 2 payload names the data key it was sealed under. A reader that holds the key compares the id before decrypting and reports a mismatch as such ("sealed under another data key", with both ids), instead of a generic decryption failure. A tool without the key still sees when a document's values were sealed under more than one key, which happens when a branch that rotated the key is merged with one that sealed a new value (lint `sealed-key-mismatch`, 0012.7). The id is the one tools already show and pin (0012.7.1); it identifies the key, not its owner, and documents that share a key can be linked by it.
- `schema-name` is the schema's name without its version (`acme.example/ops`), empty for an anonymous schema. Without the version, a schema release does not invalidate ciphertexts. With the name, a ciphertext cannot be copied into a document of another schema. Two documents of one schema under one data key (a copy, such as staging cloned from production) share their associated data, so ciphertexts can move between them; the name is empty for every anonymous schema.
- `stable-path` is the path text (§7.1) of the value where record fields are named, map entries are named by their key, and **list and set elements are named by their `@key`**: `[id=api]` if the element's type has exactly one `@key` field and the element holds it, `[*]` otherwise. A path through a keyed list survives inserts, removals and reorders; one through an unkeyed list survives them too, at the price that ciphertexts can be swapped between its elements. Classified key fields are forbidden (0009.4), so a stable path never contains a classified value.
- **Limits of stable paths.** Changing an element's `@key` value (renaming `id: api` to `id: gateway`) changes the stable path of everything sealed inside it: those values no longer decrypt and must be sealed again from their clear values. Tools that rename keys SHOULD unseal and reseal the element; the reference implementation does not yet, and reports the failure at the next unseal. A schema change from one list form to another (unkeyed to keyed) changes stable paths too.
- Nonces are random, so the same clear value seals differently every time. Equal secrets are not visible as equal ciphertexts, and the revision of a sealed document is no oracle for low-entropy secrets (0009.6.5).

### 0012.4.3 The `@seal` directive

```
@seal <kind>[(<name>=<value>{,<name>=<value>})] <body> [<label>]
```

- `kind` names the mechanism that wraps the data key: lowercase letters, digits and `-` (`age`, `psk`, `argon2id`, `aws-kms`, `vault-transit`, …).
- **Parameters** say how, where the mechanism has settings that are not secret: a key id, a KDF's cost and salt, a KMS region. Names are lowercase letters, digits, `-` and `_`; a name appears once; values contain no whitespace, `,`, `(` or `)` (base64 and hex are fine). The written form has no spaces (`argon2id(m=65536,t=3,p=4,salt=…)`); readers accept spaces after commas. A mechanism defines its parameters, and a reader MUST reject a stanza with parameters its mechanism does not define rather than ignore them.
- **Binding.** The *mechanism* is `kind`, with the parameters exactly as written, in order. Mechanisms defined here use it as associated data when wrapping the key, so a changed parameter (a lowered cost, another key id) makes unwrapping fail instead of silently weakening it. Mechanisms defined elsewhere SHOULD do the same.
- `body` is the wrapped data key in base64. Its format belongs to the mechanism.
- `label` is the rest of the line: who the key is wrapped for (an `age1…` recipient, a key ARN). It is for people, never for unwrapping, and not to be trusted for re-wrapping: anyone who can write the file can edit it.
- Mechanisms defined here:

  | Mechanism | Parameters | Body |
  | --- | --- | --- |
  | `age` | none (age files carry their own) | an age file (binary format) whose plaintext is the data key, encrypted to one or more age recipients (post-quantum ML-KEM-768 + X25519 `age1pq1…`, X25519 `age1…`, SSH, scrypt passphrase, plugins) |
  | `psk(id=…)` | `id`: names the pre-shared 256-bit key, so a reader with several picks the right one | `nonce(24) ‖ XChaCha20-Poly1305(psk, nonce, data key, "nova-seal-psk/1" %x00 mechanism)` |
  | `argon2id(m=…,t=…,p=…,salt=…)` | `m`: memory in KiB (19456 to 262144), `t`: iterations (2 to 8), `p`: lanes (1 to 8), `salt`: base64 of 16 to 64 random bytes | `nonce(24) ‖ XChaCha20-Poly1305(Argon2id(passphrase, salt, m, t, p, 32 bytes), nonce, data key, "nova-seal-argon2id/1" %x00 mechanism)` |

  Readers MUST reject `argon2id` parameters below the minimums, so a header cannot downgrade the cost. A passphrase stanza needs no key file; a `psk` stanza suits machines that hold one shared secret (CI, deploy targets).
- A document has zero or more `@seal` lines, after `@nova` and `@schema`. Each holds the same data key. A reader tries each line it has a provider for and skips unknown kinds; one that unwraps is enough. A line that fails (malformed, another key, a wrong passphrase) does not stop the reader from trying the others; its error is reported only if none unwraps. A reader tries at most two `argon2id` lines per document.
- `@seal` lines are directives, not part of the value: adding or removing a recipient does not change the revision. Re-encrypting under a new data key (rotation) changes every sealed value and therefore the revision.

### 0012.4.4 Write-only values

Agents and CI often need to replace one secret without being able to read the others. A writer without the data key seals the value in **suite 3**: it draws a random 32-byte value key, encrypts the padded plaintext under it, and wraps the value key as an age file for the readers' age recipients.

- **Who can read it.** Holders of an age identity of those recipients. A reader that holds only the data key (a `psk`, `argon2id` or KMS line) cannot open a suite 3 value and MUST say so: "sealed value at PATH was written for the age recipients only; open the document with an age identity, or seal it again with one". The next writer that holds the data key and an age identity replaces it with a suite 2 value (0012.4.2), so write-only values are a transition, not a state.
- **Recipients.** Labels are not authenticated (0012.4.3): someone who can edit the file can add a recipient of their own, and would then read every write-only value sealed afterwards. So the rule of 0012.3 applies: a writer seals for recipients it is given (the reference CLI: `--recipient`, and the required recipients of 0012.7), and for recipients from the header's labels only after the user confirms them on a terminal. Without any, it refuses. Writers MUST print the recipients they sealed for. A host that runs an agent or CI job sets the required recipients, so write-only sealing works there without a terminal.
- **Size.** Each value carries an age file: about 1.6 KB per post-quantum recipient and 200 bytes per X25519 one, base64 adds a third.
- **No proof of the writer.** A suite 3 value is as trustworthy as the file's write access, like a clear value; unlike one, it is accepted in a place the document seals (0012.5), because accepting it is the point. Integrity across values is left to version control (0012.12).

### 0012.4.5 Frames and JSON

Sealed documents survive conversion to binary frames and JSON and back:

- **Frames (§5.4).** A new flag bit `0x40` SEAL (`0x20` is META, proposal 0002) says that the `@seal` lines follow the schema reference: `varint(count)`, then each line's argument (the text after `@seal `) as `varint(len)` UTF-8. Readers that do not know the bit reject the frame, as §5.4 requires, rather than lose the key. The payload holds `@sealed` variants as any variant.
- **JSON (§11.1).** Export writes a sealed value as `{"$sealed": "BASE64"}` and, when the document has `@seal` lines and its root is a record, a member `"$seal"` first in the root object: an array of the lines' arguments. Import reads `{"$sealed": "BASE64"}` objects (exactly one member, a string) as sealed values and `"$seal"` as `@seal` lines **only in a document whose root object has a `"$seal"` member**; elsewhere they stay records and strings, so JSON → NOVA stays lossless for every other document. A root that is not a record cannot carry `"$seal"`; exporting a sealed document with one is reported as lossy (§11.1).
- Converting to a format that carries the `@seal` lines keeps sealed values sealed, also in `redact` mode: their ciphertext hides them already, and a placeholder would lose them. Clear classified values are redacted as usual.
- `@file` and `@env` references (proposal 0013) convert as the variants they are.

## 0012.5 Resolution and typing

- **Placement.** A sealed value is valid where resolution reaches it with a class (0009.4): at a classified type, or anywhere inside a classified value. Elsewhere it is an issue: "sealed value in a position whose type is not classified". So a sealed document is checked against the same schema as its clear form, and nobody can hide an unclassified value, or declassify one, by sealing it.
- **Unions.** A union that is not classified itself gives a sealed value to its first classified member. If it has none, the issue above applies. Unsealing then resolves the clear value against the whole union, as usual, and MUST fail if the clear value resolves through a member that is not classified (an `int` sealed under `string @secret | int`): the clear value was hidden although its type is not.
- **Suite 3.** `unseal` refuses a value in clear where the document seals values (0012.7); a suite 3 value is sealed, so it passes that check.
- **Shape.** While sealed, a value satisfies its classified type: no kind, range, length or pattern check runs. Unsealing decodes the plaintext and resolves the result in full, so a sealed value whose clear value does not fit (`70000` for a `u16`) fails like any invalid value. `nvf seal` validates before it seals, so documents it writes are valid in both forms.
- **What is sealed.** Every `@secret` value, and with `--personal` every `@personal` value. Of those, the outermost places only: a classified record is one sealed value, not a record of sealed fields. A place of a class that is not being sealed is no container: a `@secret` field of a `@personal` record is sealed on its own when personal values are not.
- **Nested seals.** Sealing personal values later seals such a record whole, with its sealed secret inside. A reader MUST accept a sealed value inside a value it unsealed and open it in turn.
- **`null`.** A classified `null` (an optional secret that is not set) is not sealed. A sealed `null` would count as present for record rules (0010) while sealed and as absent once open.
- **Redaction (0009).** In `redact` mode a sealed value prints as `@redacted`, like any classified value. With `--reveal`, tools unseal if they have a key, and otherwise fail: printing the sealed literal would hand ciphertext to a script that expects the secret.

## 0012.6 Key providers

- The core of an implementation is **key-level**: it reads `@seal` lines, receives a 32-byte data key, and seals or unseals. Wrapping and unwrapping happen outside it, so the core needs no I/O, no network and no async interface, and runs unchanged in WebAssembly.
- A **provider** wraps a data key for a recipient (`Recipient::wrap → Stanza`) or unwraps a stanza of its kind (`Identity::unwrap → Option<DataKey>`). Implementations ship `age`; hosts add KMS or vault providers, or JavaScript code unwraps the key itself and passes the bytes in.
- **Identities in the reference CLI**: `NOVA_IDENTITY` (an `AGE-SECRET-KEY-PQ-1…` or `AGE-SECRET-KEY-1…` key, or the path of an age identity file), else `nova/identities` in the user's configuration directory (`$XDG_CONFIG_HOME`, `~/.config`, `%APPDATA%`). A passphrase for `argon2id` lines comes from `NOVA_PASSPHRASE`; `nvf seal --passphrase` adds one, and `--rotate` keeps it. Agent mode uses only `NOVA_IDENTITY` and `NOVA_PASSPHRASE`, which the host sets (0012.3). When an agent has no identity, tools refuse to unseal, `--reveal` included, and the refusal names no place where a key could be found.

## 0012.7 Tools

Every tool that writes a sealed document keeps the ciphertexts of values that did not change, so a change to one secret is a one-line diff.

| Command | Effect |
| --- | --- |
| `nvf keygen [-o FILE]` | Writes a new age identity to `~/.config/nova/identities` (mode 0600, never over an existing file) and prints its public key. Refused in agent mode |
| `nvf seal FILE [--recipient age1…] [--passphrase] [--personal] [--rotate [--keep-recipients]]` | Seals every classified value still in clear, in place, comments kept. A new document gets a data key wrapped for the given recipients, or for the identity's own; it is refused when the document holds sealed values but no `@seal` line (their key is lost). `--recipient` on a sealed document adds recipients, once each. `--rotate` re-encrypts under a new key for the recipients given; `--keep-recipients` takes the header's instead, after checking the label of the user's own line, and fails if a `@seal` line nvf cannot wrap for would be dropped. Both print the recipients before and after. Warns that the old clear values remain in version control history, and when only one key opens the document |
| `nvf secret trust FILE` | Remembers the document's current data key id, after a teammate rotated it. Refused in agent mode |
| `nvf secret set FILE PATH [--typed] [--write-only]` | Reads the value from stdin (a string, or with `--typed` typed by the schema at the path, where text that reads as a string stays whole), validates, seals and writes it, adding the required recipients the document lacks. Refuses a path that is not classified. The clear value never exists in a file. Without a key that opens the document, or with `--write-only`, it writes a suite 3 value for the given and required recipients, and for the header's age recipients once the user confirms them on a terminal, and prints them; it then validates the value against its type only, since the rest of the document stays sealed |
| `nvf edit FILE` | Opens the clear document in `$VISUAL`/`$EDITOR` from a private temporary file (mode 0600) in `$XDG_RUNTIME_DIR` or the system temporary directory, then seals it again and deletes the copy. Refused in agent mode, and when the temporary directory is inside the project (a `TMPDIR` under the repository). Unix only, since the editor runs through `sh` |
| `nvf unseal FILE [-o OUT]` | Prints the clear document without `@seal` lines. `-o` writes a new file (mode 0600) outside the project only. Fails on a clear value where the document seals values |
| `nvf get/convert/… --reveal` | Unseals before revealing; fails without a key |
| `nvf patch` | On a sealed document, seals every classified value the patch wrote before storing it; without a key, the patch fails instead of storing it in clear |
| `nvf convert --to json/yaml/binary/…` | Warns (or with `--strict` fails) that the `@seal` lines are lost |
| `nvf lint` | `sealed-missing-recipient` (warning): a sealed document has no `@seal` line labelled with a recipient of the recipients file (see below). `classified-in-clear` (warning): a `@secret` value stored in clear, found through the document's schema. `sealed-key-mismatch` (warning): suite 2 values of the document name more than one data key; the message lists the ids and the paths of the fewer. `sealed-write-only` (hint): suite 3 values that a key holder should seal again. A file with such findings prints them without source snippets, which would show the secret or a neighbouring one |

**Required recipients.** The reference CLI and editor extension read a recipients file, `NOVA_RECIPIENTS` or `nova/recipients` in the user's configuration directory, never a file in the project: age public keys, one per line, for keys every sealed document must have, such as an offline break-glass key. Every new data key (a new document, a rotation) is wrapped for them too, `nvf seal` adds the ones an existing document lacks, and lint reports them missing. The file MUST NOT hold secret keys; tools refuse such a line without repeating it. The check reads labels, which are not authenticated: it finds forgotten recipients, while only unsealing with the key proves access.

### 0012.7.1 Editors

Editors get sealing from the language server, so every editor that speaks LSP shares one implementation. The client reads the identity (as the CLI does; a server running in WASI sees neither the environment nor the configuration directory) and sends it with each request, together with the document's text and URI:

| Request | Result |
| --- | --- |
| `nova/seal` `{uri, text, identity, personal?, keyId?}` | `{text, sealed, keyId}`: the document with every classified value still in clear sealed; a new data key for the identity's recipient if the document has none |
| `nova/unseal` `{uri, text, identity}` | `{text, keyId}`: the clear document without `@seal` lines |
| `nova/reseal` `{uri, text, clear, identity, keyId?}` | `{text, keyId}`: the edited clear document sealed again, unchanged values keeping their ciphertexts |
| `nova/setSecret` `{uri, text, identity, path, value, keyId?}` | `{text, keyId}`: one classified value set and sealed; `value` is a string where the type is string-like, else a NOVA flow value |
| `nova/reveal` `{uri, text, identity, position}` | `{path, value, keyId}`: the clear value at a position |
| `nova/classified` `{uri, text}` | `[{path, class, sealed, range}]`: the classified values present, `range` covering the value only. `text` may be the clear document of `uri`, so an editor can black out its values |

- `keyId` is the data key's id (0012.3). Clients remember it per document and pass it with writes; the server refuses a write under another key with an error that starts "the data key of this document is not the one you last used", and the client asks the user before trusting the new key. Writes also fail when the label of the line the identity opens names another recipient.

- Hovers on a sealed value show its schema type and class, never the clear value. The `classified-in-clear` lint runs with the document's schema.
- A client that implements the commands `novafile.sealDocument [uri]` and `novafile.setSecret [uri, path]` says so with the initialization option `{"sealCommands": true}`; the server then offers them as code actions on classified values.
- Requests and responses carry keys and clear values. Clients MUST NOT log them: the VS Code extension refuses to send them while LSP tracing is on.
- Clear text belongs in memory only. The VS Code extension opens it in an in-memory tab (`nova-sealed:` scheme) that reseals on save and is not reopened from history after a reload, and asks for single values in password boxes. In that tab it blacks out classified values until a selection touches them; that hides them on screen only, since other extensions read the tab's text.

## 0012.8 Overlays

Some secrets should not be in the repository even encrypted: per-developer tokens, production keys for a repository that contractors clone. For those, 0010's layering is the mechanism, with no new syntax:

- a `secrets.nova` with the same `@schema`, outside the repository (`$XDG_CONFIG_HOME/<app>/secrets.nova`, a mounted secret, a tmpfs);
- validated with partial validation (0010.3) on its own;
- merged over the main document with `Value::merge`, then validated in full.

Bindings provide the pieces (`merge` and `validatePartial` in WebAssembly, `Value::merge` and `from_str_with_schema_partial` in Rust). An overlay may itself be sealed. An overlay outside the project is clear by design: lint the project, not the overlay, with `classified-in-clear`.

## 0012.9 Bindings

- **Rust** (`novafile-seal`): `seal`, `unseal`, `reseal` (keeps unchanged ciphertexts), `stanzas`, `wrap_key`, `unwrap_key`, `with_seal_lines`, the `Recipient` and `Identity` traits, `AgeRecipient` and `AgeIdentity`. `DataKey` never prints its bytes.
- **serde and facet** (feature `seal`): `from_str_with_schema_unseal::<T>(text, &schema, &[&identity])` unwraps, unseals, resolves and deserializes in one call; a document without sealed values needs no identity.
- **Examples**: `nova/examples/sealed` (CLI walkthrough and `demo.sh`, `unseal.mjs`), and `cargo run -p novafile-serde --example sealed --features seal`.
- **WebAssembly**: `generateKey`, `stanzas`, `ageWrap`, `ageUnwrap`, `sealWithKey`, `unsealWithKey`; errors of kind `sealed`. Stanzas are plain `{ kind, params, body, label }` objects. A KMS integration reads `stanzas(src)`, unwraps the body with its own client and calls `unsealWithKey`. The age functions add about 380 KB of WebAssembly; a build without the `age` feature leaves wrapping to JavaScript.

## 0012.10 Versioning

- **Language.** `@sealed`, `@seal`, the `SEAL` frame flag and the JSON members are NOVA language **0.2**. An implementation of 0.2 MUST also accept documents declaring `@nova 0.1`, as template language 0.2 accepts 0.1 (§13.1 gets this exception while the major version is 0). A document that declares `@nova 0.1` and uses `@sealed`, `@seal`, `@file` or `@env` is rejected with an error that names the construct and asks for `@nova 0.2`. A document without `@nova` is read as the newest version the reader implements, as today. Writers that seal a document declaring `@nova 0.1` change the declaration to `@nova 0.2`; they add none where there was none.
- **Schemas.** Sealing needs no schema change and no descriptor change. Declassification stays breaking (0009.8), and it now also breaks sealed documents, whose sealed values become invalid.
- **Determinism.** Canonical form and revisions are those of the stored, sealed value (principle 5). Sealing the same clear document twice gives different documents; that is the price of not leaking equality.

## 0012.11 Conformance

The cases live under `conformance/sealed/`, apart from the normative categories, until this proposal is merged: §2 still tells parsers to reject them. On merge, they move into `text/` and `schema/`.

- `sealed/text/valid/sealed-literal`, `sealed/text/invalid/sealed-forged-tag`, `sealed/text/invalid/sealed-bad-base64`.
- `sealed/schema/`: sealed values at classified fields and at a classified union member (valid), at an unclassified field and at a union without classified members (invalid).
- `sealed/unseal/CASE/`: a schema, a sealed document, its data key in `key.hex` and, for suite 3, an age identity in `identity.txt`; the expectation is the unsealed value or an error kind. Cases: a typed round trip in suites 1, 2 and 3, a keyed list in another order, a wrong key and a moved ciphertext (`decrypt`), a value sealed under another data key (`other-key`), a suite 3 value without an identity (`write-only`), bad padding and an unknown suite (`format`), a clear value out of range and a sealed value in an unclassified place (`invalid`).
- `sealed/text/invalid/sealed-nova-0.1`: `@sealed` in a document declaring `@nova 0.1`. `sealed/text/valid/sealed-nova-0.2`.
- `sealed/json/CASE/`: `doc.json`, and as expectation its `@seal` lines and value, or an error: with `$seal`, without it (the objects stay records), and a `$seal` that is not an array.

## 0012.12 Rejected

- **Sealed strings by convention** (`ENC[AES256_GCM,data:…]` as in sops). No grammar change, but the type is lost, the schema cannot check placement, and a typo in a clear value can look like ciphertext.
- **Whole-file encryption** (git-crypt). People decrypt the whole file to work on it, and then search finds it.
- **Deterministic encryption** (SIV) for stable diffs. Equal secrets would be visible as equal, and a candidate value could be tested by sealing it. Keeping unchanged ciphertexts gives stable diffs without that.
- **Per-value public-key encryption** as the only mode. It costs one key-wrapping stanza per value per recipient, and a KMS call per value. It is the write-only suite 3 instead, replaced by suite 2 at the next keyed write.
- **A MAC over all sealed values** (as sops has). It would detect a deleted sealed value or an older ciphertext restored at its place, which the associated data does not. But every edit would change one more header line, two branches that seal different values would always conflict on it, and a write-only writer could not update it. Rollback and removal are left to revisions, version control and signed commits.
- **A random document id** in the header and the associated data, so that ciphertexts cannot move between copies of a document. Copying a document to make a new environment would then need a reseal, and copies under one data key are a choice their owner made (0012.4.2).
- **A sealed-values block** (sops' `sops:` metadata in the data). Metadata in the value would change revisions when recipients change and needs a reserved key; a directive does neither.
- **Positional associated data** (index paths). A reorder of a list would make the whole document undecryptable.
- **References only** (`vault:secret/x` strings resolved at load). As the only mechanism, it needs I/O at load time and a second channel. As a complement, proposal 0013 adds `@file` and `@env` references for secrets that a platform mounts or injects.

## 0012.13 Open questions

Decided on 2026-12-19: write-only sealing (suite 3, 0012.4.4); no MAC across values and no document id (0012.12); `@personal` values are sealed only with `--personal`; NOVA language 0.2 with 0.1 accepted (0012.10); `@seal` lines in frames and JSON (0012.4.5); padding to 32 bytes and a key id in each payload (suite 2, 0012.4.2); `classified-in-clear` stays a warning.

1. **Further suites and mechanisms.** A misuse-resistant suite (AES-256-GCM-SIV, or XChaCha20-Poly1305-SIV) for hardware without fast ChaCha? Registered KMS mechanisms (`aws-kms(region=…,key=…)`), so that tools agree on their parameters?
2. **Other age identity types.** SSH keys, passphrases (scrypt) and age plugins for hardware tokens. The reference implementation supports post-quantum (`age1pq1…`, made by `nvf keygen`) and X25519 identities. A post-quantum recipient is about 2000 characters, so its `@seal` lines are long; tools SHOULD shorten labels in messages.
3. **Merges.** A git merge driver that unseals base, ours and theirs and seals the result would make rotations and concurrent sealing merge safely. Until then, CI runs `nvf unseal FILE > /dev/null` after merges, and `sealed-key-mismatch` shows the problem without a key.

**Not yet in the reference implementation:** passphrases and pre-shared keys in the language server and in WebAssembly (`age`, `psk` and `argon2id` are implemented in `novafile-seal`, `age` and `argon2id` in `nvf`), fixed-nonce test vectors (the conformance cases test decryption, not encryption), the amendments to §4, §5, §6.4, §12, §13.1 and Appendix E (to be written on merge; §2 and Appendix C carry notes), sealing commands in the IntelliJ plugin (it can use the requests of 0012.7.1), and suites 2 and 3 in nova-jvm 0.3, which reads and writes suite 1. The VS Code extension has the commands of 0012.7.1 and highlights sealed values; the tree-sitter grammar and the IntelliJ plugin highlight them.
