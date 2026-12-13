# Xray VPN Server

Installs Xray on a Linux host with systemd, configures VLESS users and inbounds,
and prints client URLs. The role restarts Xray on each run and enables a daily
restart at 04:00 server time.

## Installation

```bash
ansible-galaxy role install bestiancode.xray_vpn_server
```

For TLS on Xray itself, provision the certificate and key first. The role copies
them from `/etc/letsencrypt/live/<xray_ssl_name>/` when Xray starts.
[bestiancode.nginx_ssl](https://galaxy.ansible.com/ui/repo/published/bestiancode/nginx_ssl/)
can provision these certificates.

## Usage

This example serves VLESS over WebSocket and TLS on port 8443. Generate a UUID
with `uuidgen` for each user and override the built-in example users.

```yaml
- hosts: vpn
  become: true
  roles:
    - role: bestiancode.xray_vpn_server
      vars:
        xray_dns_name: vpn.example.com
        xray_port: 8443
        xray_users:
          - uid: REPLACE_WITH_GENERATED_UUID
            name: alice
```

The default WebSocket path is `/maps`. To deploy only extra inbounds, omit
`xray_port` and configure `xray_extra_inbounds`. See
[defaults/main.yml](defaults/main.yml) for examples of WebSocket behind a TLS
proxy, direct TLS, and TCP with REALITY. For proxied inbounds, `port` is the
Xray listener and `external_port` is the port advertised in client URLs.
Configure the proxy separately.

## AmneziaVPN on Android

For extra WebSocket inbounds, set `xray_amnezia_ingress_group` to the inventory
group containing the public entry hosts. The role matches the public DNS name
to a host's `xray_proxy_dns_name` and uses that host's `ansible_host` as the
dial address. You can also set `amnezia_address` on an individual inbound.

When the dial address differs from the public name, the role prints a second
URL marked `-Amnezia`. TLS SNI and WebSocket Host use the public name so they
survive the hostname-to-IP substitution in affected Android clients.
[AmneziaVPN issue #3091](https://github.com/amnezia-vpn/amnezia-client/issues/3091)
