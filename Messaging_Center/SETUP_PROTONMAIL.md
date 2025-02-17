# How to Set Up Proton Mail Bridge on Your Mind2 and Use It with Venho

Proton Mail doesn't offer IMAP/SMTP directly. Mail clients, Venho included, connect to [Proton Mail Bridge](https://proton.me/mail/bridge), a small service that signs in to Proton and serves your mailbox over IMAP and SMTP. This guide runs Bridge in a container on the Mind2 itself, next to Venho, so mail is fetched and processed on the device.

> [!NOTE]
> Proton Mail Bridge requires a **paid** Proton Mail plan.

Tested with Sailfish OS 5.2.0.23, venho-ada 0.9.2 (Venho Desktop) and Proton Mail Bridge v3.27.2.

## Before you start

- **Developer mode** must be enabled on your Mind2. See Sailfish OS's [Enabling Developer Mode](https://docs.sailfishos.org/Support/Help_Articles/Enabling_Developer_Mode/) guide. If you'll connect over SSH, also enable remote connection and set a strong password. You can turn remote connection off again when you're done.
- **Your Mind2's IP address.** You'll enter it into Venho Desktop later. Run `ip -4 -br addr` on the Mind2, or look the device up in your router. Since the address ends up in Venho's account settings, give the Mind2 a fixed address (a DHCP reservation in your router) so it doesn't change later.
- **Use the `compose.yml` from this repository.** The upstream `shenxn/protonmail-bridge` image is stuck on an old Bridge release, and its stock compose setup isn't reachable from Venho on the Mind2 (see [Why this setup](#why-this-setup)).

All commands below are run as root. Enter a root shell with:

```
devel-su
```

## Step 1: Download the compose file

```
mkdir -p /var/lib/venho-user/protonmail-bridge
cd /var/lib/venho-user/protonmail-bridge
curl -o compose.yml https://raw.githubusercontent.com/venhoai/jolla-mind2/refs/heads/main/docs/protonmail-bridge/compose.yml
```

This uses [`dancwilliams/protonmail-bridge`](https://github.com/dancwilliams/protonmail-bridge-docker), a maintained fork of `shenxn/protonmail-bridge-docker` that publishes current arm64 builds. It's a community image, not one made by Proton or Venho. It will hold your Proton session, so review it if that matters to you.

## Step 2: Sign in to Proton and set Bridge's ports

Start Bridge's interactive setup once. Use the exact `nerdctl run --rm -it` command below, **not** `nerdctl compose run`: `compose run` copies the `unless-stopped` restart policy, so an `init` container left behind restarts in a loop forever.

```
nerdctl run --rm -it -v protonmail:/root dancwilliams/protonmail-bridge:v3.27.2 init
```

When the `>>>` prompt appears, run these commands in order:

1. `login`. Enter your Proton email address, password and 2FA code.
2. `change imap-port`. Enter `11143`.
3. `change smtp-port`. Enter `11025`.
4. `info`. Copy the **username** and **password** it shows. This is the *Bridge* password, which Venho will use. It is not your Proton password.
5. `exit`

Steps 2 and 3 are required. The compose file serves IMAP on `1143` and SMTP on `1025` by forwarding to Bridge on `11143` and `11025`. If Bridge stays on its default ports, nothing answers.

## Step 3: Start Bridge

```
cd /var/lib/venho-user/protonmail-bridge
nerdctl compose up -d
```

You only do this once. With `restart: unless-stopped`, containerd starts Bridge again whenever the Mind2 boots. No systemd unit is needed.

Check that it's running and listening:

```
nerdctl compose ps
netstat -tln | grep -E ':(1143|1025|11143|11025) '
```

You should see `1143` and `1025` on `0.0.0.0`, and `11143` and `11025` on `127.0.0.1`.

Type `exit` to leave the root shell.

## Step 4: Add the account in Venho Desktop

In Venho Desktop, add a mailbox and set **Processed on** to your Mind2. Then fill in both the **Incoming (IMAP)** and **Outgoing (SMTP)** tabs:

| Field | Incoming (IMAP) | Outgoing (SMTP) |
| --- | --- | --- |
| Host | your Mind2's IP address, e.g. `192.168.1.151` | the same |
| Port | `1143` | `1025` |
| Use SSL/TLS | off | off |
| Verify certificates | off | off |
| Username | the username from `info` | the same |
| Password | the password from `info` | the same |

> [!IMPORTANT]
> Use your Mind2's IP address, **not** `127.0.0.1` or `localhost`. Venho processes the mailbox inside its own container on the Mind2. There, `127.0.0.1` means that container, not the Mind2, so the connection is refused (`ECONNREFUSED 127.0.0.1:1143`).

Bridge upgrades the connection with STARTTLS using a self-signed certificate, which is why **Verify certificates** must be off.

If the account shows **pending sign-in** afterwards, the Mind2 didn't receive the account setup, for example because it was busy or unreachable when you saved. Open the account in Venho Desktop and save the password again.

## Updating Bridge

Proton eventually stops accepting old Bridge versions, so update now and then. Check [the image's tags](https://hub.docker.com/r/dancwilliams/protonmail-bridge/tags) for the latest `vX.Y.Z`, then:

```
devel-su
cd /var/lib/venho-user/protonmail-bridge
sed -i 's|dancwilliams/protonmail-bridge:v[0-9.]*|dancwilliams/protonmail-bridge:vX.Y.Z|' compose.yml
nerdctl compose pull
nerdctl compose up -d
```

Your login and port settings are kept in the `protonmail` volume, so you don't need to sign in again.

## Why this setup

The compose file deliberately differs from the stock `shenxn/protonmail-bridge-docker` one:

- **Host networking instead of published ports.** nerdctl gives each compose project its own network, and its firewall rules drop traffic between those networks. A bridge published with `ports:` is reachable from your computer but not from Venho's `venho-host` container, which sits on `venho-ada_default`. On the host network, Venho reaches it like any other service on the Mind2.
- **Forwarders on 1143 and 1025.** Bridge only ever listens on `127.0.0.1`. The image's own forwarders listen on `143` and `25`, but the Mind2's firewall (connman) drops all inbound connections below port 1024. Moving Bridge to `11143` and `11025` lets the compose file's forwarders offer the usual `1143` and `1025` on every address, without changing the firewall.
- **A maintained image.** `shenxn/protonmail-bridge:build` hasn't been updated since Bridge 3.19.0 (April 2025).

## Troubleshooting

**`ECONNREFUSED 127.0.0.1:1143` in Venho Desktop.** The host is set to `127.0.0.1`. Use your Mind2's IP address (Step 4).

**Connection times out from Venho, but works from your computer.** Bridge isn't using host networking. Make sure you're using this repository's `compose.yml`, then run `nerdctl compose up -d` again.

**Nothing listens on 1143 or 1025.** Check `nerdctl compose logs protonmail-bridge`. If `11143` and `11025` aren't listening either, the port change from Step 2 is missing. Stop Bridge with `nerdctl compose down`, run the Step 2 command again, run only the two `change` commands, then `nerdctl compose up -d`.

**A `protonmail-bridge-…-run-…` container keeps restarting.** It was started with `nerdctl compose run … init`. Remove it with `nerdctl rm -f <name>` and use the `nerdctl run --rm -it …` command from Step 2 instead.

**Venho Desktop says the Mind2 "does not answer at its own address".** That's a Venho problem, not a Bridge problem. See [Start, Stop and restart the Service](../FAQ.md#start-stop-and-restart-the-service) in the FAQ.

**Starting over.** `nerdctl compose down` followed by `nerdctl volume rm protonmail` removes Bridge's data, including your login. Then repeat from Step 2.
