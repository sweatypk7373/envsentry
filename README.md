# EnvSentry

A local-only secret hygiene scanner. It walks a project, flags likely secret-bearing files and suspicious assignments, and **never prints matched values**. It does not upload files or contact a service.

## Build / run
```sh
cargo build --release
cargo run -- /path/to/project
```
Skips .git, target, node_modules and vendor directories. Reports file paths, line numbers and rule names only. Treat findings as leads for manual review; pattern matching can produce false positives and cannot prove a repository is safe.
