# Job archiver guide

The `itential.deployer.job_archiver` playbook installs the Itential job archiver on a VM and runs it
every day. It exports old jobs, tasks and job data from MongoDB to compressed files and can remove
them from the database.

## Install

1. Pick **one** host to run it, usually a Platform host, and add it to the `job_archiver` group:

   ```yaml
   job_archiver:
     hosts:
       platform01.example.com:
   ```

2. Run the playbook:

   ```bash
   ansible-playbook itential.deployer.job_archiver -i <inventory>
   ```

A host that also runs Platform uses the same MongoDB settings as the Platform
(`platform_mongo_url`, `platform_mongo_user`, ...). For any other host, set the
`job_archiver_mongo_*` variables listed in the role README.

By default each run exports the jobs that ended more than 30 days ago to
`/var/lib/archiver/runs/<timestamp>.tar.gz` and **does not delete anything**. Look at a few exports,
then turn deletion on:

```yaml
job_archiver_delete_enabled: true
```

and run the playbook again.

## What a run produces

Inside each tar.gz, one JSONL file per collection (only collections that had matching documents):

```
jobs.jsonl  tasks.jsonl  job_data.jsonl  job_data.files.jsonl  job_data.chunks.jsonl  job-ids.json
```

`job-ids.json` lists the jobs that were selected. Restore a run by extracting it and importing the
files with `mongoimport --mode upsert`.

The archiver's log is `/var/log/archiver/archiver.log` (rotated by the archiver). The wrapper writes
its own progress lines to stdout, which cron mails to the `archiver` user when the host has a mail
setup. A failed run exits non-zero and keeps its export directory, so check for a directory in
`job_archiver_export_dir` that was not packed into a tar.gz.

## Common settings

| Goal | Variables |
|------|-----------|
| Keep jobs longer | `job_archiver_cutoff_days: 60` |
| Run at a different time | `job_archiver_schedule_hour: "3"`, `job_archiver_schedule_minute: "30"` |
| Keep exports on another disk | `job_archiver_export_dir: /mnt/archive/job-exports` |
| Do not keep exports (delete only) | `job_archiver_export_enabled: false`, `job_archiver_delete_enabled: true` |
| Lower the load on MongoDB | smaller `job_archiver_batch_size`, larger `job_archiver_batch_delay_ms` |
| Keep exports forever | `job_archiver_export_retention_days: 0` |
| MongoDB on Atlas | `job_archiver_mongo_tls_enabled: false` and a `mongodb+srv://` URL |
| Custom CA | `job_archiver_mongo_tls_ca_src: /path/on/control/node/ca.crt` |

## Offline installs

With `offline_install_enabled: true` the role copies the binary from the control node instead of
downloading it. Place the release asset at
`{{ offline_control_node_root }}/job_archiver/itential-job-archiver-linux-<amd64|arm64>`
(default `playbooks/files/job_archiver/...`) before running the playbook. The OS packages
(`tar`, `util-linux`, `cronie`) must already be on the host.

## Notes

- Deleting documents does not shrink MongoDB's data files. Space is reused by new data; to return
  it to the OS, resync a replica set member or run `compact` on the collections.
- Only one archiver run is active at a time. A run that starts while another is going exits
  quietly.
- If SELinux is enforcing, check that the cron job can write to `/var/lib/archiver` and
  `/var/log/archiver` (`ausearch -m avc -ts recent`). The role does not change SELinux policy.
