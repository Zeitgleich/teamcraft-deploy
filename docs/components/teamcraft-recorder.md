# TeamCraft recorder bot

Optional, off by default. The recorder bot records the calls of the conversations its bot account is a
member of and posts each recording, encrypted, into the call's conversation. It is a headless TeamCraft
client with its own bot account and device, like the [integration bridge](teamcraft-bridge.md) and the
[notetaker](teamcraft-notetaker.md). Rootless as `tc-recorder`; it **listens on no port**: it connects out
to the server and the SFU (QUIC/UDP). What it does in detail: `docs/e2ee.md` §8.3, `docs/admin.md` §3.13
and `docs/operations.md` ("Recorder bot") in the TeamCraft repository. One instance per bot account.

## Before you turn it on

**Privacy.** The recorder is a participant of the call, with the call's keys:

- **Whoever controls this host can listen to the calls the recorder records, and can read what it
  holds.** It keeps the bot's keys, the keys of the calls it joins and the content keys of its
  conversations. Someone who takes over the host (or its root account, or `tc-recorder`) can listen in.
  Run it **only on a machine you trust like the people's own devices**, not next to the server on an
  untrusted VPS.
- **Recordings stay on this host** until they are posted: the sealed takes of calls being recorded
  (unreadable without the key the process holds) and the decrypted copies waiting for their upload
  (deleted once uploaded), both in volumes only the bot can read. The posted recording is a message
  like any other and follows the conversation's retention.
- **Everybody in the call sees it**: a banner, the changed encryption badge and a tone while it records.
  Where the policy asks everybody for consent, it records only the voices of those who allowed it.
  Recording non-public speech needs a legal basis and usually everybody's consent (in Germany § 201
  StGB), and a works council usually has a say (§ 87 (1) no. 6 BetrVG). Tell people before they join.

## Setup

1. **Admin console → Integrations** (or `POST /api/v1/admin/bots`): create a bot with a name people
   recognize, such as "Recorder". Its token (`tcb_...`) is shown once.
2. Put it in the sops file ([../configuring.md](../configuring.md#secrets)) as `recorder_bot_token`. It
   can't be generated; the database key (`recorder_store_key`) and the recovery passphrase of the bot's
   backup key (`recorder_passphrase`) are.
3. Turn the role on and deploy once:

   ```yaml
   # inventory/host_vars/chat.example.com/vars.yml
   teamcraft_recorder_enabled: true
   ```

   `just install-all` (or `just install-component teamcraft-recorder`). On its first start the bot
   enrolls its device and backs up its keys with `recorder_passphrase`; there is nothing to confirm by
   hand. Until the policy names it, it runs idle and joins nothing.
4. **Administration → Security → Call recording** (owners sign it): pick the bot account as the
   "Recorder bot" with a mode that lets it record. Whether the bot may record at all and the longest
   recording come from this signed policy, not from the playbook.
5. Add the bot to the channels whose calls must be recorded (**Channel settings → Integrations**). It can
   only join calls of conversations it is a member of, and must be in before the call starts.

Steps 1, 4 and 5 happen in the app and can't be automated by the playbook.

## Checking it by hand

With the policy naming the bot, start a call in a channel the bot is in from two apps:

1. Within a few seconds both show "Recorded by" with the bot's name and play the tone; the record buttons
   are disabled under `recorder_bot_only` and say why.
2. Leave the call from both. About `teamcraft_recorder_alone_timeout_secs` later the bot leaves, and a
   message "Recording of the call (… min)" with an Ogg file appears in the channel; it plays both voices.
3. The audit log shows the bot's "Call recording started" and "stopped".
4. Turn the policy off during a call: the bot stops recording and leaves at once.

On the host, `just self-check` checks that the service is active; the container's own health is
`podman healthcheck run teamcraft-recorder` as `tc-recorder`. Logs name conversations and calls, never
what was said or a file's name: `journalctl --user -u teamcraft-recorder` as `tc-recorder`.

## Settings

| Setting                                      | Default                                           | Meaning                                                                 |
|----------------------------------------------|---------------------------------------------------|-------------------------------------------------------------------------|
| `teamcraft_recorder_enabled`                 | `false`                                           | run the recorder bot                                                    |
| `teamcraft_recorder_image`                   | `ghcr.io/zeitgleich/teamcraft-recorder:<version>` | image (follows `teamcraft_version`)                                     |
| `teamcraft_recorder_server_url`              | `https://<teamcraft_domain>`                      | the server the bot signs in to                                          |
| `teamcraft_recorder_device_name`             | `<teamcraft_domain> recorder`                     | the bot's device name                                                   |
| `teamcraft_recorder_memory`                  | `1g`                                              | memory limit                                                            |
| `teamcraft_recorder_log_filter`              | `info`                                            | `RUST_LOG`                                                              |
| `teamcraft_recorder_min_free_mib`            | `1024`                                            | a take doesn't start with less free space than this (the conversation is told instead) |
| `teamcraft_recorder_language`                | `en`                                              | language of what the bot posts (`de` or `en`)                           |
| `teamcraft_recorder_alone_timeout_secs`      | `60`                                              | it leaves a call where nobody else has been for this long, and posts what it has |
| `teamcraft_recorder_join_timeout_secs`       | `60`                                              | it gives up joining a call whose keys it hasn't got after this long     |
| `teamcraft_recorder_unconfirmed_notice_secs` | `30`                                              | it stops recording when the server hasn't confirmed its notice for this long |
| `teamcraft_recorder_consent_wait_secs`       | `120`                                             | where the policy asks for consent: the wait for every answer; then it records without those who haven't answered |
| `teamcraft_recorder_shutdown_drain_secs`     | `30`                                              | at a stop or restart, calls in progress get this long to finish their takes |
| `teamcraft_recorder_health_max_age_secs`     | `120`                                             | the health check fails when the liveness file is older (at least 30)    |
| `teamcraft_recorder_backup_enabled`          | `backups_enabled`                                 | copy the bot's database nightly (below)                                 |

The length of a take, and whether the bot records at all, are the owner-signed workspace policy, so the
server can't change them.

## Image, health and updates

The image is `ghcr.io/zeitgleich/teamcraft-recorder`, tagged like the server, so it follows
`teamcraft_version`: `just update` and `just install-all` move it with the rest, and a changed image or
configuration restarts it. On a stop (SIGTERM) it stops recording (everybody is told), finishes the takes
and queues them, within `teamcraft_recorder_shutdown_drain_secs`; their uploads go on at the next start. A
crash or a kill loses the take being recorded (its key was only in memory); the bot then rejoins a call
still running and the conversation is told that a part is missing. The image is published from the
TeamCraft release that added the recorder bot on; with an older `teamcraft_version` there is no image to
pull. Update it after the server and the SFU (docs/updating.md).

The container's health check is `teamcraft-recorder healthcheck`: with no port to probe, it reads a
liveness file the bot rewrites every 10 seconds (`recorder.alive`). The unit restarts the container when
it exits.

## Data, backups and recovery

Three podman volumes of `tc-recorder`, handed to the container's user and closed to everybody else (0700):

| Volume                          | Mounted at                                | Holds                                                                        |
|---------------------------------|-------------------------------------------|------------------------------------------------------------------------------|
| `teamcraft-recorder-data`       | `/var/lib/teamcraft-recorder`             | the database `recorder.db` (the bot's keys, its conversations; SQLCipher, encrypted with `recorder_store_key`) and the liveness file |
| `teamcraft-recorder-recordings` | `/var/lib/teamcraft-recorder/recordings`  | the sealed takes of calls being recorded, about 14 MB an hour each           |
| `teamcraft-recorder-uploads`    | `/var/lib/teamcraft-recorder/uploads`     | the decrypted copies waiting for their upload, deleted once uploaded         |

Give the recordings volume room for the calls you expect plus the uploads waiting while the server is
away; below `teamcraft_recorder_min_free_mib` a take doesn't start. `/var/lib/containers` is not
involved: rootless volumes live under `/home/tc-recorder/.local/share/containers/storage/volumes`, so
put that on the disk you want.

**Backups.** With `backups_enabled` the database volume is copied nightly (the schedule and retention of
the [backups](../backups.md)) as `recorder-<date>.tar` to `/srv/teamcraft/backups/recorder`, readable by
`tc-recorder` only; `just backup` does not run it, `just install-component teamcraft-recorder` sets it
up. The copy is still encrypted with `recorder_store_key`: keep that key and `recorder_passphrase` with
your secrets. The recordings and uploads are not copied (they are transient), and the off-site copy of
the backups does not take the recorder's files; copy that directory yourself if you want it elsewhere.

**Restore.** Stop the unit, then as `tc-recorder` (with `XDG_RUNTIME_DIR=/run/user/$(id -u)`):
`systemctl --user stop teamcraft-recorder`, `podman volume import teamcraft-recorder-data
/srv/teamcraft/backups/recorder/recorder-<date>.tar` (the volume must be empty: `podman volume rm`
first, then `just install-component teamcraft-recorder` recreates it), and start it again. **Without a
copy** the bot enrolls a new device and restores its keys from the server with `recorder_passphrase`;
what is lost is the take being recorded and the uploads not yet posted.

Disabling the role stops the bot and its backup timer and removes its unit; the volumes stay
([../uninstalling.md](../uninstalling.md)). Take the bot out of the call recording policy
(Administration → Security → Call recording) as well, and when you stop using it for good, delete the
volumes (the recordings and uploads hold call audio; the database keeps the messages of its
conversations like any device) and revoke the bot in the admin console.
