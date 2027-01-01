# Linux with systemd(-resolved)

`systemd-resolved` does not support wildcard static DNS records directly. Use `dnsmasq` to serve the `local.test` zone and configure `systemd-resolved` to route queries for that zone to it.

## 1. Configure `dnsmasq`

On Debian, Ubuntu and Linux Mint, install `dnsmasq` if needed:

```bash
sudo apt-get install dnsmasq
```

Ensure `systemd-resolved` is already active and used by the host resolver. On systems using its stub resolver, `/etc/resolv.conf` points to `/run/systemd/resolve/stub-resolv.conf`.

In `/etc/default/dnsmasq`, uncomment or set the following package-provided options:

```sh
IGNORE_RESOLVCONF=yes
DNSMASQ_EXCEPT="lo"
```

These prevent the package from using resolvconf-managed upstream configuration and registering this dedicated instance as the default system resolver. This also avoids the incompatible `resolvconf` compatibility call on hosts using NetworkManager without systemd-networkd.

Create `/etc/dnsmasq.d/local-test.conf`:

```ini
listen-address=127.0.0.1
port=5353
bind-interfaces

address=/local.test/127.0.0.1
address=/local.test/::1
no-resolv
```

Validate the configuration, enable the service and restart it to apply changes even if it is already running:

```bash
sudo dnsmasq --test
sudo systemctl enable dnsmasq
sudo systemctl restart dnsmasq
```

The `no-resolv` option intentionally disables reading upstream servers from resolv.conf. A warning about no upstream servers is expected for this dedicated instance.

## 2. Configure `systemd-resolved`

Create the drop-in directory if needed:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
```

Create `/etc/systemd/resolved.conf.d/local-test.conf`:

```ini
[Resolve]
DNS=127.0.0.1:5353
Domains=~local.test
```

Restart `systemd-resolved`:

```bash
sudo systemctl restart systemd-resolved
```

`~local.test` defines a **route-only domain**. Queries for `local.test` and its subdomains are routed to `dnsmasq`, while all other DNS queries continue to use the DNS servers provided by the network interfaces.

## 3. Verify the configuration

Check the resolver configuration:

```bash
resolvectl status
```

The global configuration should contain:

```text
Global
       DNS Servers: 127.0.0.1:5353
        DNS Domain: ~local.test
```

Test wildcard resolution:

```bash
resolvectl query foo.local.test
resolvectl query bar.baz.local.test
resolvectl query local.test
```

All three names should resolve to:

```text
127.0.0.1
::1
```

Verify external DNS resolution and inspect the service journal:

```bash
resolvectl query github.com
sudo journalctl -u dnsmasq -b --no-pager
```

The resulting DNS path is:

```text
application
    ↓
systemd-resolved
    ├── *.local.test → 127.0.0.1:5353 → dnsmasq → localhost
    └── everything else → regular interface DNS
```

The configuration is persistent across reboots.
