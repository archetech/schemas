# Memeplex schemas

Schemas for [Memeplex](https://github.com/archetech/archon/blob/main/docs/plans/memeplex-1436.md), a protocol for publishing on Archon in which every object is a DID. They describe asset data, not credentials: a schema validates the `memeplex`, `memeplexGrant` or `memeplexGrantRequest` member of an asset's data.

The [Memeplex reference](https://github.com/archetech/archon/blob/main/docs/plans/memeplex-reference-1436.md) is normative. It holds the text of each schema and three checks a schema cannot express: a rating's bounds, a paper's `authors` including its `author`, and an expiry being a real instant. The files here are that text, each with `$schema` and the definitions it refers to, so that each stands alone.

These schemas are not published yet. When they are, each DID and `versionId` is recorded below, and the schemas for `v: 1` do not change after that: a change to what is valid is a new `v`.

## Objects

| Kind | Schema | What it is |
|---|---|---|
| `post` | [post.json](post.json) | A post, an article when it has a `title`, or a boost or quote post when it has a `target` |
| `paper` | [paper.json](paper.json) | A paper, revised in place, with its listed authors and optional PDF and source |
| `reply` | [reply.json](reply.json) | A reply, or a review when it has a `verdict` |
| `rating` | [rating.json](rating.json) | A score on a scale the rating states |
| `tag` | [tag.json](tag.json) | A label, a reaction, or a custom emoji when it has an `image` |
| `feed` | [feed.json](feed.json) | A feed: a title and a reference to a JSON document that holds its lists, which the schema does not describe |
| `collection` | [collection.json](collection.json) | A collection, such as a book, a periodical or a reading list: a title and a reference to a JSON document that holds its entries, which the schema does not describe |

An object names in `grant` the grant a client published it under. An object that its author publishes under their own key has no `grant`.

An object that names `continues` and `continuesVersion` continues another object of the same author, kind and target, so that a publication can be changed without the client that holds it. The reference states when a continuation counts.

A `post` or a `paper` may list in `relations` how it relates to a version of another publication: `translation-of`, `corrects`, `retracts`, `uses` or `part-of`. A relation is a claim by whoever states it and attributes nothing.

A `post`, a `paper` or a `reply` may list in `mentions` the DIDs of the users it mentions, at most 16, so that each can be told. A mention is a claim by whoever states it and attributes nothing.

A response (a reply, rating, tag, or a post with a `target`) may name in `passage` the part of its target it is about: `start` and `end` are byte offsets into the UTF-8 source text of the target version, and `exact` is the text between them. A reader that finds the bytes do not equal `exact` treats the response as one on the whole version. The reference states the rule; `start < end` is a check beyond the schema.

## Grants

| Schema | What it is |
|---|---|
| [grant.json](grant.json) | A user's authorization for one client to publish as them (`memeplexGrant`) |
| [grant-request.json](grant-request.json) | What a client asks a wallet for: the data of an asset the client creates, which a grant link names (`memeplexGrantRequest`) |

## Published as

Not yet published.

## Testing

The Archon repository holds the same files in `share/schema/memeplex/v1`, a test that keeps them equal to the reference's text, and signed objects, valid and invalid, in `tests/fixtures/memeplex-v1-vectors.json`.
