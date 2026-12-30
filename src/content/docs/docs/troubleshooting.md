---
title: Troubleshooting
description: Fix common connection, sign-in, and notification problems in Agent Console.
sidebar:
  order: 8
---

## Check the host's status

Open the **Hosts** menu and tap the host. Under **Connection**, the app shows why the last
attempt failed. Fix that, then tap **Reconnect**. If it says **Not Signed In**, sign in under
**Accounts**.

A session that can't open tells you why, and opens by itself once the problem is fixed.

When you add a host, the app tries to connect first. If it can't, it tells you why, and you
can still **Save Anyway**.

## Direct connections

**Couldn't reach a server at this address.** or **The connection timed out.**

- Check that the host is running and the machine is awake.
- By default, hosts only accept connections from the same machine. Start the host so it
  listens on your network, and use the machine's LAN or VPN address in the URL, not
  `localhost`, `127.0.0.1`, or `0.0.0.0`.
- Your iPhone or iPad must be able to reach that address, on the same network or through a
  VPN. Guest and public Wi-Fi networks often block this.
- Make sure the machine's firewall allows the host.
- Allow Agent Console in **Settings → Privacy & Security → Local Network** on your iPhone or
  iPad.
- If the host uses a new port or token each time it starts, the saved URL stops working after
  a restart. Give it a fixed port and token, or use a [cloud tunnel](../connections/#cloud-tunnel).

**The host denied access.**

The connection token is missing or wrong. Delete the host and add it again with the full URL
the host prints, including everything after `?`.

**Connected, but this doesn't look like an agent host.**

Something answered, but it isn't an agent host. Check the port. If there's a proxy in front
of the host, make sure it forwards WebSocket connections.

**The agent host supports AHP …, but this app supports AHP …**

The host and the app have no protocol version in common. Update whichever is older. See
[Agent Host Protocol](../agent-host-protocol/).

## Cloud tunnels

**No Tunnels Found**

The app shows tunnels owned by the account you signed in with. Use the same account the host
used to create its tunnel, and make sure the host has started it. Your host's
[setup guide](../overview/#setup-guides) has the commands.

**A tunnel is listed as offline**

Nothing is serving the tunnel right now. Start the host again and keep it running.

**No AHP agent host found on any port**

The tunnel is up, but there's no agent host behind it. Pick the tunnel your agent host
created; other tunnels are under **Other Tunnels**.

**Tunnel API error: …** on a saved host

The tunnel may have been deleted or renamed. Delete the host and add the tunnel again.

## Starting a session

**No agents available. The host may require authentication.**

Sign in from the **Hosts** menu first. If there's nothing to sign in to, the host has no
agents set up; check its setup on the machine.

## Notifications don't arrive

- Make sure **Notifications** is on in **Settings → Hosts → [host]**, and that iOS allows
  notifications for Agent Console. If there's no switch, the host doesn't support
  notifications.
- Notifications come from the host, so it must be running and online. It also decides which
  events to send.
- You won't get a banner for the session you have open.
- If notifications stop after you haven't opened the app for a while, open it to turn them
  back on.

See [Notifications](../webhooks-and-notifications/) for how they work.

## Still stuck

Ask in [Feedback](https://github.com/Qusic/agent-console/discussions) and include the message
the app shows. You can also share logs from **Settings → Diagnostics**.
