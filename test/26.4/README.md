# Java 26.4 chunk fixture

`paper-chunk.bin.gz` is carried from upstream PrismarineJS `prismarine-chunk` PR [#353](https://github.com/PrismarineJS/prismarine-chunk/pull/353). The upstream test identifies it as a captured Paper 26.4 chunk column and uses it to exercise block-resolution biome palettes and section serialization.

This fixture is protocol-level evidence for the shared 26.4 section layout. It does not record a Paper build number or server configuration, and it is not a capture from the official Vanilla 26.4.1 server. Keep those evidence scopes distinct when reporting acceptance.
