# Contributing

This list is maintained by Hummingbot Foundation and is open to everyone, including the teams behind the projects listed here. Foundation entries follow the same rules as any other entry.

The bar for a normal addition is four fields. Safety fields are optional until an entry handles keys or charges a builder fee. The build then checks those fields, and only those entries.

## What belongs here

Something a Hummingbot user or an agent might run, read or install: official clients and docs, connectors, strategies, tools, courses, videos and community channels. One entry per project.

The skills repository is being deprecated and is not accepted.

## Add an entry

Each entry is one file in `entries/`, named after the entry: "Example talk" is `entries/example-talk.toml`. Sections live in `list.toml`. `README.md`, `entries.json` and `entries.schema.json` are generated. Run `python3 build.py` and commit them with your entry. Do not hand-edit the generated files.

1. Add one file under `entries/`. Order in the file does not matter. The build sorts each section alphabetically.

   A talk, an article, a doc page or a community link:

   ```toml
   name = "Example talk"
   url = "https://example.com/talks/example"
   section = "talks"
   description = "A recorded talk about running a market-making bot."
   ```

   A connector or other bot that can trade. Fill the safety tags from the project's own docs. `pay` can be a single word or a list.

   ```toml
   name = "Example connector"
   url = "https://github.com/example/hummingbot/tree/feat/example"
   section = "connectors-cex"
   description = "Spot connector for an example exchange, in the author's fork."
   kind = "connector"
   license = "Apache-2.0"
   status = "active"
   compatibility = ["fork"]
   needs = "api-key"
   funds = "you"
   pay = ["free"]
   repo = "example/hummingbot"
   ref = "feat/example"
   verified = 2026-12-18
   ```

2. Run `python3 build.py --check`. It needs Python 3.11 or newer and nothing else. Then run `python3 build.py` so the generated files match.
3. Open one pull request per new entry. Fixes to existing entries can be grouped.
4. In the pull request, say how you are connected to the project (author, team member, user or none). A person answers this, even when an agent wrote the entry.

No time for that? Open a "Suggest an entry" issue and a maintainer will add it.

### Hand it to your agent

> Add `<link>` to awesome-hummingbot. Read CONTRIBUTING.md and follow it: check the inclusion rules, add one file in `entries/` named after the project, fill only the fields the project's own docs support, run `python3 build.py --check`, regenerate the catalog, and open a pull request that says how I am connected to the project. Do not guess a safety tag. If the docs do not say, leave the tag out and tell me.

## The fields

Required:

- `name`, `url`: the project's name and its own site or repository. `https` only. No shorteners, no raw IP addresses, no punycode domains, no referral paths and no tracking tags.
- `section`: one of the ids in the `[[section]]` tables in `list.toml`.
- `description`: one line, 12 to 400 characters, starting with a capital and ending with a period. Say what it does. No link, no HTML, no code and no promise of profit.

Optional. Leave a field out when it does not apply. A missing tag is not stored as a default and is not a claim of safety.

- `kind`: one word, such as `connector`, `strategy`, `docs`, `video`, `article` or `community`. The full list is in `build.py` and in `entries.json`.
- `license`: an SPDX id, or `closed`, `none` or `n/a`.
- `status`: `active`, `maintenance`, `archived` or `unverified`.
- `compatibility`: one value or a list, from `v2-controllers`, `scripts`, `gateway`, `hummingbot-api`, `fork`, `standalone`, `client`, `n/a`.
- `needs` and `funds`: set them together, or leave both out. `needs` is `none`, `api-key`, `trade-only-wallet`, `master-wallet` or `hummingbot-api`. `funds` is `you`, `external` or `n/a`. `needs = "none"` only pairs with `funds = "n/a"`.
- `pay`: `free`, `trade-fee`, `subscription` or `paid`. At most one of `free`, `subscription` and `paid`. `trade-fee` can sit beside one of those.
- `builder_fee_bps` and `builder_approval`: only for a builder fee. Set both, and include `trade-fee` in `pay`.
- `repo`: `owner/name` on GitHub. The weekly check reads it. `ref` is the branch, when the link is not the default branch.
- `proposal`: the upstream pull request, when the code was proposed and not merged.
- `related`: other `https` links, such as a matching client branch.
- `verified`: the date you checked the entry, as `2026-12-18` with no quotes.
- `official`: `true` only for a Hummingbot Foundation repository or page. If `repo` is set, it has to be in the `hummingbot` organization.
- `reviewed_commit` and `key_paths`: a maintainer fills these in after reading the key path. They are a pair. `reviewed_commit` is the full 40-character commit. `key_paths` lists the files or folders that were read, relative to the repository root, with no wildcards.
- `also_in`: other section ids where a cross-link helps. Not the entry's own section.

`needs = "master-wallet"` also requires `reviewed_commit` and `key_paths`. A closed tool that asks for a wallet key is not listed.

Descriptions are read by agents as well as people. The build rejects hidden Unicode (zero-width characters, bidi overrides, the Unicode tag block), HTML comments and tags, prompt-injection phrases, URL shorteners, and scam lines such as guaranteed profits, risk-free yield, airdrop claims or seed-phrase requests. A description full of ALL-CAPS is rejected. A title may be loud; the description may not.

## Automated checks

`python3 build.py --check` is offline. It checks the TOML, the schema, duplicates, and the rules above. `python3 build.py --selftest` checks the script itself. `python3 -m unittest tests/test_build.py` runs the unit tests.

On a pull request, GitHub Actions:

- runs the unit tests and `python3 build.py --check`;
- rebuilds the catalog and fails if `README.md`, `entries.json` or `entries.schema.json` do not match the generator (hand-edits to those files are rejected);
- runs `python3 build.py --links` on entries this pull request adds. A link that answers 404, or a GitHub repository that is missing, empty, or less than 14 days old, fails the check. An `active` repository with no update in 12 months fails until its status is corrected.

The weekly workflow repeats the link and staleness check and opens an issue when something needs a look. HTTP 401, 403 or 429 is reported as unchecked rather than broken, because many sites block scripts.

## Inclusion rules

- The link works, and the description matches the project's own page.
- No referral, affiliate or tracking links.
- No token sales, airdrop pitches or promises of profit.
- No request for a seed phrase or a master-wallet key.
- A tool that can place trades names who operates it, or ships open code.
- One entry per project.

Meeting the rules makes an entry eligible. Maintainers may still decline one that adds little, and will say why.

## Key-handling checklist

When you set `needs` to `api-key`, `trade-only-wallet`, `master-wallet` or `hummingbot-api`, also set `funds` and, unless the tool is closed source, `repo`. In the pull request, answer:

- Where the key is loaded, and which hosts the tool talks to.
- Anything fetched and run at install.
- Whether a withdraw, send or approve call exists.
- Any builder fee, its maximum, and whether the user approves it (`builder_fee_bps`, `builder_approval`).

Maintainers add `reviewed_commit` and `key_paths` after reading that path. Reviewers do not run the tool with a real key. `master-wallet` is not listed until that read is recorded. A closed tool that asks for a wallet key is not listed.

## What "verified" means

`verified` is the date a maintainer or the submitter checked the link and the description. It is not an audit and not a promise about the next release. Leave it out if you did not check.

## Removal

An entry is removed or retagged when its link breaks, its repository is archived, it stops being maintained, or its description is no longer true. On a credible report of stolen funds or keys, the entry comes off at once. Open an issue, or a pull request that sets the status.

## License

By contributing, you agree that your contribution is dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
