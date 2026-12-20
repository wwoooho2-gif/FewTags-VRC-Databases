# FewTags VRC databases

This public repository provides the shared local-tag database consumed by Larry's Tags.

## Database sources

- [`SharedLocalTags.json`](./SharedLocalTags.json) contains the owner-maintained shared local tags. Larry's Tags publishes updates here, and friends can download it without a GitHub token.
- The main FewTags database is maintained by [Fewdys/FewTags](https://github.com/Fewdys/FewTags) and is fetched directly from that upstream repository. It is not mirrored here.

The mod loads both sources and merges them with each player's local `LocallyTagged.txt` data.
