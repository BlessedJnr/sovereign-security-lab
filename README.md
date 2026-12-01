# `sovereign-security-lab`

Automated **Linux Hardening, Detection Engineering & Chaos Recovery Lab** built across a 2-VM isolated VirtualBox/KVM environment (`rocky-target` + `kali-analyst`).

## Planned Contents

- **`ansible/`** — Idempotent Ansible playbooks reproducing SSH hardening (`01-hardening.conf`), `firewalld` lockdown, SELinux enforcement, `auditd` rules, and `fail2ban`.
- **`auditd/`** — Kernel audit watch rules (`/etc/passwd`, `/etc/shadow`, `/etc/sudoers`, privileged execution).
- **`containers/`** — Rootless Podman service manifests (`--read-only`, `--cap-drop=ALL`, non-root UID, resource limits).
- **`detection/`** — Log shipping configs and detection rules for SSH brute-force bursts, privilege escalation, and unexpected outbound connections.
- **`recovery/`** — LUKS encrypted backup & verified chaos-restore scripts.
- **`verification/`** — Automated pass/fail security compliance audit script (Bash / `pytest`) validating `[ROCKY]` end-to-end.
- **`demos/`** — Demo walkthrough notes and media links (live attack → alert → automated block & verification).

## Lab Environment

- **Target (`[ROCKY]`):** Rocky Linux Minimal (`192.168.56.101`, Host-Only Adapter 2)
- **Control / Attacker (`[KALI]`):** Kali Linux (`192.168.56.102`, Host-Only Adapter 2)
