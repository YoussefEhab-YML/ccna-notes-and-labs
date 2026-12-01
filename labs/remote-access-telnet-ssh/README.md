# Remote Access Lab: Telnet to SSH

Practice remote access on a **private, isolated Packet Tracer topology**. Telnet is included only to observe an older, unencrypted method; use SSH for normal device administration.

## Objective

- Configure a router for basic remote access.
- Observe why Telnet does not protect credentials or commands in transit.
- Replace Telnet access with SSHv2 and verify the VTY configuration.

## Topology and addressing

```text
PC1 ---- SW1 ---- R1
```

Example addressing:

| Device | Interface | Address | Mask |
| --- | --- | --- | --- |
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | NIC | 192.168.1.10 | 255.255.255.0 |
| PC1 | Gateway |  | 192.168.1.1 |

Use the interface name available on your router model. Keep this exercise on an isolated lab network; do not expose Telnet to a real or shared network.

## 1. Configure IP connectivity

On R1:

```text
enable
configure terminal
hostname R1
interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
end
```

Set PC1 to `192.168.1.10/24` with gateway `192.168.1.1`, then confirm that it can ping R1.

## 2. Try Telnet in the isolated lab

Configure a temporary VTY password. Use a disposable lab password only:

```text
configure terminal
line vty 0 4
 password <LAB_ONLY_PASSWORD>
 login
 transport input telnet
end
```

From PC1, connect with `telnet 192.168.1.1`. If your simulator supports packet inspection, observe that Telnet does not encrypt the session. Do not reuse this password anywhere else.

## 3. Replace Telnet with SSH

From the router console or another trusted management session, configure a local account and SSHv2. Replace placeholders locally; never commit a real password.

```text
configure terminal
hostname R1
ip domain name lab.local
username <LAB_USER> privilege 15 secret <LAB_ONLY_PASSWORD>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
end
```

The exact RSA key command and supported key size vary by IOS/IOS XE platform and simulator. Follow the device prompt or its documentation if this syntax is unavailable. Check and configure every VTY line present on the device; the range may differ from `0 4`.

## 4. Verify

From PC1, connect using SSH:

```text
ssh -l <LAB_USER> 192.168.1.1
```

On R1, check the SSH and VTY settings:

```text
show ip ssh
show running-config | section line vty
show users
```

Confirm SSH version 2 is active and VTY permits SSH only. Test a new SSH session before ending the console or trusted session. Telnet should no longer be accepted.

## What to record

- Any command differences for your router model or simulator.
- Verification output and any errors you resolved.
- What the packet inspection showed about Telnet compared with SSH.

## Safety

This is a learning lab. Do not use real credentials, publish secrets, or enable Telnet on a network you do not control. For real administration, prefer SSH and restrict management access to trusted hosts or a management network.
