# NTLM Relay Attack & Detection Lab

A home lab demonstrating an NTLM relay attack in an Active Directory
environment, from initial setup to attack execution and mitigation.

## Overview

This lab shows how an attacker can capture an authentication attempt from a
privileged account and relay it to a server to gain unauthorized access,
without ever knowing the account password. The root cause is missing SMB
signing. The lab covers the full picture: environment setup, the attack, and
the defense that stops it.

## Lab Setup

| Host      | Role                          | IP           |
|-----------|-------------------------------|--------------|
| DC01      | Windows Server 2025 — AD DS, DNS, DHCP, GPO | 10.25.0.1  |
| DEV-PC-01 | Windows 10 — domain client    | 10.25.0.52   |
| Kali      | Attacker                      | 10.25.0.51   |

- **Domain:** luvixen.zrm
- **Network range:** 10.25.0.0/24

The domain controller runs Active Directory with DNS, DHCP and Group Policy
configured. DEV-PC-01 is a domain-joined workstation used to trigger the
authentication.

![Network diagram](images/network-scheme.png)

## Attack

The attack abuses the way Windows automatically authenticates when it tries to
reach a network path.

1. A malicious Windows shortcut (.lnk) is planted inside a shared folder. Its
   target references a UNC path whose host does not exist on the network.
2. When the administrator browses the share, Windows attempts to resolve that
   host and falls back to broadcast name resolution (LLMNR / NBT-NS).
3. Responder, running on the Kali host, answers the broadcast and impersonates
   the requested host, causing the administrator's machine to initiate NTLM
   authentication toward the attacker.
4. ntlmrelayx relays the captured NTLM authentication to DC01 over SMB in real
   time.
5. Because SMB signing is not enforced on the target, the server accepts the
   relayed authentication and grants the attacker an authenticated SMB session
   in the administrator's security context.
6. To demonstrate impact, a folder is created on the server directly from the
   relayed session, confirming write access under the compromised account.

![Attack diagram](images/ntlm-relay-attack-scheme.png)
![Rogue share](screenshots/rogue-share.png)
![Relay session on Kali](screenshots/kali-session.png)
![Proof folder created from Kali](screenshots/proof-kali.png)
![Proof folder visible on the server](screenshots/proof-server.png)

## Detection

The relayed authentication leaves traces in the Windows Security log on DC01:

- **Event 4624** — logon type 3 (network), using NTLM authentication, sourced
  from the attacker's IP rather than the expected host.
- **Event 4776** — NTLM credential validation on the domain controller.

> Note: a clean NTLM relay is hard to distinguish from legitimate traffic on
> logs alone, which is exactly why enforcing SMB signing matters more than
> detection.

## Mitigation

The attack is stopped by removing the conditions that make it possible:

- Enforce **SMB signing** on servers and clients.
- Disable **LLMNR** and **NBT-NS** via Group Policy to reduce name-resolution
  spoofing.
- Restrict **NTLM** usage where possible.

*Planned next step: enable SMB signing and re-run the same attack to confirm it
fails.*

## Lessons Learned

- The attack never required knowing a password — it reused a live
  authentication in transit.
- Default Windows settings trust network authentication more than they should.
- Prevention (SMB signing) is more reliable than trying to detect the relay
  after the fact.
