## 1. Initial network enumeration

- [ ] Confirm the target scope and identify live hosts.
- [ ] Scan all TCP ports, then run version and default-script checks against discovered ports.
- [ ] Check UDP ports as time permits, prioritizing likely services and following up on any discoveries.
- [ ] Enumerate each service based on what the scan found; revisit it if new credentials or access become available.
- [ ] If progress stalls, validate the target, network route, tool syntax, and scan results; rescan selectively.

## 2. SMB, RPC, LDAP, and user discovery

- [ ] Check SMB for guest or anonymous access and enumerate available shares.
- [ ] Check RPC and LDAP for anonymous or unauthenticated information disclosure where supported.
- [ ] Use `enum4linux-ng` or focused protocol tools to gather domain, host, share, and user information.
- [ ] If permitted by the target, enumerate domain users with RID brute force or RPC. For example:

  ```bash
  nxc smb <target> -u '' -p '' --rid-brute
  rpcclient -U '%' <target> -c 'enumdomusers'
  ```

- [ ] Save discovered usernames and validate them with Kerbrute or another appropriate method.
- [ ] Note that anonymous enumeration is often disabled; a failed attempt does not mean the service has no useful authenticated data.

## 3. Credential-based AD checks

For every newly discovered username, password, or NTLM hash:

- [ ] Test AS-REP roasting once you have a username list. It can work without a valid password when an account has Kerberos pre-authentication disabled. Save and attempt to crack any returned hash offline.
- [ ] With valid domain credentials, check for Kerberoastable service accounts and attempt to crack captured hashes offline.
- [ ] Test the credentials against relevant services actually present: SMB, WinRM, RDP, LDAP, MSSQL, FTP, SSH, or others discovered during enumeration.
- [ ] Test password and hash authentication where the protocol and tool support it. Keep domain credentials distinct from local account credentials.
- [ ] Recheck accessible SMB shares for each account. Access can differ between users.
- [ ] Use password spraying only when it is in scope, with a small, deliberate set of likely passwords and awareness of lockout thresholds. Avoid indiscriminate brute force.

## 4. Windows foothold and host enumeration

After obtaining a shell:

- [ ] Identify the current user, groups, integrity level, and privileges:

  ```cmd
  whoami /all
  ```

- [ ] Check network configuration and listening ports:

  ```cmd
  ipconfig /all
  netstat -ano
  ```

- [ ] Review PowerShell history. In PowerShell, find the history path with `Get-PSReadLineOption` and inspect the file it reports.
- [ ] Search likely locations for credentials, configuration files, documents, and application data.
- [ ] Check user profiles, `AppData`, application directories, and Sticky Notes data when relevant.
- [ ] Search for interesting files, for example:

  ```powershell
  Get-ChildItem -Path C:\Users\ -Recurse -File -Force -Include *.doc,*.docx,*.txt,*.db,*.xml,*.config,*.ini -ErrorAction SilentlyContinue
  ```

- [ ] Inspect the Recycle Bin and other accessible locations for deleted or overlooked files; recovery is not guaranteed.
- [ ] For an unfamiliar executable, first inspect metadata and strings in a safe lab copy. If execution is necessary, understand its arguments and effects before running it.
- [ ] Enumerate local privilege escalation paths. Start with built-in checks such as `whoami /all`, then use tools such as PowerUp or winPEAS. Save output and review it methodically.
- [ ] Check listening services and determine whether a local service may be relevant to port forwarding.
- [ ] Consider whether privilege escalation is actually required for the next objective.

## 5. Active Directory attack-path review

- [ ] Run BloodHound collection when you have suitable domain credentials or a target-side foothold. Review shortest paths, object control, delegation, DCSync rights, and roasting opportunities.
- [ ] Recollect or refresh BloodHound data after gaining new credentials, privileges, or network access.
- [ ] Check certificate services and certificate-based attack paths with Certipy when AD CS is present (for example, `certipy find`).
- [ ] Revisit attack paths after every meaningful credential or privilege change.

## 6. Lateral movement and post-exploitation

- [ ] Re-enumerate services and shares on every newly accessible host and with every newly acquired account.
- [ ] Keep a credential ledger that records source, username, domain or local context, password/hash, and where it has been tested.
- [ ] Collect hashes only when you have the required authorization and privileges. Tools such as NetExec modules or Impacket may require local administrator, SYSTEM, or specific domain rights depending on the collection method.
- [ ] Store collected hashes securely and attempt offline cracking when appropriate; a hash is not automatically a plaintext password.
- [ ] Review any NetExec module (such as `lsassy`) before use. It may require elevated privileges and is not a general-purpose enumeration step.

## 7. Shares, name resolution, and relays

- [ ] Check whether writable shares contain scripts, configuration files, backups, or other useful data.
- [ ] Treat Responder or relay techniques as separate, conditional techniques: first verify the relevant network conditions, protocol protections, and authorization. A writable share alone does not mean it can be used to capture a hash.
- [ ] If the environment has multiple network adapters or subnets, record routes and reachable hosts. Set up an authorized pivot only when required, then route the appropriate tools through it.

## 8. Troubleshooting reverse shells

- [ ] Confirm the callback IP is reachable from the target. Use the target-facing interface or pivot address, not automatically the VPN or default interface address.
- [ ] Confirm a listener is running on the chosen port and that routing and firewall rules allow the callback in that direction.
- [ ] A locally open port does not guarantee the target can connect to it; check outbound filtering and pivot routes as well.
- [ ] If the shell fails, verify payload architecture, quoting, encoding, and the target command context before changing ports.
## Quick reminders

- New credentials mean new protocol tests, share checks, and possibly updated BloodHound data.
- Keep enumeration evidence and tool output; revisit it when a new clue changes the context.
- When stuck, verify assumptions, rescan selectively, and switch to another available path while respecting the exam or lab rules.