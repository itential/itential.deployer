# Role: job_archiver

## Purpose

Installs the Itential job archiver (`itential-job-archiver`, github.com/itential/job-and-task-archiver)
and runs it daily from cron. The archiver talks straight to MongoDB: it exports jobs older than
`job_archiver_cutoff_days` (with tasks and job data) to JSONL and optionally deletes them.

## Entry Point Tasks — main.yml

1. `validate-vars.yml` (always tagged) — checks numbers, schedule fields, that export or delete is on,
   MongoDB settings, no credentials inside `job_archiver_mongo_url`, offline binary and CA source files
2. `create-user.yml` (`job_archiver_user`) — `archiver` system user/group, config/data/export/log dirs
3. `install-archiver.yml` (`job_archiver_install`) — packages, release binary (download, or copy when
   offline) at `<install_path>-<version>` with a symlink at `job_archiver_install_path`
4. `configure-archiver.yml` (`job_archiver_configure`) — CA file, `archiver.yaml` (mode 0640, `no_log`),
   wrapper script `run-archiver`
5. `schedule-archiver.yml` (`job_archiver_schedule`) — `crond` service and `/etc/cron.d/<cron_file>`

## Design notes

- The MongoDB URI is built in `templates/archiver.yaml.j2`: credentials are URL-encoded (`/` too) and
  `authSource` is added when `job_archiver_mongo_auth_db` is set. The config holds the password, so
  the template task is `no_log` and the file is `0640 root:archiver`.
- `job_archiver_delete_enabled` defaults to `false` on purpose; the archiver never deletes unless asked.
- The wrapper (`run-archiver.sh.j2`) takes a lock, keeps the export when the archiver fails, packs a
  run into `<timestamp>.tar.gz` through a `.partial` file, and prunes old exports.
- MongoDB defaults follow `platform_mongo_*` when those are set for the host; role defaults of the
  platform role are not visible here, so users and passwords must come from the inventory.
- Run it on a single host (`job_archiver` group); two hosts would archive the same jobs.
