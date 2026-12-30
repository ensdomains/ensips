---
description: A DNS TXT record that resolves every subdomain of a DNS name in ENS. Extends ENSIP-17.
contributors:
  - estmcmxci.eth
ensip:
  created: '2026-12-30'
  status: draft
track: Ecosystem
---

# ENSIP-X: Gasless DNS Resolution for Subdomains

## Abstract

This standard extends ENSIP-17. It adds a second TXT record format, `ENS1*`. The owner of a DNS name can publish one `ENS1*` record, and it resolves every subdomain of that name in ENS. A subdomain with its own `ENS1` record is not affected.

## Motivation

ENSIP-17 resolves a DNS name in ENS from a TXT record on that exact name. A record on `name.com` does not resolve `blog.name.com`. The owner must publish one record for each subdomain. This is not practical for a service that gives a subdomain to each user, or whose resolver already computes the answer from the name.

## Specification

The key words "MUST", "MUST NOT" and "MAY" are to be interpreted as described in RFC 2119.

### TXT record format

A subdomain record MUST have this format:

```
ENS1* <resolver-name-or-address> [context]
```

`resolver-name-or-address` and `context` have the same meaning as in ENSIP-17. The record is published on the parent name, for example:

```
name.com.  TXT  "ENS1 <resolver-name-or-address> [context]"
name.com.  TXT  "ENS1* <resolver-name-or-address> [context]"
```

The `ENS1` record applies to `name.com` only. The `ENS1*` record applies to all names below `name.com`, at any depth, and not to `name.com`. A name MAY have one of the two records, or both.

### Resolution process

This process replaces the search for the TXT record in ENSIP-17. If ENS has an onchain resolver for the name, that resolver is used and this process does not start, as in ENSIP-17.

1. Request the TXT records of the name. If the request fails, or the proof is not valid, resolution fails. Stop.
2. If one or more records start with `ENS1 `, use the first one that gives a resolver. If none gives a resolver, resolution fails. In both cases, stop.
3. List the parents of the name, nearest first. Stop before the nearest public suffix. The public suffix itself MUST NOT be in the list.
4. Request the TXT records of each parent in the list. The requests MAY be sent in one batch.
5. For each parent, nearest first:
   1. If the request failed, or the proof is not valid, resolution fails. Stop.
   2. If one or more records start with `ENS1* `, use the first one that gives a resolver. If none gives a resolver, resolution fails. In both cases, stop.
   3. If no record starts with `ENS1* `, continue with the next parent.
6. If no parent has an `ENS1*` record, resolution fails.

The resolver is then called as in ENSIP-17. `name` MUST be the full name that was requested, and not the parent. `context` comes from the record that was used.

The resolver contract MUST have a list of public suffixes. If no part of the name is a public suffix, resolution fails.

### Examples

| Name | Records | Result |
| --- | --- | --- |
| `name.com` | `ENS1` and `ENS1*` on `name.com` | `ENS1` on `name.com` |
| `name.com` | Only `ENS1*` on `name.com` | Fails |
| `blog.name.com` | `ENS1*` on `name.com` | `ENS1*` on `name.com` |
| `blog.name.com` | `ENS1` on `blog.name.com`, `ENS1*` on `name.com` | `ENS1` on `blog.name.com` |
| `a.blog.name.com` | `ENS1*` on `blog.name.com` and on `name.com` | `ENS1*` on `blog.name.com` |
| `blog.name.com` | An `ENS1` record with no usable resolver on `blog.name.com`, `ENS1*` on `name.com` | Fails |
| `name.com` | `ENS1*` on `com` | Fails |

### DNSSEC gateway

The gateway API does not change. The meaning of an empty answer does.

- If a validating DNS resolver confirms that the name has no TXT record, the gateway MUST return one `RRSetWithSignature` with an empty `rrset` and an empty `sig`.
- For any other failure, such as a timeout, an invalid signature or a truncated answer, the gateway MUST NOT return this value. It MUST return an error, or data that the DNSSEC oracle rejects.

The resolver contract MUST treat only two answers as "no record": this empty value, and a verified set of TXT records that has no record with the prefix it looks for.

## Rationale

### A separate prefix

An `ENS1` record that also applied to subdomains would change names that already use ENSIP-17. With a separate prefix, the owner chooses this behavior, and can use a different resolver for the subdomains.

### DNS wildcards

A DNS wildcard record, such as `*.name.com`, does not cover a name that already exists in DNS (RFC 4592). If `blog.name.com` has an `A` record for its website, a wildcard TXT record does not apply to it. The proof is also larger, because it must show that no closer name exists.

### The nearest parent

The nearest parent with a record is used, so that the owner of a subdomain that is delegated in DNS can set the behavior of the names below it.

### A record that does not work

A record with no usable resolver stops the search. If the search continued, a mistake in one record would silently give a name the address of its parent.

### Public suffixes

Different people own `a.co.uk` and `b.co.uk`. A record on `co.uk` must not resolve their names, so the search stops below the public suffix.

## Backwards Compatibility

Names that use ENSIP-17 give the same result, with the same number of requests. A resolver that does not support this standard ignores `ENS1*` records, because they do not start with `ENS1 `.

A name with no TXT record of its own can now resolve, if a parent publishes an `ENS1*` record.

A lookup through a parent adds one CCIP-Read step. Some clients limit the number of steps in one lookup. If the resolver in the record also uses CCIP-Read, the lookup can go over that limit.

## Security Considerations

The trust model for the content of a record is the same as in ENSIP-17: a gateway cannot forge a record, because it cannot sign one.

The empty answer is different, because it is not signed. A gateway that is dishonest can hide the `ENS1` record of a subdomain. The subdomain then resolves with the `ENS1*` record of its parent, if there is one. The gateway cannot choose the result. It can only select a record that the owner of a parent published. A signed proof that the record does not exist (NSEC or NSEC3) would remove this trust, and would make each lookup larger.

The public suffix list must be correct. If a suffix such as `co.uk` is not in the list, a record on `co.uk` resolves the names below it that have no record of their own.

The owner of a name controls the result for all names below it that have no record of their own. In DNS, the owner already has this control over names that are not delegated. For a delegated subdomain, the `ENS1*` record of the parent also applies until the subdomain publishes its own record.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
