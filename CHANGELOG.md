# Changelog

## [2.0.3](https://github.com/sunggun-yu/dnsq/compare/v2.0.2...v2.0.3) (2026-11-30)


### Bug Fixes

* **ui:** keep collapse buttons under the pointer ([2864b72](https://github.com/sunggun-yu/dnsq/commit/2864b72c5e47822ca53f235faee548e6f0c61339))

## [2.0.2](https://github.com/sunggun-yu/dnsq/compare/v2.0.1...v2.0.2) (2026-11-30)


### Bug Fixes

* **ui:** keep include-default in shared links ([1221202](https://github.com/sunggun-yu/dnsq/commit/1221202b4e794f05866a04f101383b5e7d23c3f5))

## [2.0.1](https://github.com/sunggun-yu/dnsq/compare/v2.0.0...v2.0.1) (2026-11-30)


### Bug Fixes

* **ui:** make result card text selectable ([09f28d8](https://github.com/sunggun-yu/dnsq/commit/09f28d8f34f09fc55200b243566e92faf741c870))

## [2.0.0](https://github.com/sunggun-yu/dnsq/compare/v1.5.0...v2.0.0) (2026-04-13)


### ⚠ BREAKING CHANGES

* API response format changed from flat map[string][]DNSRecord to LookupResponse{results: []NameserverResult}. All consumers of /api/lookup must update to the new response structure.

### Features

* v2 — multi-nameserver comparison, modernized UI, miekg/dns ([#14](https://github.com/sunggun-yu/dnsq/issues/14)) ([1e6b192](https://github.com/sunggun-yu/dnsq/commit/1e6b192931ce2c5799e7b7f958449428e3cdd078))

## [1.5.0](https://github.com/sunggun-yu/dnsq/compare/v1.4.0...v1.5.0) (2024-10-17)


### Features

* **cli:** match the output print same as web ui format ([46a5e14](https://github.com/sunggun-yu/dnsq/commit/46a5e14821c24459592c9622e56d2f13f54b2efd))


### Bug Fixes

* displaying no dns record ([d6c1d21](https://github.com/sunggun-yu/dnsq/commit/d6c1d2108f2c99df48b1e56079b430eb3c428234))

## [1.4.0](https://github.com/sunggun-yu/dnsq/compare/v1.3.0...v1.4.0) (2024-07-23)


### Features

* improve ui ([6cdb547](https://github.com/sunggun-yu/dnsq/commit/6cdb547c33e28c1f230a45a1605ac439e2189f23))
* table view for cli ([a5889a1](https://github.com/sunggun-yu/dnsq/commit/a5889a13933d7e418028ca5d566cbaa8388f839a))

## [1.3.0](https://github.com/sunggun-yu/dnsq/compare/v1.2.3...v1.3.0) (2024-07-12)


### Features

* resolve cname recursively ([56b341a](https://github.com/sunggun-yu/dnsq/commit/56b341a3c8629e6230bdb8b5e4fbc33dbfb09c45))

## [1.2.3](https://github.com/sunggun-yu/dnsq/compare/v1.2.2...v1.2.3) (2024-07-12)


### Bug Fixes

* remove log for cli ([9b7d8ca](https://github.com/sunggun-yu/dnsq/commit/9b7d8ca824d0a1f4e91575161ee7fe63c6b2afe1))

## [1.2.2](https://github.com/sunggun-yu/dnsq/compare/v1.2.1...v1.2.2) (2024-07-12)


### Bug Fixes

* wildcard cname wasn't correct in k8s ([10954c9](https://github.com/sunggun-yu/dnsq/commit/10954c99da841a4e9ac392ca9a5ef38c3891b1ac))

## [1.2.1](https://github.com/sunggun-yu/dnsq/compare/v1.2.0...v1.2.1) (2024-07-11)


### Bug Fixes

* case wildcard is cname ([ad8ed2f](https://github.com/sunggun-yu/dnsq/commit/ad8ed2f7fb9b53bdba9c56ca42e45429dd7fa5eb))

## [1.2.0](https://github.com/sunggun-yu/dnsq/compare/v1.1.1...v1.2.0) (2024-07-11)


### Features

* lookup wildcard domain with random sub ([9f46179](https://github.com/sunggun-yu/dnsq/commit/9f4617922a052fc4c2b598d9abb838195cf99150))

## [1.1.1](https://github.com/sunggun-yu/dnsq/compare/v1.1.0...v1.1.1) (2024-07-10)


### Bug Fixes

* embed static directory to serve webpage from cli ([ae0b3b6](https://github.com/sunggun-yu/dnsq/commit/ae0b3b6ef80480dc704183e81219f4885a838c53))

## [1.1.0](https://github.com/sunggun-yu/dnsq/compare/v1.0.3...v1.1.0) (2024-07-10)


### Features

* static html page for lookup dns ([0ce0d52](https://github.com/sunggun-yu/dnsq/commit/0ce0d52745c120e9b10d5eee8f59416d6a86785c))

## [1.0.3](https://github.com/sunggun-yu/dnsq/compare/v1.0.2...v1.0.3) (2024-07-10)


### Bug Fixes

* adding port flag for server ([358ad48](https://github.com/sunggun-yu/dnsq/commit/358ad489614a20954601c04cd6c16447caa067c8))
* remove namespace from manifest ([61d28cc](https://github.com/sunggun-yu/dnsq/commit/61d28cca3acf85f906871d7ef46a9c5b5ff7f818))

## [1.0.2](https://github.com/sunggun-yu/dnsq/compare/v1.0.1...v1.0.2) (2024-07-10)


### Bug Fixes

* simply run server from cli sub-command ([037d7c5](https://github.com/sunggun-yu/dnsq/commit/037d7c5ad897871203ea11d3ffee6a3e71c91e74))

## [1.0.1](https://github.com/sunggun-yu/dnsq/compare/v1.0.0...v1.0.1) (2024-07-10)


### Bug Fixes

* version and usage ([2bad8af](https://github.com/sunggun-yu/dnsq/commit/2bad8afc07a0965233ddf2b27fafe39b6c1a54be))

## 1.0.0 (2024-07-10)


### Features

* init features ([4364150](https://github.com/sunggun-yu/dnsq/commit/4364150b15f8abdccdac75aa22c5640a634a4985))
