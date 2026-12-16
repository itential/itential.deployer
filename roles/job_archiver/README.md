# Role: job_archiver

Installs and configures the Itential [job archiver](https://github.com/itential/job-and-task-archiver)
(`itential-job-archiver`) on a VM and runs it every day from cron.

The archiver connects straight to MongoDB. It finds jobs that completed, were canceled or ended in
error more than N days ago, exports them with their tasks and job data to JSONL files, and can then
delete them from MongoDB. This keeps the `jobs`, `tasks` and `job_data` collections from growing
without bound.

## What the role does

1. Creates the `archiver` user and group and the config, data and log directories.
2. Installs `tar`, `flock` (util-linux) and `cronie`, then installs the release binary (downloaded
   from GitHub, or copied from the control node for offline installs).
3. Writes `/etc/archiver/archiver.yaml` (mode 0640, it holds the MongoDB credentials) and the
   wrapper script `/usr/local/sbin/run-archiver`.
4. Adds `/etc/cron.d/archiver`, which runs the wrapper daily at 02:00 as the `archiver` user.

Each run of the wrapper:

- exports to `/var/lib/archiver/runs/<timestamp>/`, then packs it into `<timestamp>.tar.gz` and
  removes the directory;
- keeps the export if the archiver fails, so nothing that was already deleted is lost;
- skips itself when another run is still going, and leaves nothing behind when no jobs matched;
- removes exports older than `job_archiver_export_retention_days`.

## Defaults worth knowing

| Setting | Default | Meaning |
|---------|---------|---------|
| `job_archiver_cutoff_days` | `30` | Archive jobs that ended more than this many days ago |
| `job_archiver_export_enabled` | `true` | Export the archived records as JSONL, packed as tar.gz |
| `job_archiver_delete_enabled` | `false` | Also delete the archived records from MongoDB |
| `job_archiver_schedule_hour` / `_minute` | `2` / `0` | Daily start time (target's local time) |

`job_archiver_delete_enabled` is off so that nothing is removed until you have looked at a few
exports. Set it to `true` to actually shrink the database.

## Requirements

- Run it on **one host only**, usually one Platform host, in the `job_archiver` inventory group. Two
  hosts would export and delete the same jobs.
- The host must reach MongoDB. The account in `job_archiver_mongo_user` needs to read the job
  collections and, when deleting, remove documents from them.
- Red Hat family OS (the same as the rest of the collection).

## Variables

### Install

| Variable | Default | Purpose |
|----------|---------|---------|
| `job_archiver_version` | `v1.3.0` | Release tag to install |
| `job_archiver_arch` | from `ansible_architecture` | `amd64` or `arm64` |
| `job_archiver_download_url` | GitHub release asset | Where the binary comes from |
| `job_archiver_checksum` | `""` | Optional `sha256:<hash>` of the binary (releases publish none) |
| `job_archiver_offline_binary_src` | `<offline_control_node_root>/job_archiver/itential-job-archiver-linux-<arch>` | Binary on the control node for offline installs |
| `job_archiver_install_path` | `/usr/local/bin/itential-job-archiver` | Symlink to the versioned binary |
| `job_archiver_packages` | `tar`, `util-linux`, `cronie` | OS packages (skipped offline) |
| `job_archiver_user` / `job_archiver_group` | `archiver` | OS account that runs the archiver |
| `job_archiver_config_dir` | `/etc/archiver` | Configuration |
| `job_archiver_data_dir` | `/var/lib/archiver` | Working directory and lock file |
| `job_archiver_log_dir` | `/var/log/archiver` | The archiver's own rotating log |
| `job_archiver_wrapper_path` | `/usr/local/sbin/run-archiver` | Script cron runs |

### Archive

| Variable | Default | Purpose |
|----------|---------|---------|
| `job_archiver_cutoff_days` | `30` | Age threshold in days |
| `job_archiver_ignore_error_jobs` | `false` | Leave jobs in `error` status alone |
| `job_archiver_export_enabled` | `true` | Export to JSONL |
| `job_archiver_delete_enabled` | `false` | Delete after export |
| `job_archiver_batch_size` | `500` | Documents per batch |
| `job_archiver_batch_delay_ms` | `250` | Pause between batches |
| `job_archiver_read_preference` | `secondaryPreferred` | Keeps the export off the primary |
| `job_archiver_export_dir` | `/var/lib/archiver/runs` | Where each run is written |
| `job_archiver_compress_export` | `true` | Pack each run into a tar.gz |
| `job_archiver_export_retention_days` | `30` | Delete exports older than this; `0` keeps them |
| `job_archiver_log_*` | see defaults | Log file name, size, backups, age and compression |

### Schedule

| Variable | Default | Purpose |
|----------|---------|---------|
| `job_archiver_schedule_enabled` | `true` | Manage the cron entry (`false` removes it) |
| `job_archiver_schedule_hour` | `"2"` | Hour of the daily run |
| `job_archiver_schedule_minute` | `"0"` | Minute of the daily run |
| `job_archiver_cron_file` | `archiver` | File name under `/etc/cron.d` |

### MongoDB

Each value follows the matching `platform_mongo_*` variable when the host is also a Platform host,
so a Platform host needs no settings here.

| Variable | Follows | Purpose |
|----------|---------|---------|
| `job_archiver_mongo_url` | `platform_mongo_url` | Connection string, without credentials |
| `job_archiver_mongo_db_name` | `platform_mongo_db_name` | Database with the job collections |
| `job_archiver_mongo_auth_enabled` | `platform_mongo_auth_enabled` | Use a username and password |
| `job_archiver_mongo_user` | `platform_mongo_user` | Account name |
| `job_archiver_mongo_password` | `platform_mongo_password` | Account password |
| `job_archiver_mongo_auth_db` | `platform_mongo_auth_db` | Authentication database (`authSource`) |
| `job_archiver_mongo_tls_enabled` | `platform_mongo_tls_enabled` | Use the CA below. Set `false` for Atlas `mongodb+srv://` |
| `job_archiver_mongo_tls_ca_file` | n/a | CA path on the target (`/etc/archiver/mongodb-ca.crt`) |
| `job_archiver_mongo_tls_ca_src` | `platform_mongodb_pki_src_dir` | CA on the control node to copy to the target |
| `job_archiver_mongo_tls_skip_verify` | n/a | Skip server certificate verification. Insecure |

Credentials are URL-encoded into the connection string by the role; do not put them in
`job_archiver_mongo_url` (the role refuses it).

## Running it by hand

```bash
sudo -u archiver /usr/local/sbin/run-archiver          # same as cron
sudo -u archiver itential-job-archiver --config /etc/archiver/archiver.yaml \
  --export=false --delete=false --output-dir /tmp/x    # only count what would be archived
```

See `docs/job_archiver_guide.md` for installation, tuning and reclaiming disk space.
