# Review instructions

The reader of these docs is an application developer who wants a working integration and has read nothing about Sia's internals.

Report each problem below as Important. Anchor it to the changed line and say what it costs the reader. For prose, write no replacement wording. For code, a concrete fix is welcome.

Review only the text and code that this change adds or alters. Text that the change leaves untouched, moves or re-indents is out of scope.

## Verify every technical claim

Treat every SDK name, SDK behaviour and claim about how Sia behaves that the change adds or alters as unverified until you have found it in one of these sources. For a snippet, use the released public SDK for the language it is shown in.

- Rust: https://docs.rs/sia_storage
- Go: https://pkg.go.dev/go.sia.tech/siastorage
- Python: https://pypi.org/project/sia-storage/
- Dart: https://pub.dev/packages/sia_storage
- JavaScript: https://www.npmjs.com/package/@siafoundation/sia-storage
- indexd: https://github.com/SiaFoundation/indexd

Report a mismatch only with the upstream symbol or source and the link you checked. Another snippet in this repository is no proof, and neither is memory.

Put everything you could not verify into one finding for the whole pull request, anchored to the first item. List each symbol or claim and what you checked for it.

### The SDK

Flag:

- A type, function, method, option, field, default or error that the language's public SDK does not export, or exports under another name or signature. That includes an unreleased, internal or private API, and an indexd endpoint or wire detail that the SDK does not expose to its callers.
- A capability shown in one language tab that the SDK for that language lacks. Check each language by itself. The SDKs differ in names, options, return types and features.
- A statement that a language lacks a feature when its released SDK has it.
- Prose that describes something the developer can do or observe when no public SDK symbol does it.
- A call, import or setup step that the released SDK no longer needs.

### How Sia behaves

Check these kinds of claim most closely:

- What is stored, and where. An object's data is stored in slabs, a slab is erasure-coded into shards, and storage providers hold the shards.
- Who talks to whom during an upload, a download and a sync, and who pays.
- What pinning, unpinning, deleting and pruning do, and when storage is reclaimed.
- Who can read an object: what an app key scopes, and what a share URL exposes and for how long.
- An absolute, such as "never", "always", "immutable" or "cannot be revoked".

## Examples that do what the page says

- Flag a snippet that cannot do what the prose around it says: a value used in a way that changes its meaning, a consumed value used again, a result other than the one the page describes.
- Flag a snippet that leaves the step the page is about as a comment or a stub.
- Flag code written for a runtime other than the one its tab names. Browser and Node.js JavaScript differ.
- Flag a variable that the snippet uses when neither the snippet nor the page's linked setup defines it.

## Only what the page needs

A concept is needed when the reader passes it to the SDK, reads it in a return value, output or error, or has to make a choice that depends on it.

- Flag a concept that the page explains and that fails this test. Slabs, shards, sectors, contracts, sealing and key derivation are common cases in quickstarts and recipes. A single mention that links to its core-concepts page is fine, and so is a definition of one clause. Pages under `docs/core-concepts/` exist to explain these, so there the test is whether the page's own subject needs the detail.
- Flag a needed concept that the page uses before introducing it. A first use needs a definition in a few words or a link to its core-concepts page.
- Flag a list of every option, argument or field where the task uses a few of them.
- Flag a section, a diagram or an example that lies outside the page's subject or belongs on another page.
- Flag a term borrowed from another storage system for something Sia does not have: bucket, path, directory, namespace, payload, and key for an object ID.
- Flag one thing called by two names, and one name used for two things.
- Sia-specific terms need an introduction: indexer, pin, slab, shard, sealing, app key, recovery phrase, storage provider. The vocabulary that Sia shares with other object storage does not: object, object ID, upload, download, metadata. Leave "object" as it is; "file" is the wrong word for it.

## Page shape

- Quickstart and recipe pages lead with the code. Flag an overview, an explanation or a list of steps that comes before the first complete example.
- Quickstart pages carry only what a first-time developer needs to reach a result. Progress tracking, tuning options and variations belong in recipes.
- Recipes carry no dependency installation and no project setup. They link to the quickstart for both.
- Concepts pages lead with what their subject is and carry no code examples. Flag a key point or a warning that the reader needs when it sits at the end of the page.

## Said once, and clearly

- Flag a point made twice: two bullets or two sentences that say the same thing, a summary that repeats the paragraph above it, steps in prose that repeat the code block beside them, a prerequisite stated in two places.
- Flag a sentence the reader cannot act on: an incomplete sentence, a key noun that refers to nothing on the page, a claim that reads two ways.
- Flag a spelling or grammar error that changes what a sentence means.

## Prose that reads as generated

Flag a passage when it adds reading effort or hides the point. One word or one sentence shape alone is no defect. Report one finding per passage and group repeats of the same pattern. Say nothing about who or what wrote the text.

- Openers and closers that say nothing: ceremonial introductions, previews of every step, offers of more help, encouragement.
- Formulaic framing: "X, not Y" contrasts, a question the next sentence answers, lists forced to three items, the same sentence template several times in a row.
- Inflated wording: marketing claims, stock phrases such as "seamlessly" or "it's important to note", abstract nouns where a verb would do, hedges with no stated uncertainty, "secure" or "simple" with no property behind it.
- Structure that fragments a simple explanation: a bullet list where a sentence would do, a heading over one sentence, a bold lead-in on every bullet, a table with nothing to compare.
- Comments that restate the code.

## Skip

- Error handling kept short for a demo, such as `panic(err)` or `?`, unless error handling is the page's subject.
- Imports or setup missing from a partial snippet when the page links to its setup.
- A feature shown in fewer than five languages.
- A wording preference with no reading cost.
- Formatting that Biome checks, and `bun.lock`.
- Requests for tests.
