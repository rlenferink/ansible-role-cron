# cron Ansible role

This role describes the cron role, with which cron jobs can be created

## Role variables

* `cron_jobs`: Cron jobs that will be created (default = `{}`).

In addition to the above variables, variables ending in `__cron_jobs` will be merged.

See the [`defaults/main.yml`](./defaults/main.yml) for a more extensive description per variable.

## Examples

```yaml
# ansible/host_vars/node1/cron.yml
node1__cron_jobs:
  - name: cleanup-stale-podman-images
    state: present
    job: podman image prune --all --force
    user: podman
    group: podman
    schedule: # Execute every day at 05:00
      hour: "5"
      minute: "0"
```
