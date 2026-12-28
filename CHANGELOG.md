# Changelog

## 2.8.0

- [`Github issue #514`][#514] `django_app_docker` now supports memory limits on the flower and redis containers, with `django_app_docker_flower_memory_limit`, `django_app_docker_redis_memory_limit` and their `_memory_swap_limit` counterparts. The default is `0` (unlimited), as before.

[#514]: https://github.com/maykinmedia/open-forms-deployment/issues/514

## 2.7.0

- `django_app_docker` now has `django_app_docker_celery_beat_extra_env` to set environment variables on the celery beat
  container only, e.g. `OTEL_SDK_DISABLED: "true"`. They override the same variables in the `.env` file.

## 2.6.0

- [`Taiga #1788`][#1788] Added support for [Mailpit](https://mailpit.axllent.org/) running in a container per environment.
  The web UI is available at https://environment/\_mailpit/.
  With `django_app_docker_state: absent` the mailpit container is removed too; the `<prefix>-mailpit` volume is
  left to the calling playbook, like the other volumes.

[#1788]: https://taiga.maykinmedia.nl/project/maykin-intranet/issue/1788

## 2.5.3

- `django_app_docker` now sets the volume permissions before starting the containers. On a first deploy the
  fresh, root-owned volumes made containers running as non-root crash on startup. Not anymore!
- `django_app_docker` no longer hands out host ports that existing containers have reserved, including stopped
  or crash-looping ones. Before, flower could take the port of a crashed web container, so the next deploy
  failed with "port is already allocated".
- `django_app_docker_port_range` and `theme_assets_docker_port_range` now include their `end` port. Before, the
  last port of the range was never handed out.

## 2.5.2

- [`Taiga #1750`][#1750] `django_app_docker` (web replicas and flower) and `theme_assets_docker` now give an existing
  container without a fixed host port a newly allocated port, instead of copying the empty port to every redeploy.
  Without a fixed port docker picks a random port on every start, so after a restart nginx pointed to the wrong port.

[#1750]: https://taiga.maykinmedia.nl/project/maykin-intranet/issue/1750

## 2.5.1

- [`Taiga #1551`][#1551] Improvements to the portlock mechanism.
- [`Taiga #1568`][#1568] Removed ansible variables from task names in django\_app\_docker and docker\_app roles.

[#1551]: https://taiga.maykinmedia.nl/project/maykin-intranet/issue/1551
[#1568]: https://taiga.maykinmedia.nl/project/maykin-intranet/issue/1568

## 2.5.0 (2026-09-01)

- [`Taiga #1551`][#1551] Added a fix for the free host-port allocation on concurrent uses of the `django_app_docker` and `theme_assets_docker` roles issue. That is: the creation of a lock file on the server, forcing concurrent runs to be executed one after the other, so they can no longer select the same port for two different new containers. To avoid an eternal lock file after a crash, we check for its age. If it is older than 30 minutes, it is considered stale and deleted, so we never get stuck.

[#1551]: https://taiga.maykinmedia.nl/project/maykin-intranet/issue/1551

## 2.4.1 (2026-08-17)

- [`Taiga #1176`][#1176] Added a group to the config file because else it could not be read.

## 2.4.0 (2026-08-10)

- [`Taiga #1176`][#1176] Added `otelcollector_per_customer_env` role, deploying a per-customer environment OTel collector that scrapes
  redis & flower metrics and forwards them to a central OTel collector.
  
[#1176]: https://taiga.maykinmedia.nl/project/maykin-intranet/issue/1176
## 2.3.0 (2026-07-14)

- [Taiga #1298 (https://taiga.maykinmedia.nl/project/maykin-intranet/issue/1298)] Adding inventory intranet plugin

## 2.2.0 (2026-04-29)

- [#73] Added `django_app_docker_default_env` variable

## 2.1.0 (2026-02-09)

- The version of Ansible has been bumped from 11.4.0 to 13.2.0.

## 2.0.4 (2025-11-05)

Improvements:

* [#57] Added testing with Molecule for roles nginx, and app_db.

Fixes:

* [#60] Fix notify handler reference
* [#61] Added variables `django_app_docker_logfile_size` and `django_app_docker_logfile_nr` to role `django_app_docker` to control the maximum size and the maximum number of log files per container of Django applications.

Maintenance:

* Bumped setuptools from `78.1.0` to `78.1.1`.

## 2.0.3 (2025-06-11)

- Fixed undefined variable in volumes: in the `volumes_permissions | Set volume permissions` play, the `item` variable was no longer defined, because the `loop_var` in the play that registers `_django_app_docker_volumes` was renamed to `django_app_docker_volume`. This apparently affects the resulting dict.

## 2.0.2 (2025-05-28)

- Fixed undefined variables in the templates used by the `django_app_docker` role.
- Fixed invalid linux group name in the `django_app_docker` role.

## 2.0.1 (2025-05-22)

- Fixed some syntax errors in the `docker_app` role.

## 2.0.0

- Fixed linter warnings
- Deleted roles `django_app_k8s` and `nlx_k8s`.
- Added roles `docker_app` and `theme_assets_docker`
- Renamed `app_database` to `app_db`.
