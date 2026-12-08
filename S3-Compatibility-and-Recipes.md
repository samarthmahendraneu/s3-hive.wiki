# S3 Compatibility and Recipes

S3-Hive is tested in CI against real external S3 clients:
- **AWS CLI v2** (`s3 mb`, `ls`, `cp`, multipart upload, `head-object`, HTTP 206 `--range`, server-side copy, `rm`, `rb`)
- **Rclone** (recursive upload/download, checksum verification, `purge`)
- **Restic** (encrypted `init`, `backup`, `check --read-data`, `restore`, including AWS `aws-chunked` / `STREAMING-AWS4-HMAC-SHA256-PAYLOAD`)

## AWS SDK v2 Checksum Env Var
Set `AWS_REQUEST_CHECKSUM_CALCULATION=when_required` for newer AWS SDK v2 clients.

## Cloud Witness (`--s3-witness` / `S3_HIVE_S3_WITNESS`)
Attach Cloudflare R2 or Backblaze B2 using the pipe-delimited spec:
```text
id|endpoint|bucket|access_key|secret_key|region|zone|prefix
```
Shards are encrypted (`AES-256-GCM`) and erasure-coded locally before touching the witness bucket.

See full copy-paste guides in [docs/recipes/](https://github.com/samarthmahendraneu/s3-hive/tree/main/docs/recipes).