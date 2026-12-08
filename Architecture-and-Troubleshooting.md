# Architecture and Troubleshooting

## Core Design
- **Erasure Coding**: Default `RS(6,4)` over `GF(2^8)` with 4 MiB stripes (`1.67x` space overhead, survives 4 simultaneous node or drive losses).
- **Privacy Lanes**: `Common` (shared swarm), `PrivateVault` (16-word 128-bit Argon2id + AES-256-GCM before sharding), and `LocalOnly`.
- **NAT Traversal**: `iroh 1.6` QUIC v2 hole-punching (`ALPN: s3-hive/p2p/2`).
- **Verification**: Run `./scripts/bench_and_chaos.sh` locally to test throughput, 4/10 node crash survival, and 2-shard on-disk bit-rot healing.

## Common Fixes
- **Server refuses to bind `0.0.0.0:9000`**: Set explicit non-default `S3_HIVE_ACCESS_KEY`, `S3_HIVE_SECRET_KEY`, and `S3_HIVE_CLUSTER_SECRET`.
- **Rclone `:s3,...:` fails on `http://`**: Use a named remote via `rclone config create s3hive s3 provider=Other ... force_path_style=true` instead.