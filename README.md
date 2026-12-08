# ENSIPs

This repository is a collection of ENSIPs (Ethereum Name Service Improvement Proposals) that have been submitted and are accepted as standard.

This repository pertains to standards around the ENS protocol, for DAO governance proposals see [Agora](https://agora.ensdao.org).

## Proposal Process

[Example PR](https://github.com/ensdomains/ensips/pull/4) - [Example Preview](https://template-ensip.ensips.pages.dev/ensip/x)

- Fork this repository and create a new branch
- Create a new file in `/ensips/x.md` with your proposal for a new ENSIP, see [template.md](./template.md)
- Submit a PR to this repository
- Open a companion thread in the [Standards category](https://discuss.ens.domains/c/ens-dev/standards/43) of the ENS forum and link the thread and the PR to each other. The thread is the main place for the community to discuss the design.
- An editor reviews the PR and assigns the ENSIP number by commenting `/assign-ensip`. The numbering bot replies with the reserved number and the renames to make. Numbers are assigned during review, not at merge, so a proposal can be discussed publicly under a stable name while it is still in review. An assigned number does not mean the proposal has been accepted.
- Review process status will be updated via PR comments

### Submission Checklist

- Must have `description` in frontmatter
- Must have `contributors` in frontmatter (ENS name or GitHub username)
- Must have `ensip` in frontmatter
  - Must have `created` under `ensip` (YYYY-MM-DD)
  - Must have `status` under `ensip` (draft, final, obsolete), see [Status](#status)
- Must have `track` in frontmatter (`Ecosystem` for proposals submitted through this process), see [Track](#track)
- Must have one `title` (#)
- Must have one `Abstract`, with body
- Must have one `Motivation`, with body
- Must have one `Specification`, with body
  - Unlimited subsections under `Specification` are allowed
- Must have one `Copyright`, with body matching the template.md
- May have one `Rationale`, with body
- May have one `Backwards Compatibility`, with body
- May have one `Security Considerations`, with body
- New ENSIPs must not have `ignoredRules` in frontmatter

#### General Formatting

- At most one newline in between sections
- No unformattable characters (im looking at you apostrophes), exceptions include name formatting ensip's

## Status

`status` describes how stable the text of an ENSIP is. It does not say whether the ENSIP is implemented or in production use. What `draft` means depends on whether the ENSIP has been merged:

| State | Meaning |
| --- | --- |
| Open PR (`draft`, unmerged) | A proposal under review. It has not been accepted, may change in any way and may never be merged. Do not rely on it in production. |
| `draft` (merged) | Accepted into this repository and ready to be implemented and tested against live systems. It may already be in production use. The text can still change, including in breaking ways, so implementers should follow changes to it. |
| `final` | The specification is frozen. Only corrections and clarifications that do not change behavior are made. Any other change requires a new ENSIP. |
| `obsolete` | Superseded or no longer recommended. Kept for reference. |

## Track

`track` describes what kind of ENSIP it is and how much review it received before merge.

| Track | Scope | Review | Status |
| --- | --- | --- | --- |
| `Core` | The ENS protocol itself: anything a client, library or contract must implement to resolve names correctly. | Full technical review. | Starts as `draft` and can become `final`. |
| `Ecosystem` | Conventions built on top of the protocol, such as record keys and formats, that applications can adopt without changes to the protocol. | Reviewed for formatting and for consistency with existing ENSIPs. Merge is not an endorsement of the technical design or its security. | Stays `draft` indefinitely. |

Proposals submitted through the process above are on the `Ecosystem` track. ENSIPs merged before `track` was introduced do not have one.

## License

All ENSIPs are licensed under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license.
