# NOVA Proposal 0013: File and environment references

| | |
| --- | --- |
| Status | Draft proposal for discussion. Not normative until merged into SPEC.md. |
| Targets | §2 (reserved `@` tags), §4 (the `@file` and `@env` literals), §5 (binary variants), §6.3 and §6.4 (resolution of references), §12 (security), proposal 0012 (0012.3, 0012.12), conformance suite (`references/`) |
| New kinds / tags / directives | none in the value model. Two literals, `@file("…")` and `@env("…")`, `@` tags allowed in stored data with a string payload |
| Date | 2026-12-17 |
| Reference implementation | nova `novafile-value` (`Reference`), `novafile-text` and the binary codec, `novafile-schema` (placement), `novafile-seal` (`resolve_references`, `Sources`), `novafile-serde`/`novafile-facet` (`from_str_with_sources`), `novafile-wasm` (`references`, `resolveReferences`), `nvf --resolve`, `NOVA_PASSPHRASE_FILE` |

---

## 0013.0 Summary

Container platforms hand secrets and settings to a process in two ways: as environment variables, and as files in a mounted directory (a Kubernetes Secret volume, Docker secrets, a Vault agent). Proposal 0012 keeps secrets in the document, encrypted. This proposal lets a value say where the platform puts it instead:

```
@schema acme.example/app@1.0.0
port: @env("PORT")                       # any field: the environment variable PORT
services:
  - id: api
    db_url: @file("api-db-url")          # a classified field: <secrets dir>/api-db-url
    pin: @file("api-pin")                # u16 @secret: the file's text becomes an int
```

A loader fetches the values only when the caller names the sources: whether to read the environment, and the directory `@file` paths are relative to. The document holds no secret, sealed or clear, and `grep` finds only the names.

## 0013.1 Motivation

- Sealing (0012) needs a key in every place the document is loaded. A pod that already receives its secrets from the platform should not also need an age identity.
- Overlays (0012.8) need the secret written as a NOVA document. Platforms write one raw value per file, as `kubectl create secret` and the Vault agent do.
- Settings such as ports and hosts come from the environment in many deployments. Without references, each application writes its own mapping from variables to fields.

## 0013.2 Format

`@file("PATH")` and `@env("NAME")` are typed literals. Each is a variant with the tag `@file` or `@env` and a string payload. Like `@sealed` (0012.4), they are `@` tags that stored data may hold, and only through the literal: `!"@env"(…)` is rejected.

- **`NAME`** matches `[A-Za-z_][A-Za-z0-9_]*`.
- **`PATH`** is relative: parts of `[-._A-Za-z0-9]` (the characters of Kubernetes secret keys) joined by `/`. No part is empty, `.` or `..`. It is at most 1024 bytes. A parser MUST reject any other argument.
- **Binary decoders** accept these tags only with a string payload.
- **Other formats** have no such literals. Conversions write a reference as a single-key object and warn; tools offer to write the fetched values instead.

## 0013.3 Placement

A reference stands for a value of the type at its place, checked once it is fetched (0013.4). Until then, validation accepts it there.

- **`@env`** may stand in any position.
- **`@file`** may stand only where the type is classified (proposal 0009), like a sealed value. A union that is not classified gives it to its first classified member. Elsewhere it is a resolution issue. Files are how platforms hand over secrets, so a plain field that reads a file is most likely a mistake.
- **Neither** may be a map key, a set element or a value of an `@key` field, since these identify elements before anything is fetched.
- **Sealing** (0012) leaves references as they are. A reference is not a clear value: strict unsealing does not refuse it.

## 0013.4 Resolution

A loader resolves references before it resolves the document against its schema, after unsealing (0012):

1. Validate the stored value, references in place, before anything is fetched. This checks the placement (0013.3), which a fetched value no longer shows, and any other issue: a document that would fail anyway reads nothing, and a tool never shows fetched secrets of a document whose values it cannot classify.
2. Fetch the text: the variable `NAME`, or the file `PATH` under the secrets directory. Both the directory and the file are resolved through symbolic links, and the file MUST lie inside the directory. Kubernetes links a Secret's keys through `..data` inside the mount, which passes; a link out of the directory does not. Files larger than 1 MiB are refused.
3. Drop one trailing line feed (and a carriage return before it). Secret stores and editors usually add one.
4. Type the text by the schema type at its place: the text itself for a string, bytes, timestamp, duration or literal type, otherwise the text read as a NOVA flow value, so `8080` is an int for a `u16`. Text that reads as a string, or not at all, stays as fetched: `abc #def` is not `abc` with a comment. Without a schema the value is a string. Text that reads as a reference or a sealed value is refused: a fetched value is never fetched again or unsealed.
5. Resolve the document as usual. A fetched value that does not fit its type is a resolution issue. Messages about classified values do not show them (0009).

- **Opt-in.** A loader fetches only from the sources the caller names. Without a secrets directory, `@file` fails; without permission to read the environment, `@env` fails. Loaders that take no sources MUST fail on a reference instead of passing the variant to the application.
- **Errors** name the reference and its place, never the fetched text.
- **Own keys.** `@env` MUST NOT name a variable that holds a key of the tools themselves (`NOVA_IDENTITY`, `NOVA_PASSPHRASE`, `NOVA_PASSPHRASE_FILE`, `NOVA_PASSPHRASE_PATH`, `NOVA_REDACT_KEY` in the reference implementation): an unclassified field is never redacted.

## 0013.5 Tools

| Tool | Behaviour |
| --- | --- |
| `nvf get`/`convert`/`stats --resolve`, `nvf fmt --to json…` | Fetch `@file` values from `NOVA_SECRETS_DIR` and `@env` values from the environment before the output is redacted: classified values stay hidden without `--reveal`. `@file` needs the document's schema, which says where it may stand |
| `nvf diff`, `hash`, `fmt` (NOVA text) with `--resolve` | Refused: they work on the stored document |
| Without `--resolve` | References are shown as written, and redacted where classified like any other value. `fmt`, `patch` and `unseal` keep them |
| Agent mode | `--resolve` is refused: a reference may name a secret that the document does not hold |
| `nvf lint` | `classified-in-clear` does not count references |
| Editors | A hover names the variable or file. The clear tab does not black out references |
| `NOVA_PASSPHRASE_FILE` (alias `NOVA_PASSPHRASE_PATH`) | The passphrase of `@seal argon2id` lines from a mounted file, without one trailing newline. Setting more than one of these and `NOVA_PASSPHRASE` is an error. `NOVA_IDENTITY` already takes a path |

## 0013.6 Bindings

- **Rust.** `novafile_seal::resolve_references(value, schema, fetch)` takes a fetch function and does no I/O. `Sources { identities, secrets_dir, environment }` opens a document: it unseals, then fetches. `novafile_serde::from_str_with_sources` and `novafile_facet::from_str_with_sources` load with it. `from_str_with_schema` and `from_str_with_schema_unseal` fail on references with a pointer to it.
- **JavaScript.** No call does I/O. `references(src)` lists the references as `env:NAME` and `file:PATH`. The caller fetches them, for example from `process.env` and the mounted directory, and `resolveReferences(src, schema, fetched)` returns the document with the values in place, checked against the schema.

## 0013.7 Threat model

- **The file holds no value.** `grep`, `cat`, commits and model context see the names of variables and files only.
- **The loader decides what is read.** A document cannot reach a path outside the secrets directory or a variable when the caller did not allow the environment.
- **Writers without a key.** As in 0012.3, anyone who can write the document is trusted with its structure, not its secrets. Such a writer can replace a sealed value with a reference. With `@env` on any field, the writer can copy another secret of the process's environment into a field that the application sends elsewhere, such as a token next to an endpoint the writer also changed. Remedies:
  - Give the process only the variables it needs.
  - Mount only this application's secrets into its secrets directory.
  - Review changes to documents as code.
  - Sealing a reference (0013.9, question 1) would authenticate it.
- **Agents.** References keep secrets out of the file, but a process that resolves them holds the values. In agent mode, tools do not resolve (0013.5).

## 0013.8 Rejected

- **`@file` on any field.** It would make every field a way to read any file under the secrets directory into unredacted output. `@env` covers settings, and a field that needs a file can be classified.
- **Absolute paths and `..`.** A document would choose what to read on the host. The caller's secrets directory bounds it instead.
- **Defaults (`@env("PORT", 8080)`).** Layering (0010) already gives defaults: the schema's `= default`, or a lower layer. A second way would compete with it.
- **Interpolation (`"postgres://${env.DB_USER}@…"`).** Templates (0006) build strings. A reference stands for one whole value, so its type is checked as a whole.
- **Callbacks in the JavaScript API.** The other sealing calls do no I/O (0012.9); listing the references keeps the binding synchronous.

## 0013.9 Open questions

1. **Sealed references.** A sealed value whose plaintext is a reference would authenticate where a secret comes from (0013.7). The value model already allows it; the tools do not create one yet.
2. **Allow-lists.** Should loaders restrict `@env` names, for example to a prefix the application chooses?
3. **Lint.** Should lint warn about an `@env` reference in a classified position, since environment variables leak to child processes and crash reports more easily than files?
4. **Language version.** As with `@sealed` (0012.10), the literals are new syntax for older parsers.
