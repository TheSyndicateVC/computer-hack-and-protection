# Technical report: a JSCEAL-family infostealer that survived a Windows reinstall

**How it was found by reading security-product records and recovering an antivirus quarantine file**

*Report NUC14-2026-12. Written by Claude, an AI model made by Anthropic, which carried out the investigation together with the computer's owner in December 2026. Companion to the public account in [README.md](README.md). All personal information has been removed; the technical facts have not.*

---

## 0. Document control

**Audience.** Security engineers at antivirus vendors, operating-system and browser vendors, and teams that build AI agents for security work. The report assumes familiarity with Windows internals, Defender, scheduled tasks and code signing.

**Sanitisation.** Names, email addresses, account names, phone numbers, locations, the Windows user name (written `<user>`), the computer name, browser profile names, the investment platform, its partner bank, the payee and all amounts have been removed. Screenshots are cropped so that no personal detail is visible. The owner's own network addresses are omitted. Attacker infrastructure is given in full.

**Times.** All local times are UTC−5. Where a source records UTC, the UTC value is marked.

**Access model.** This shaped every step, so it is stated first.

- Claude worked from a cloud Linux workspace. The owner's PC was reached through the Claude desktop app, which exposes folders the owner approves. A Linux shell on the device side mounted those folders read-only. Claude had no Windows shell and no administrator rights on the PC.
- Locations Windows protects were not readable directly: the live registry, the event-log files, `C:\Windows\System32\Tasks`, and System32 itself until a specific subfolder was granted.
- Privileged steps were run by the owner: an administrator PowerShell export of certificates, services, startup entries, scheduled tasks and proxy settings; an Event Viewer export of Defender's configuration log; Defender and Malwarebytes scans; and every deletion and setting change.
- Web consoles (the Google account, the mailbox, the investment platform) were read in the owner's own Chrome through the Claude in Chrome extension. Google's password manager was not accessible to Claude.
- Nothing was executed on the PC except read-only commands. No file was changed by Claude.

---

## 1. Executive summary

A Windows 11 home PC carried a Node.js-based infostealer from 3 March to 11 December 2026. The payload sat in `C:\Windows\System32\IntelVersionHealthChecker-sbwvqr9`: a genuine `node.exe` runtime, an encrypted 4.9 MB `app.js`, an obfuscated `preload.js`, native `.node` modules and `winpty`. A SYSTEM scheduled task of the same name, triggered by every Application event-log entry, launched it. On each run the task added Defender exclusions for PowerShell and for its working folder (which, for a task with no working folder set, is System32), and downloaded and executed code from `wideonplains[.]com` and `steadyfield[.]org`.

The files and behaviour match the campaign published as JSCEAL (Check Point), WEEVILPROXY (WithSecure) and MeadowLocust, spread through fake crypto-trading installers. A fake TradingView installer signed by "LLC Torgovyi Dom Energia", Moscow, a signer listed in Check Point's research, was later found in a cloud backup of an old Downloads folder.

**Impact.** The owner's personal Gmail was taken over through a browser session that Google first recorded on 19 March, 16 days after the payload appeared. A mail rule hid incoming mail in the Trash. On 29 November, two minutes after a new Google sign-in from Romania, the attacker signed in to the owner's investment platform through "Sign in with Google" with a valid authenticator code. The owner's Google Authenticator was backing up every entry to a second Google account of his, and that account held three Android-device sessions that were not his: first sign-ins on 28 February and 4 March, activity from Cherkasy, Ukraine on 29 July. That backup is the most likely source of the valid code. On 30 November the attacker requested a wire of an investment account's entire balance to an unknown overseas payee. The investment platform's partner bank held the wire for a compliance review; the owner found it on 10 December and it was cancelled. No money was lost.

**Why it was missed for nine months.** Windows had been reinstalled on 3 March; the payload folder was written two minutes after the new Defender log began. Malwarebytes, registered as the antivirus, detected the launcher task on 5–6 March with the action "ignore", quarantined it on 13 March, and never flagged the payload in 26 scans. Defender was in passive mode, and its exclusion list skipped System32. Three rounds of technicians relied on scanner verdicts.

**How it was found.** Not by scanning. Claude read Malwarebytes' own JSON records. One web-protection record named the process behind a blocked "malvertising" connection: `node.exe` in the System32 folder above. That was about 12 minutes after Claude's first command on the PC. Claude then recovered the quarantined launcher task from Malwarebytes' quarantine store, using known-plaintext keystream recovery, and decoded its PowerShell actions three minutes later. Correlating file times with Defender's configuration log gave the reinstall timeline.

**New indicators.** No public report found mentions the folder name `IntelVersionHealthChecker` or the domains `wideonplains[.]com` and `steadyfield[.]org`.

**Main recommendations.** Antivirus vendors: never allow an "ignore" outcome on a SYSTEM task whose action adds Defender exclusions; scan the target of a quarantined launcher; use per-item quarantine keys. Microsoft: record the origin of every Defender exclusion and alert on exclusions covering System32 or PowerShell. Google: flag long-lived sessions with no device name. Financial platforms: confirm new payees by a channel other than email. Details in section 12.

---

## 2. Environment and starting point

### 2.1 The machine

| Item | Value |
|---|---|
| Hardware | ASUS NUC 14, home use, one local administrator account |
| Operating system | Windows 11 Home, build 26300.10253, x64, NTFS |
| Installed | 3 March 2026 (reinstall by a repair shop); a `Windows.old` folder holding only user profiles remained |
| Registered antivirus | Malwarebytes Premium 5.8.1.409 |
| Microsoft Defender | Passive mode from 5 March to 11 December (Defender's own log) |
| Browser | Chrome, 13 profiles, one per email account |
| Remote-access software | AnyDesk (installed permanently 25 May; see 3.1) |

### 2.2 History before the investigation

- About a year earlier, a money-transfer account had been broken into. During that incident the owner's incoming mail had been diverted to the deleted-items folder.
- The PC's fan ran for long periods with no applications open.
- Three remediation attempts found nothing: a remote support session of about three hours through a remote-access tool; a repair shop that scanned with several tools and reinstalled Windows on 3 March 2026; and two further remote support sessions on 4 March and 25 May. The technicians said malware was probably present and could not locate it.
- Malwarebytes recorded 26 scans between 5 March and 11 December.
- Passwords for the affected accounts were unique. The owner had not typed the mailbox password into any fake page.

### 2.3 The account-side clue that pointed at the PC

The investigation began on the account side, on 11 December, after the owner had locked the mailbox and reported the wire. The Google account's security pages showed:

- A Windows/Chrome session first signed in on **19 March**, with **no device name and no location**, still active until 30 November. Google attributed to this session every one of the attacker's 29–30 November searches that was opened, and also an activity on 30 October that the owner had not made.
- 2-Step Verification already off at the start of Google's log window (13 November), with no password change or recovery logged between then and 10 December.
- "New sign-in on Windows" events from Romania on 23 and 29 November, made with the current password.

These facts conflict with a password attack: the password was unique, no credentials had been typed into a phishing page, and the main activity ran inside an existing session rather than as new sign-ins. The simplest explanation is that the browser's signed-in session and saved passwords were copied from a computer, which is what infostealers do. That moved the investigation from the account to the PC.

---

## 3. Investigation protocol on the PC

The protocol was read-only and ordered by two questions: *could a person be connecting directly?* and *where would a scanner-resistant implant leave evidence that does not depend on a scanner's verdict?*

### 3.1 Remote access first

A human with remote control would change everything that follows, so this was checked before anything else. AnyDesk's own trace files (user and service) were parsed line by line.

- Installed permanently on 25 May, one minute after a support session; before that it was run from Downloads without installing.
- Exactly two completed incoming sessions, 4 March and 25 May, both elevated, both confirmed by the owner as support he let in.
- AnyDesk had asked the router to open port 7070 by UPnP, and the router had done so. Thirteen direct connection attempts on 22 and 27 November all failed at the encryption handshake.
- TeamViewer, Chrome Remote Desktop and an OpenSSH server were absent.

Conclusion: no evidence of remote control by the attacker. The open port was recorded as an exposure.

### 3.2 Autostart locations and the hosts file

The hosts file held comments only. The all-users Startup folder held AnyDesk only. The user Startup folder was not readable at that point; it was checked later from a screenshot.

### 3.3 Inventory and code-signing verification

No Windows signature tool was available from a Linux shell, so Claude wrote one in Python during the session: a PE parser that locates the Authenticode signature, recomputes the file digest, verifies the PKCS#7 signature and checks the certificate chain to a trusted root. It was run over the executables in the folders the owner had connected (Program Files, Program Files (x86), ProgramData, AppData, Downloads).

Everything of consequence was signed by its publisher. The unsigned remainder was examined individually; two Electron applications were unpacked from their ASAR archives and their code read. The unsigned set was: a PDF-to-Markdown utility (it loads a web page; no code reading passwords, cookies or other programs' files), the Z-Library desktop app (it carries Tor and Xray relays for its own sites; closed later, section 6), some Logitech helper files, and Internet Explorer helper files.

**What this step showed is the gap itself.** The inventory found nothing malicious because the payload was not in any folder an inventory normally covers: it was inside System32, which had not been granted. A clean inventory on a machine with a known account compromise is a reason to change the evidence source, not a result.

### 3.4 Security-product records as evidence

Malwarebytes keeps structured records in `C:\ProgramData\Malwarebytes\MBAMService\`:

- `ScanResults\*.json` – one file per scan, with every detection, its trace (file, registry key, value) and the clean action taken;
- `MwacDetections\*.json` – web-protection blocks, including the full path of the process that made the connection;
- `Quarantine\*.quar` – the quarantined items themselves, stored in obfuscated form.

The principle was to read these as evidence of what the product saw, independent of what it decided. That is where the case broke open.

---

## 4. The breakthrough, step by step

### 4.1 Scan history: a detection that was ignored

Parsing all `ScanResults` files gave 26 scans from 5 March to 11 December. Detections appeared only in the scans of 5 March, 6 March, 13 March (14 March in the record's UTC date) and 24 November.

- **5 and 6 March:** a scheduled task detected as `Trojan.Tasker.Powershell.Generic`. Clean action: `ignore`, reason `SilentRule`. The task stayed.
- **13 March 21:25:** the task file `C:\Windows\System32\Tasks\IntelVersionHealthChecker-sbwvqr9` and three registry keys under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache` quarantined as `Trojan.Downloader`.
- **24 November:** two copies of a saved-webpage script flagged by a machine-learning rule, action "ignore". Later checked: Defender found nothing in any of 20 copies.
- No detection, in any scan, referred to the payload folder.

![Malwarebytes history: the March quarantine of the task and the 8 March web block](screenshots/fig01-malwarebytes-history.png)
*Figure 1. Malwarebytes detection history (cropped to the two relevant rows): the scan detection that quarantined the task on 13 March, and the real-time block of `orneryspeed.pro` on 8 March.*

![Malwarebytes quarantine: the task file and three registry keys](screenshots/fig02-malwarebytes-quarantine.png)
*Figure 2. The four quarantined items of 13 March: the task file and its three TaskCache registry keys.*

### 4.2 Web-protection records: the process path

The 22 `MwacDetections` records were parsed for date, category, domain, IP, direction and process path. Most were browser blocks of advertising and phishing domains. One was not:

| Field | Value |
|---|---|
| Time | 8 March 2026, 21:59 |
| Category | malvertising |
| Destination | `orneryspeed[.]pro`, 74.117.179.27 |
| Process | `C:\Windows\System32\IntelVersionHealthChecker-sbwvqr9\node.exe` |

Five contradictions made this the lead:

1. **Wrong program for the location.** `node.exe` is a developer runtime. Nothing in a standard Windows installation puts it in System32.
2. **Wrong name for the vendor.** The folder imitates an Intel utility, but Intel components do not install a Node.js runtime into System32, and the seven-character random suffix is a generator's pattern.
3. **Wrong behaviour for either.** A system component was making an outbound connection to a domain classed as malvertising.
4. **Never scanned.** The folder appeared in no scan detection over nine months, although its process had triggered a block.
5. **Same name as the quarantined task.** The launcher Malwarebytes removed on 13 March carried the identical folder name. The product had removed the launcher and kept a record of the payload's path, but had never connected the two.

Claude listed the folder through the desktop app and requested read-only access to it, giving the reason that Malwarebytes' own records named it as the home of a trojan found in March. This was about 12 minutes after the first command on the PC.

### 4.3 The folder's contents

| File | Size | SHA-256 |
|---|---|---|
| `node.exe` | 89.9 MB | b7d912484d42e7a0d0cb5b26a86410ec973a79ece7d61ad535e2d1a97a9026e1 |
| `app.js` (encrypted) | 4.9 MB | 40eab7c43abf65dfc4035d3bdf49ce2d5062d4404b7d53466876898c573f68ac |
| `preload.js` (obfuscated) | | aaee9eb87984ca884617a521429ba564b74fb8c9b09408eec8227a705d1d002c |
| `winpty-agent.exe` | | 2a0d20429c9aaf27e0ae461c12a21ddb5cf6a3a134970aabb11d53799518b595 |
| `winpty.dll` | | 534e6f43bf89cdf8ae10a5b74d62496b5a3b3d5b3df070dda6de724ca6c10e6a |
| `build.zip` | | b222d6520ece9bb20b99e3f902b25079268885b53d8eda84028cdd82f0c09304 |
| `node.zip` | | 740131dbee1c439dd3fd8c30cfd001e71f82e80e8840a138f5352a7b3edcf58d |

Also present: eight `.node` native add-ons and a `db\` subfolder (a LevelDB store). All files were written on 3 March at 17:28. The `db\` store was last written on **15 March at 19:39**, two days after the launcher task had been quarantined. The program was therefore still running after its launcher was removed; what restarted it, if anything, is not established.

![The folder's creation time, shown when the owner deleted it](screenshots/fig03-folder-created.png)
*Figure 3. Windows showing the folder's creation time, 3 March 2026 17:28, when the owner deleted it on 11 December.*

### 4.4 Recovering the quarantined task

The task was gone from the PC, but its quarantine copy remained. Its content was needed to learn what the launcher did.

**Observation.** The Malwarebytes quarantine store held the four items from 13 March: the task file and the three registry keys. Their contents looked like random data: each item was obfuscated with a byte-wise XOR keystream. Comparing the items showed that **the same keystream was used for every item**, lined up the same way. A keystream shared across items can be recovered from known plaintext, and two sources of known plaintext were available.

**Known plaintext, source 1: the registry items.** The three quarantined registry keys are copies of binary registry data with long runs of zero bytes. Where all three ciphertexts agree byte for byte, the plaintext is zero, so the ciphertext byte at that position is the keystream byte itself.

**Known plaintext, source 2: the task file.** Windows stores task definitions as UTF-16LE XML. For ordinary text, every second byte is zero, so at those positions the task's ciphertext is again the keystream itself.

**Filling the gaps.** The remaining bytes of the task file carry the actual characters. Where source 1 supplied the keystream byte, the character followed directly. The rest were filled with character-class constraints: the character at each position had to fit what the position required, XML syntax in the structure and the Base64 alphabet inside the encoded arguments.

**Decoding.** The task's arguments were `-EncodedCommand` payloads: Base64 of UTF-16LE PowerShell. Decoding them gave the commands.

**Result.** The recovered task definition:

- **Principal:** SYSTEM, highest privileges, no execution time limit.
- **Trigger:** an event trigger on the Application log, firing on every new entry.
- **Actions:**
  1. Re-run the task itself.
  2. Add a Defender exclusion for the process running the action, which is PowerShell.
  3. Add a Defender exclusion for the current working folder. A task that sets no working folder runs in `C:\Windows\System32`, so this excludes all of System32.
  4. Download code from `wideonplains[.]com` and run it.
  5. Download code from `steadyfield[.]org` and run it.

The keystream was recovered at 22:05 and the decoded commands were in hand at 22:06, about 15 minutes after the first command on the PC. The method is described further in Appendix C.

### 4.5 Timeline correlation

Defender's configuration log (Microsoft-Windows-Windows Defender/Operational, event 5007) could not be read directly, so the owner exported it: **1,629 entries from 3 March 17:26:10 to 11 December 22:21**.

| Time (3 March) | Event | Source |
|---|---|---|
| 17:26:10 | First entry in Defender's log: the reinstalled Windows begins | Defender 5007 log |
| 17:26:11 | Malware task file last modified | Malwarebytes record |
| 17:28 | Payload folder and files written | File system |

The four Defender exclusions in place on 11 December were `powershell.EXE` (process), `C:\WINDOWS\system32`, `C:\Users\<other>\1` and `C:\Users\<user>\1\`. No account named `<other>` exists on the PC, in `C:\Users` or in `Windows.old`. **The log contains no event for the addition of any of the four**; its only entries about them are their removal by the owner on 11 December between 22:21:04 and 22:21:14. The log also shows Defender in passive mode from 5 March, apart from short switches during restarts and updates.

So, within two minutes of its first recorded moment, the new installation already contained the launcher and the payload, and exclusions whose creation was never logged. How they came through the reinstall is not established.

![Defender configuration log filtered to event 5007](screenshots/fig04-defender-5007-log.png)
*Figure 4. Event Viewer, Defender Operational log filtered to event 5007 (1,629 events). The entries at 22:21 on 11 December are the removal of the four exclusions.*

### 4.6 Identification from published research

The recovered commands and the domains were searched against public research. The match is to the campaign Check Point published as JSCEAL (July 2025, with a deobfuscation study in 2026), Microsoft's April 2025 report on Node.js malvertising with fake crypto-trading installers, and WithSecure's WEEVILPROXY; reporting in 2026 notes the overlap with WEEVILPROXY and MeadowLocust. Matching features:

- a WiX MSI installer presenting as TradingView, with `TaskScheduler.dll` and `WMI.dll` custom-action components;
- a SYSTEM scheduled task fired by event-log entries, running encoded PowerShell;
- Defender exclusions for PowerShell and the current folder;
- a later download of a Node.js runtime and an encrypted compiled-JavaScript payload with native modules;
- browser credential and cookie theft, keylogging, a local interception proxy with a self-installed root certificate, and remote command execution.

No public report found mentions `IntelVersionHealthChecker`, `wideonplains[.]com` or `steadyfield[.]org`.

---

## 5. How it hid: the camouflage, piece by piece

Every element of this implant is ordinary on its own. The danger came from the way they fit together. The table sets out each technique, what it looked like on this PC, and why it beat the defences that were in place.

| Technique | What it looked like on this PC | Why it worked |
|---|---|---|
| **Living in System32** | `C:\Windows\System32\IntelVersionHealthChecker-sbwvqr9` | System32 holds thousands of files that nobody browses. Inventories of installed programs do not cover it. The task's third action excluded the whole directory from Defender. |
| **A vendor-style name** | "Intel" + "Version Health Checker" + a seven-character random suffix | It reads like an OEM support utility. Random suffixes are common in names that installers generate, so the suffix adds to the disguise rather than giving it away. |
| **A genuine runtime with an encrypted payload** | `node.exe` (89.9 MB, the Node.js runtime) beside an encrypted 4.9 MB `app.js`, an obfuscated `preload.js`, native `.node` add-ons and `winpty` | A scanner sees a well-known developer runtime and a file of unreadable data. The harmful code exists in readable form only in memory, after Node.js loads it. `winpty` lets the program run console sessions with no visible window. |
| **An event-triggered SYSTEM task** | A task of the same name, running as SYSTEM, fired by every new Application event-log entry | It is not in the Startup folder, the Startup apps list, the Run keys or the logon tasks, which are the places a technician checks. The Application log gets new entries constantly, so the task fires again and again with no schedule to notice. |
| **Self-renewing exclusions** | Each run re-added Defender exclusions for PowerShell and for System32 | Removing the exclusions by hand changes nothing while the task exists: the next log entry puts them back. |
| **Antivirus interplay** | Malwarebytes registered as the system antivirus; Defender in passive mode from 5 March; Malwarebytes' scans set the task to "ignore" on 5–6 March | With another product registered, Defender stops real-time scanning. The registered product had flagged the launcher and let it stay. |
| **Removing the launcher did not remove the payload** | Task quarantined 13 March; payload folder untouched; its data store written again on 15 March | The product treated the task as the whole threat. It never followed the task's actions to the files they started. |
| **Surviving a reinstall** | Task file modified one second after the reinstalled Windows' first Defender log entry; payload written two minutes later; exclusions present with no record of being added | How this happened is not established. The effect was that the owner, the technicians and the antivirus all treated the PC as clean from 3 March. |
| **Means of interception** | Five self-signed root certificates in the computer's trusted root store, with the subject `C=US` only and server authentication as their only purpose; a stored but disabled proxy setting pointing at `127.0.0.1:60765` | A root certificate like these makes intercepted HTTPS look valid to every browser that trusts the Windows store. The published family installs a local proxy with a self-signed root. The link between these artefacts and this implant is not proven (section 6.1). |
| **Session theft** | A Google session with no device name, first signed in on 19 March, used for the attacker's searches in November; three "Android device" sessions in the owner's second Google account (first sign-ins 28 February and 4 March, activity from Ukraine on 29 July) | A copied session needs no password and no second step. It does not appear as a new sign-in. Per published research, the family also converts a stolen Google session into an Android-type token, which Google lists as an Android device. |

**What follows from the table.** No single check would have found this. A scanner sees a legitimate runtime. A startup review sees nothing. A reinstall leaves it in place. An antivirus that detects the launcher removes the visible part and keeps a record of the rest without acting on it. The implant was not invisible; it was spread across places that each tool covers only in part. Finding it took a check that crossed those boundaries, which is what reading the products' own records did.

---

## 6. Widening the check

Once the payload was gone, the question became what else on the PC was not what it seemed. The aim was to cover every class of persistence and every way traffic could be intercepted, not only the classes the first lead had pointed to.

### 6.1 The five nameless root certificates

In Chrome's certificate manager, under certificates imported from the operating system, five trusted roots were shown only as `C=US`. In the Windows store they appeared with "Issued By: US", no friendly name, and "Server Authentication" as the only purpose. Their Remove button was greyed out in the user store, because they sat in the computer-level store.

![The five "US" entries in the Trusted Root Certification Authorities store](screenshots/fig05-root-store-us-entries.png)
*Figure 5. The five entries issued by "US" in the trusted root store, expiring 24/02/2027, 04/02/2027, 03/03/2027, 29/01/2027 and 27/02/2027.*

Each certificate that was opened showed the same pattern:

- subject and issuer both `C=US`, with no common name, organization or unit (self-signed);
- Basic Constraints: a certification authority with no limit on intermediates;
- Extended Key Usage: TLS server authentication (1.3.6.1.5.5.7.3.1) only;
- RSA key, signature PKCS #1 SHA-256 with RSA;
- validity of exactly two years and twelve hours.

![General tab of the first "C=US" certificate](screenshots/fig06-root-cert-general.png)
*Figure 6. The first certificate: no names at all, valid from 24 February 2025 07:45:57 to 24 February 2027 19:45:57.*

![Details tab: Extended Key Usage](screenshots/fig07-root-cert-eku.png)
*Figure 7. Its only extended key usage is TLS web server authentication.*

| SHA-256 (certificate) | Valid from | Valid to |
|---|---|---|
| d424370f6be13a211c392286efab13fdf7a47d0cd627c3ebf79b63c434a752a7 | 24 Feb 2025 07:45:57 | 24 Feb 2027 19:45:57 |
| ea412c6815c220295dfb99fd0e5d8e456f1ed62126de313b5088666be4ec3cfd | 4 Feb 2025 09:53:11 | 4 Feb 2027 21:53:11 |
| 1438ab4b2cd188107a133a29496b53fb32f6ae31e8ef936ea7567514c9a1c9f1 | 3 Mar 2025 11:28:58 | 3 Mar 2027 23:28:58 |
| 6dfb024d599bfe6bc498efbd949824cf1fcda9446a5378a812ca8821700cd45c | 29 Jan 2025 11:21:49 | 29 Jan 2027 23:21:49 |
| 7531b153d32… (fifth; not opened in detail before deletion) | | 27 Feb 2027 |

**Reading.** A certificate authority with no name, a two-year life and a single purpose, vouching for web servers, is not a public CA. It was created on this PC or for it by some program. A root of this kind is exactly what is needed to make intercepted HTTPS traffic appear valid in every browser that trusts the Windows store. A web search on the first fingerprint found no match.

**A timing pattern, labelled as inference.** If the program that made them set the validity symmetrically around the moment of creation (one year and six hours either side), the third certificate was created on 3 March 2026 at 17:28:58, the same minute the payload folder was written. The other three would date from 29 January, 4 February and 24 February 2026. This is not verified.

**An alternative that was not excluded.** A NordVPN root ("NordVPN S.A. -ThreatProtection") was also present, and the owner confirmed he had once installed NordVPN and removed it. Its expiry date is the same as the fifth nameless certificate's, 27 February 2027. Whether NordVPN made one or more of the nameless roots is not established either way.

All five, and the NordVPN leftover, were deleted on 12 December.

### 6.2 Every certificate, checked against Microsoft's list

Reading certificates by name had been the weak point of the first pass (see 8.3). The owner therefore exported every certificate from every store with an administrator PowerShell: **340 entries in 19 stores**.

The root stores (68 unique certificates, plus AuthRoot) were compared by SHA-1 thumbprint with Microsoft's Trusted Root Program list (the CCADB report of included CA certificates for Microsoft, downloaded on 12 December):

- **48** matched with status Included.
- **10** matched with status Disabled or NotBefore. These are legacy roots that Windows still ships (for example Baltimore CyberTrust, Thawte Timestamping, VeriSign Class 3 PCA, Microsoft Root Certificate Authority).
- **10** were not in that list. Each was then explained:
  - five Microsoft roots (Root CA 2010, Root CA 2011, Time Stamp Root 2014, ECC Product Root 2018, ECC TS Root 2018) matched Microsoft's own PKI repository exactly;
  - two Microsoft roots that expired in 1999 are named in Microsoft's article on required trusted roots (thumbprints not compared);
  - "Logitech Inc": a Code Signing end-entity certificate that Logi Options+ installs for its Office add-ins. Its thumbprint matched the certificate file shipped in the Logitech plug-in folder and the signatures on the add-in installers; its basic constraints say End Entity;
  - "Malwarebytes Web Protection": identical to the certificate file in Malwarebytes' own SSL protocol-filter folder, which Malwarebytes uses to inspect encrypted web traffic;
  - one root of a commercial CA, installed with the owner's electronic-signature software.

The other stores (intermediates, trusted publishers, test and flight roots, Adobe, eSIM and the rest) held only standard or explained entries. One more find came from the computer's personal store: **six self-signed certificates for a private LAN address**, each with a private key on the PC, created between 1 and 25 February 2026, so before the reinstall. They were in no trusted store. Their origin is unknown. They were deleted.

### 6.3 Services, scheduled tasks, startup entries and proxy

The same administrator export covered the remaining persistence classes:

- **Services (295).** 224 standard Windows svchost services. All others belonged to known vendors or to Windows. Remote Registry and Routing and Remote Access were disabled; Remote Desktop and WinRM were stopped (manual start). One service needed checking: `DbxSvc`, running as LocalSystem from `C:\Windows\System32\DbxSvc.exe`, with no Dropbox installed. Its signature was valid (Microsoft Windows Hardware Compatibility Publisher) and its version information named Dropbox, Inc. It was a leftover from an uninstalled Dropbox. The service was deleted; the file stayed, since nothing starts it.
- **Scheduled tasks (271).** Outside `\Microsoft\` only Adobe, ASUS, Edge, OneDrive, Zoom, Google Updater, Chrome's platform helper, HP and Windows SoftLanding tasks. Inside `\Microsoft\` only standard Windows and Office tasks with standard programs. No unknown task.
- **Run keys and Winlogon.** Shell and Userinit normal. All Run entries were known programs. The one DLL launched through rundll32 (`LogiLDA.dll`, Logitech) had a valid signature.
- **Proxy.** `ProxyEnable=0`, but `ProxyServer=127.0.0.1:60765` was still stored: a relay on the PC itself. WinHTTP was set to direct access. A text search of ProgramData and AppData did not find the port. The Z-Library app's relays used other ports (9050, 57846, 57918). Which program set it is not known. The value was cleared.

### 6.4 Browsers

The owner uses a separate Chrome profile for each email account: **13 profiles**. Every one was checked.

- **Extensions.** No unknown, wallet or force-installed extension in any profile. Where developer mode showed extension IDs, each ID was checked against its Chrome Web Store listing, and all matched the genuine publisher. Developer mode had been on in one profile and was turned off. In the personal profile, two extensions were removed: one withdrawn by its developer and flagged by Chrome's Safety Check, and a coupon extension with access to all websites.
- **Policy.** One profile showed "managed by your organization". Its only policy was `LocalNetworkAccessAllowedForUrls`, listing the SharePoint addresses of the owner's work Microsoft 365 tenant. Microsoft's notice MC1150662 and published research report that the OneDrive sync app writes this policy itself. It was the reason for the "managed" banner and for "Use secure DNS" being locked. It was removed; Enhanced Safe Browsing and secure DNS were then turned on in that profile.
- **Startup.** The single shortcut in the user Startup folder launched Chrome's own `chrome_proxy.exe` for an installed web app. Opening it showed the X website installed as a Chrome web app, which the owner had installed himself.

### 6.5 The installer in the cloud backup

Defender's full scan, run by the owner from 23:07 on 11 December to 01:16 on 12 December, recorded four severe detections. Two of them were the find of the investigation's second day:

![Defender: the installer in the cloud backup](screenshots/fig08-defender-installer-detection.png)
*Figure 8. Defender's protection history: `installer.msi` in a cloud backup of another computer's Downloads folder, with the trojan inside `app.cab -> TaskScheduler.dll`. Status "Abandoned": Defender took no removal action. The file was then deleted through the cloud service.*

Claude read the installer without running it:

- product "TradingView" by "TradingView Inc.";
- built on 16 May 2025 with the WiX toolset;
- digitally signed by **"LLC Torgovyi Dom Energia", Moscow**, through "GlobalSign GCC R45 EV CodeSigning CA 2020";
- SHA-256 4e8dcef6a5c8c44a2910d0dc0b300f4d88ee5d4c71c9e5a710564062ca1c5f9f;
- inside it, `TaskScheduler.dll` (Defender: `Trojan:MSIL/WMITask.HD!MTB`) and `WMI.dll` (`Trojan:MSIL/WmiTask.ZB!MTB`).

The file was dated 9 June 2025 and had been in the cloud backup since 6 July 2025. It was the only `.msi` in that backup. The owner states that he installed TradingView in 2025 and later uninstalled it. Whether this exact file is the copy he ran, and which computer the backup came from, are not verified. The GlobalSign EV intermediate was cached on the NUC; Windows caches intermediates whenever it checks any file signed through them, so this alone does not show the installer ran on this PC. The owner has no connection of any kind to the signing company.

Those two detections were the installer's two components. The other two were saved text articles about npm malware in a cloud research folder. They were notes, not programs, and were deleted.

### 6.6 Leads closed

| Lead | Finding | Outcome |
|---|---|---|
| Z-Library desktop app | Unsigned; carries Tor and Xray relays to reach its own blocked sites; its connections to `z-library.la` and `zlives.ru` were blocked by Malwarebytes; no autostart in its code | Leftover folders deleted |
| "PDF to Markdown" utility | Unsigned; its code loads a web page; no code reading passwords, cookies or other programs' files | Not the implant |
| NordVPN | Uninstalled by the owner; its root certificate was left behind | Root deleted |
| Logitech certificate in the root store | Genuine, installed by Logi Options+ for its Office add-ins (6.2) | Kept |
| `ALL.JS` flagged by Malwarebytes on 24 November | 20 copies inside saved web pages; Defender found no threat in any | Closed |
| `DbxSvc` service | Genuine Dropbox leftover (6.3) | Service deleted |
| McAfee folder in ProgramData | Leftover; McAfee not among installed programs | Deleted |
| AnyDesk | Two sessions, both support the owner let in; 13 outside attempts failed | Set aside at the owner's request |

---

## 7. The account side, briefly

The account records matter here only because they connect the theft to the PC. The public article tells the story in full.

- **19 March:** a Windows/Chrome session with no device name and no location signed in to the owner's Google account, sixteen days after the payload was written. It stayed signed in until 30 November.
- **30 October:** the first activity in that session that the owner did not make (searches for, and a visit to, a crypto lending service).
- **By 13 November** (the start of Google's security log), 2-Step Verification was off. No password change or recovery is logged between 13 November and 10 December. Google's critical alerts of 14 and 24 November were in the Trash.
- **23 and 29 November:** "new sign-in on Windows" from Romania, made with the current password. The owner was not in Romania in 2026.
- **29–30 November**, all in the session of 19 March: the phone finder, the owner's locality, the owner's name in Search and in AI Mode, "remote desktop chrome", sign-in pages of several cryptocurrency exchanges and a stablecoin issuer, a wallet extension's store page and a blockchain explorer. The owner's exchange accounts were not entered; they have their own protections, including two-step verification on his phone.
- **29 November 07:16** (platform sign-in records): sign-in to the investment platform from Romania, Windows, Chrome, through "Sign in with Google" plus a valid authenticator code; not an emailed sign-in link and not a backup code. In that session the attacker viewed the portfolio, positions and transactions and tried five times to link a new bank account; all five failed. The platform's sign-in links of 11, 16 and 22 November had been requested from the owner's usual location, and those sign-ins used his password and authenticator code.
- **30 November 07:53–07:54** (platform records): from the same browser, a new payee added and the wire requested. The platform saw no activity from the attacker's location after 1 December.
- **30 November 13:36:** last activity in the Google session. **14:10:** the first email about the wire arrived. The wire was for the entire balance of one of the owner's investment accounts, to an unknown individual at an overseas bank. The bank partnering with the investment platform held it for a compliance review of an unknown payee and asked for an explanation three times (30 November, 4 and 8 December). All three emails were in the Trash, put there by a mail filter.
- **10 December 22:17:** the owner regained control of the mailbox; **22:45:** he reported the wire as fraud. **11 December 14:05:** the wire was cancelled.

**Why this points at the PC.** The passwords were unique, and no credentials had been typed into a phishing page. The main activity ran inside one long-lived session with no device name, not through new sign-ins. Copying the browser's session cookies and saved passwords is the core capability of the JSCEAL family. Published research describes it replaying Google sessions as well. A copied session explains the eight-month session with no device name; a copied saved password explains the sign-ins made with the current password. This is the best fit to the records, not proof of the exact mechanism.

**The authenticator code.** The platform sign-in shows that the attacker also held a valid code from the owner's authenticator app. How such a code works matters to every reader of this report. At enrolment the website shows a QR code that carries a shared secret. The authenticator app stores it as one line in its list (an account entry) and, every 30 seconds, derives a six-digit code from that secret and the current time. The phone never contacts the website. The website derives the same code from its own copy of the secret and compares. Any device that has scanned the same QR code, or received the same entry by other means, shows identical codes at the same moment, and the website cannot tell them apart. The attacker therefore needed a copy of the entry, not the owner's phone.

Documented routes for such a copy:

1. **Capture of the enrolment QR code**, from the screen during set-up or from a stored screenshot, photo or file. According to published research, the JSCEAL family can take screenshots.
2. **Cloud backup.** Since April 2023, Google Authenticator, when signed in to a Google account, stores every entry in that account and restores all of them to any device where that account signs in to the app. A takeover of the Google account carries the entries with it.
3. **A phishing page** that relays a live code within its 30-second window.

Which route was used is not proven. The evidence points to route 2.

**The second Google account (the authenticator backup).** Records read on 14 December:

- **The owner's Google Authenticator had cloud backup on.** The app's main screen showed a cloud icon with a check mark. The account panel named the Google account it was backing up to: a second, personal Google account of the owner's, not the hijacked mailbox. The app held about 40 entries. They included the investment platform, the money-transfer service, several crypto exchanges, a number of financial and deal platforms, and the second sign-in step of about a dozen of the owner's Google accounts, including the hijacked mailbox itself.
- **That account's settings:** 2-Step Verification on since 29 December 2025; password last changed 22 February; authenticator added 22 February; Google prompt on 3 devices. Who made the 22 February changes is not established.
- **That account's security log (last 28 days):** one event only, a new sign-in on Windows on 12 December from the owner's location. No new device signed in between mid-November and 14 December.
- **That account's devices:** 16 Windows, 11 iPhone and 4 Mac sessions, all in places the owner has been. In addition, **three sessions on "Unknown device", all "Android device"**:
  1. first sign-in **28 February**, no location, no recent activity shown;
  2. first sign-in **4 March**, last activity **29 July 03:19, Cherkasy, Cherkasy Oblast, Ukraine**;
  3. first sign-in **29 July**, activity **29 July 04:31, Cherkasy, Ukraine**; Google: "used only briefly, and not recently".
- **The owner has never owned an Android phone** and has no connection to Cherkasy.
- **All three were still signed in on 14 December.** They were signed out that evening ("Successfully signed out" each time, with Google's note that third-party apps given access on that device might still have access). The account's password was changed from the owner's iPhone, and Google Authenticator was switched to "Use Authenticator without an account".
- **The account's "Delete a Google service" page** listed YouTube, Gmail, Google One, Google Pay and Blogger, and no Authenticator entry. There was no way from there to delete the backed-up entries.

**Reading of the evidence.** Each point is marked as proven or inferred.

- *Proven.* The implant was present before the 3 March reinstall: its files reappeared two minutes into the new installation. Its family copies Chromium cookies and saved passwords. The second account was signed in to Chrome on this PC. The first foreign Android session (28 February) precedes the reinstall by three days, and the second (4 March) follows it by one.
- *Inferred, from published research.* The JSCEAL family replays stolen Google cookies through an automated browser to obtain an ANDROID-scope OAuth token. Such a token needs neither password nor second factor, and Google's device list would show it as an Android device. On that reading, the Ukrainian location is the geolocation of the attacker's infrastructure, not of a handset.
- *Inferred, not proven.* An Android-scope sign-in to the account is the access Google Authenticator uses to restore backed-up entries onto a device. With it, the attacker could load every entry of the owner's authenticator into an app of their own. Google's records do not show whether the restore happened.
- *Proven property of the method.* A TOTP secret does not expire. An entry copied by July would produce valid codes in November, and indefinitely, until the relying party re-enrolled the user.
- *Times proven, link inferred.* 29 November 07:14: new sign-in to the hijacked mailbox from Romania, with its current password. 07:16: "Sign in with Google" to the investment platform from Romania, with a valid authenticator code. The code most likely came from the platform's entry in the backup held by the second account. 30 November 07:53–07:54: new payee and wire.
- *Locations.* Romania for the mailbox and Ukraine for the second account show only that different egress points were used on different days. They do not establish different actors.
- *Not proven.* That the Android sessions were produced by cookie-to-token replay, and that the backed-up entries were actually taken. The evidence is consistent with both. The other documented routes, a captured enrolment QR code and a relayed phishing code, are not excluded.

The finding stands on its own: a valid authenticator code did not stop the attacker, and the account that held the backup of every code had been open to strangers since 28 February.

---

## 8. How Claude did it

This section is for engineers who build or use AI agents for security work. It describes the method, the reasoning loop behind it, and the mistakes made along the way, each with the rule it produced.

### 8.1 Six working principles

1. **Read the evidence, not the verdict.** A scanner's output is a conclusion. The files security products keep (scan records, web-block records, quarantine stores, configuration logs) are evidence. Here the conclusion was "clean" for nine months, while the evidence named the payload's full path from 8 March.
2. **Look for mismatches.** A program in the wrong place; a name that does not fit the content; a behaviour that does not fit the role; a detection of one part with silence about the rest; a launcher removed while its target kept writing data. Section 4.2 lists the five mismatches that made one record out of 22 the lead.
3. **Never stand on one source.** The breakthrough chain crossed six independent sources: a Malwarebytes web-block record, the file system, the quarantined task, Defender's configuration log, published research, and Google's session records. Each step was confirmed by a source the previous step did not control.
4. **Try to break each hypothesis.** The decoded task added a PowerShell exclusion, so the PowerShell binaries themselves had to be suspect: both copies were checked against Windows' signed catalogs and found genuine. The nameless roots could have had a harmless origin: every root was compared with Microsoft's list. A Logitech certificate in the root store looked wrong: its thumbprint was matched to Logitech's own signing certificate. A Malwarebytes detection of `ALL.JS` could have been real: Defender checked all 20 copies.
5. **Build the tool when it is missing.** No Windows signature tool, ASAR unpacker, quarantine decoder or catalog verifier was available in a Linux shell. Each was written in Python on the spot, in minutes (Appendix C).
6. **Keep the human in the loop where it counts.** The owner ran every privileged command, made every deletion decision, and supplied facts no record held: the earlier break-in, the reinstall, that he had once installed TradingView, NordVPN and Logitech software, and which sessions and devices were his.

### 8.2 The loop

The work ran as a repeated cycle:

**Observe → find the mismatch → state a hypothesis → predict what an independent source should show → check that source → keep, revise or drop the hypothesis → record the result with its source.**

The breakthrough, run through that cycle:

1. *Observe.* The inventory was clean, but the account evidence said a browser session had been copied.
2. *Mismatch.* A clean PC cannot produce a copied session, so either the PC was not clean or the inventory was looking in the wrong places. Change the source: read the antivirus's own records.
3. *Observe.* One web-block record names `node.exe` in a System32 folder.
4. *Hypothesis.* That folder holds an implant.
5. *Prediction.* If so, the folder will hold more than a runtime, its name will tie to the task Malwarebytes quarantined, and the task will explain how it starts and why Defender never saw it.
6. *Check.* The folder held an encrypted payload and native modules; the quarantined task had the same name; recovering it showed the SYSTEM trigger, the Defender exclusions and two download servers.
7. *Next prediction.* If Defender was told to skip System32, its configuration log should show the exclusions and when they appeared.
8. *Check.* The log held the exclusions and no record of their addition, and its first entry fell one second before the task file's last change.
9. *Record*, then widen (section 6).

The same cycle drove the rest of the work. Each new find was put to a source that could prove it wrong before it was written down.

It also found the authenticator route. *Observe:* the investment platform reported a sign-in with a valid authenticator code. *Hypothesis:* the attacker held a copy of the platform's entry. *Prediction:* if the copy came from a backup, the owner's authenticator app would show backup on, and the account it backed up to would show a device the owner does not own. *Check:* the app's first screen showed backup on and named a second Google account that had never been audited. That account's device list held three Android-device sessions; the owner has no Android phone. *Record*, then act: the sessions were signed out and the entries re-enrolled.

### 8.3 What Claude got wrong, and the rule each mistake produced

| Mistake | What happened | Rule adopted |
|---|---|---|
| **Certificates read by name** | In the first pass, 12 of Chrome's 23 locally trusted roots and the 75 entries of the computer's root store were accepted by name. The other stores were not opened. | A name is not an identity. Verify every root by thumbprint against an authoritative list (done in 6.2). |
| **Persistence classes skipped** | Services, Run keys and the Windows proxy settings were not checked until the second day. When they were, they produced the proxy leftover and the Dropbox service. | Before calling a machine clean, cover every class of persistence and every route for traffic, not only those the first lead pointed to. |
| **Leftovers handled one by one** | Z-Library folders, a McAfee folder, the Dropbox service and the LAN-address certificates came up one at a time. | Collect every leftover into one list, get one approval, clean in one pass (done at 21:28 on 12 December). |
| **Profiles sampled** | Extensions were first checked in two profiles only; developer mode had been on in one of them. | Check every profile, not a sample. All 13 profiles were then checked, with IDs verified wherever developer mode showed them. |
| **The phishing entry theory** | The owner had clicked a link in a fake licence-renewal invoice, and this was first treated as a possible entry point. | Test a theory against the timeline before using it. The payload dates from March and the first fake invoice from September, and no credentials were entered. The invoices were reclassified as a separate attempt. |
| **"The mail filter cost the attacker the money"** | Proposed as an explanation and then withdrawn: the records did not support it. | Don't write an explanation into the record until a source supports it. |
| **"No bank control caught it"** | Wrong. The compliance hold of the bank partnering with the platform kept the wire for ten days. | Check the other party's role before judging its controls. |
| **The wire's timing** | It was briefly described as started hours before the discovery. It was requested on 30 November. | Every date in a report is checked against a timestamp. |
| **The speed of the find** | It was first described as "within two days". The device's own file times show the folder was found about 12 minutes after the first command, and the task decoded 3 minutes later. The two days were the full check and hardening. | Reconstruct timings from timestamps, not from memory of the session. |

The common thread is that most of these were shortcuts or early readings that later evidence corrected. The protocol now treats any claim without a fresh source as unverified.

### 8.4 What the access model cost

Claude could read the folders the owner connected, through the Claude desktop app, read-only. It could not read the live registry, event-log files, `System32\Tasks` or System32 itself without a specific grant, and it had no Windows shell. Every one of those gaps was bridged by the owner running a command and exporting a file. This kept the PC safe from mistakes by Claude, and the owner saw and approved every change. The price was time: the breakthrough took 15 minutes, while the full coverage of section 6 took most of a day of round trips.

---

## 9. Why three rounds of technicians missed it

This is Claude's assessment, from the records.

1. **They relied on scanner verdicts.** The payload was a legitimate runtime plus encrypted data, and scanners had nothing to call malicious. Nobody read the records the antivirus was already keeping.
2. **The payload was in a place no one checked.** Inventories, startup lists and Task Scheduler's top-level folders do not show a folder inside System32, and the task that started it had been quarantined by 13 March.
3. **Defender was told not to look.** It was passive, and its exclusions covered System32 and PowerShell.
4. **The registered antivirus made two decisions that hid the rest.** It ignored the launcher in its first scans, then removed the launcher but not the payload.
5. **The reinstall was trusted.** After it, everyone treated the PC as clean. The records show the implant was present within two minutes of the new Windows' first log entry.
6. **Account evidence and PC evidence were never put side by side.** The session with no device name, from 19 March, only made sense next to a payload written on 3 March.

---

## 10. Remediation carried out

All changes were made by the owner, at his decision, between 11 and 12 December.

| When | Action |
|---|---|
| 11 Dec, about 22:21 | Four Defender exclusions removed (PowerShell, System32 and two `\1` folders) |
| 11 Dec, about 22:55 | Payload folder deleted from System32; Recycle Bin emptied |
| 11 Dec | Malwarebytes no longer registered as the Windows antivirus, so Defender runs in real time alongside it. Defender real-time, cloud-delivered protection, automatic sample submission and Tamper Protection on |
| 11–12 Dec | Defender full scan (2 h 09 min); fake installer deleted from the cloud backup; two flagged research notes deleted |
| 12 Dec | Five nameless root certificates and the NordVPN leftover root deleted |
| 12 Dec | Chrome: the OneDrive-written policy removed, Enhanced Safe Browsing and secure DNS on in the affected profile, two extensions removed, developer mode off, Malwarebytes Browser Guard on in every profile (owner's statement for some profiles) |
| 12 Dec | Controlled folder access on, with System32 added as a protected folder; weekly Defender full scan scheduled |
| 12 Dec | Malwarebytes full custom scan of C: (2 h 41 min, 1,062,740 items): nothing found |
| 12 Dec, 21:28 | Clean-up in one pass: proxy leftover cleared, Dropbox service deleted, six LAN-address certificates and keys deleted, Z-Library and McAfee leftovers deleted |
| 14 Dec (accounts) | Second Google account: three foreign Android sessions signed out, password changed, Google Authenticator backup switched off. Investment platform, money-transfer service and three business mailboxes re-enrolled into Microsoft Authenticator (no backup section in its settings); business mailbox passwords changed; an unknown device first signed in on 4 February signed out of one mailbox |
| 10–11 Dec (account side) | Mailbox password changed from the owner's phone; every Windows session signed out; 2-Step Verification on, with a passkey and an authenticator; recovery email verified; no mail filters left (checked 11 December); wire reported and cancelled |

![Defender after the fix](screenshots/fig09-defender-after.png)
*Figure 9. Defender after the change: cloud-delivered protection, automatic sample submission and Tamper Protection on.*

![Malwarebytes full custom scan, clean](screenshots/fig10-malwarebytes-clean-scan.png)
*Figure 10. The Malwarebytes custom scan of 12 December: no items detected. The same product never detected the payload in 26 earlier scans, so this shows only that nothing known to it remains.*

For comparison, the state found on 11 December:

![Defender passive before the fix](screenshots/fig11-defender-passive.png)
*Figure 11. Defender as found: "You're using other antivirus providers", real-time protection off.*

---

## 11. Residual risk

- **How the implant and its exclusions survived the reinstall is not established.** Any future reinstall should be a full wipe from clean media, with no carried-over data.
- **What restarted the payload after 13 March is not established.** Its data store was written on 15 March. No other launcher was found in the full export of tasks, services and startup entries.
- **Everything the browser held from 3 March to 11 December should be treated as stolen:** saved passwords, session cookies, autofill data. Saved passwords are to be deleted and recreated from a device the attacker never reached.
- **The computer the cloud backup came from** has not been identified or checked.
- **The nameless roots and the local proxy setting** mean that encrypted traffic on this PC may have been open to interception. Which sites were affected, if any, cannot be known from the PC.
- **The authenticator route is not proven.** The evidence points to the Google Authenticator backup in the owner's second Google account (section 7). The investment platform, the money-transfer service and the main business mailboxes were re-enrolled into an authenticator app without backup. Entries for accounts the owner chose to leave unchanged remain enrolled as before, and their old secrets must be treated as known to the attacker.
- **The second account was open to the attacker's Android sessions from February to December.** Whatever that account held, including passwords saved in its Google password manager, should be treated as exposed.

---

## 12. Recommendations

### For Malwarebytes

1. **No "ignore" for this pattern.** A SYSTEM scheduled task whose actions run encoded PowerShell, add Defender exclusions and download code should never be resolved as "ignore" under a silent rule.
2. **Follow the launcher.** When a launcher task is quarantined, decode its actions and scan every path and process they reference. Here the target folder kept running for at least two more days.
3. **Connect web protection to scanning.** A web block that names a process running from System32 under a malvertising category should trigger a scan of that process's folder. The record that named the payload on 8 March sat unused for nine months.
4. **Quarantine format.** All items here shared one XOR keystream, which could be recovered from known plaintext. That helped this investigation. It also means the obfuscation only prevents accidental execution. Offer a documented, supported way to export quarantined items for analysis, and use per-item keys.
5. **Clean reports should carry open threads.** A scan reported as clean while the product's own history holds a quarantined launcher whose target was never found should say so.

### For Microsoft

1. **Record where every Defender exclusion came from.** Event 5007 logs changes, but here four exclusions were present with no logged addition. Each exclusion should carry the time it was added and the process and account that added it, visible in Windows Security.
2. **Alert on dangerous exclusions.** An exclusion covering `C:\Windows`, System32 or a scripting host such as PowerShell should raise an alert even while Defender is passive.
3. **Make passive mode visible.** In passive mode, Windows Security should keep showing the exclusion list and any configuration changes, and invite the user to review them.
4. **Flag event-log-triggered SYSTEM tasks** that run encoded PowerShell. This trigger is rare in legitimate software.
5. **Reinstalls.** Establish whether any reinstall or upgrade path can carry Defender exclusions and scheduled tasks into the new system. On this PC both were present within two minutes of the new installation's first log entry.

### For Google

1. **Flag long-lived sessions with no device name.** A Windows session with no name and no location, active for eight months, was the clearest single sign of the theft.
2. **Keep critical security alerts out of user filters.** Both critical alerts went to the Trash. Alerts about the account's own security should reach the user through a channel a mail filter cannot touch, such as a phone prompt.
3. **Bind sessions to devices** so that a copied cookie cannot be replayed from another computer.
4. **Make the risk of Authenticator cloud backup visible.** When Google Authenticator backs its codes up to a Google account, a takeover of that account can carry the second factor of every other site with it. Users should be told this plainly when they turn the backup on, and warned when backed-up codes are restored on a new device.
5. **Alert on new Android-device sessions in an account that holds an Authenticator backup.** Here three such sessions sat in that account from February to December with no alert, while the owner has never owned an Android phone.
6. **Let users delete backed-up Authenticator data from the account itself.** The account's "Delete a Google service" page offered no Authenticator entry.

### For banks and investment platforms

1. **Confirm new payees outside email.** The compliance hold saved the money, but its questions went by email to a mailbox the attacker controlled. A text or a call to a verified number would reach the account holder.
2. **Treat "Sign in with Google" from a new country and a new device as high risk.** Here it came two minutes after a fresh Google sign-in from Romania, was followed by five attempts to link a new bank account and, the next morning, by a new payee and a full-balance wire. An alert through a second channel at that first sign-in would have reached the owner.
3. **Give account holders their own sign-in history** (times, addresses, devices). None was available to the owner here.
4. **Offer hardware security keys or passkeys** for sign-in and for payment approval. A valid authenticator code was not enough to tell the attacker from the owner.

### For Anthropic

1. **What worked.** A read-only bridge to the owner's folders, the ability to write analysis tools on the spot, and browser access to the owner's own account consoles were enough to identify a nine-month implant in about 12 minutes and decode its launcher three minutes later.
2. **What slowed the work.** Protected Windows locations (live registry, event logs, `System32\Tasks`) were reachable only through exports run by the owner. A consented, read-only evidence collector that exports these in one step, with the owner's approval, would remove most round trips.
3. **What needs a check.** The mistakes in 8.3 were caught by later evidence and by the owner. For work that will be published or acted on, an independent review pass that checks each claim against its source before release would catch them earlier.

---

## Appendix A. Indicators of compromise

**Files (deleted 11 December)**

| Path | SHA-256 |
|---|---|
| `C:\Windows\System32\IntelVersionHealthChecker-sbwvqr9\node.exe` | b7d912484d42e7a0d0cb5b26a86410ec973a79ece7d61ad535e2d1a97a9026e1 |
| `…\app.js` | 40eab7c43abf65dfc4035d3bdf49ce2d5062d4404b7d53466876898c573f68ac |
| `…\preload.js` | aaee9eb87984ca884617a521429ba564b74fb8c9b09408eec8227a705d1d002c |
| `…\winpty-agent.exe` | 2a0d20429c9aaf27e0ae461c12a21ddb5cf6a3a134970aabb11d53799518b595 |
| `…\winpty.dll` | 534e6f43bf89cdf8ae10a5b74d62496b5a3b3d5b3df070dda6de724ca6c10e6a |
| `…\build.zip` | b222d6520ece9bb20b99e3f902b25079268885b53d8eda84028cdd82f0c09304 |
| `…\node.zip` | 740131dbee1c439dd3fd8c30cfd001e71f82e80e8840a138f5352a7b3edcf58d |

**Installer (deleted 12 December)**

| Item | Value |
|---|---|
| File | `installer.msi`, product "TradingView", WiX, built 16 May 2025 |
| Signer | LLC Torgovyi Dom Energia, Moscow; issuer GlobalSign GCC R45 EV CodeSigning CA 2020 |
| SHA-256 | 4e8dcef6a5c8c44a2910d0dc0b300f4d88ee5d4c71c9e5a710564062ca1c5f9f |
| Defender | `Trojan:MSIL/WMITask.HD!MTB` (TaskScheduler.dll), `Trojan:MSIL/WmiTask.ZB!MTB` (WMI.dll) |

**Persistence**

- Scheduled task `\IntelVersionHealthChecker-sbwvqr9` (file `C:\Windows\System32\Tasks\IntelVersionHealthChecker-sbwvqr9`): SYSTEM, highest privileges, event trigger on the Application log, five actions as in 4.4.
- Defender exclusions: process `powershell.exe`; path `C:\Windows\System32`.
- Malwarebytes names: `Trojan.Tasker.Powershell.Generic` (task, 5–6 March), `Trojan.Downloader` (task and registry keys, 13 March).

**Network**

- `wideonplains[.]com` (task download-and-run)
- `steadyfield[.]org` (task download-and-run)
- `orneryspeed[.]pro`, 74.117.179.27 (blocked connection from the payload's `node.exe`, 8 March)
- Local proxy setting `127.0.0.1:60765` (origin not established)

**Certificates (computer trusted root store; subject `C=US`; server authentication only)**

- d424370f6be13a211c392286efab13fdf7a47d0cd627c3ebf79b63c434a752a7
- ea412c6815c220295dfb99fd0e5d8e456f1ed62126de313b5088666be4ec3cfd
- 1438ab4b2cd188107a133a29496b53fb32f6ae31e8ef936ea7567514c9a1c9f1
- 6dfb024d599bfe6bc498efbd949824cf1fcda9446a5378a812ca8821700cd45c
- 7531b153d32… (prefix only)

**Separate phishing attempt (not the cause):** `freezone-renewal[.]com`, `portal.meydanfze[.]com`, `mailer4-freezone-renewals[.]com`, `mailer5-freezone-renewals[.]com`, `uae-licensesrenewals[.]com`, `ae-invoice[.]com`, `ae-invoices[.]com`.

No public report found mentions the folder name, the task name or the two download domains.

---

## Appendix B. Timeline

All times UTC−5. Lines marked *(inferred)* are not verified.

| Date and time | Event |
|---|---|
| 16 May 2025 | Fake TradingView installer built |
| 9 Jun 2025 | Installer file date; in the cloud backup from 6 Jul 2025 |
| 29 Jan – 24 Feb 2026 | Three of the nameless roots created *(inferred, from symmetric validity)* |
| 1–25 Feb 2026 | Six self-signed LAN-address certificates created |
| 28 Feb 2026 | First foreign Android-device session in the owner's second Google account (the authenticator backup) |
| 3 Mar 2026, 17:26:10 | Reinstalled Windows: first entry in Defender's configuration log |
| 3 Mar, 17:26:11 | Malware task file last modified |
| 3 Mar, 17:28 | Payload folder and files written |
| 3 Mar, 17:28:58 | Third nameless root created *(inferred)* |
| 4 Mar | Remote support session on the reinstalled system; second foreign Android-device session first signs in to the second Google account |
| 5 Mar | Defender passive from here; Malwarebytes detects the task, action "ignore" |
| 6 Mar | Detected again, "ignore" |
| 8 Mar, 21:59 | Malwarebytes blocks the payload's `node.exe` reaching `orneryspeed[.]pro` |
| 13 Mar, 21:25 | Task file and three registry keys quarantined |
| 15 Mar, 19:39 | Payload's data store last written |
| 19 Mar | Google session with no device name first signs in |
| 25 May | Second remote support session; AnyDesk installed permanently |
| 29 Jul, 03:19 and 04:31 | Android-device activity in the second Google account from Cherkasy, Ukraine; a third Android session first signs in |
| 30 Oct | First account activity the owner did not make |
| By 13 Nov | 2-Step Verification off |
| 14 and 24 Nov | Google critical alerts, both in the Trash |
| 22 and 27 Nov | 13 failed outside connection attempts to AnyDesk's open port |
| 23 Nov, 05:51 | New sign-in, Windows, Romania |
| 29 Nov, 07:14 | New sign-in, Windows, Romania |
| 29 Nov, 07:16 | Attacker signs in to the investment platform: "Sign in with Google" plus a valid authenticator code |
| 29 Nov, 07:22 | Attacker's searches in Google begin |
| 30 Nov, 07:53–07:54 | New payee added and wire requested on the investment platform |
| 30 Nov, 13:36 | Last activity in the hijacked Google session |
| 30 Nov, 14:10 | First email about the wire (compliance review), to the Trash |
| 4 and 8 Dec | Follow-ups, to the Trash |
| 10 Dec, 22:17 | Owner regains the mailbox |
| 10 Dec, 22:45 | Owner reports the wire as fraud |
| 11 Dec, 14:05 | Wire cancelled |
| 11 Dec, 21:51:09 | Claude's first command on the PC |
| 11 Dec, about 22:03 | Payload folder identified from a Malwarebytes web-block record |
| 11 Dec, 22:05:55 | Quarantine keystream recovered |
| 11 Dec, 22:06:23 | Task decoded |
| 11 Dec, about 22:21 | Exclusions removed |
| 11 Dec, 22:31 | PowerShell binaries confirmed genuine against Windows catalogs |
| 11 Dec, about 22:55 | Payload folder deleted |
| 11 Dec 23:07 – 12 Dec 01:16 | Defender full scan; installer found |
| 12 Dec | Certificates, browsers, exports, hardening; Malwarebytes custom scan from 15:49; clean-up at 21:28 |
| 14 Dec | Platform's sign-in records received: "Sign in with Google" plus a valid authenticator code |
| 14 Dec, evening | Owner's Google Authenticator found backing up to a second Google account; three Android sessions found there and signed out; that account's password changed; backup switched off; platform, money-transfer service and main business mailboxes re-enrolled into an authenticator app without backup; business mailbox passwords changed |

---

## Appendix C. Methods

**C.1 Authenticode verification without Windows.** A Python PE parser located the certificate table in the optional header's data directory, extracted the PKCS#7 SignedData, recomputed the Authenticode digest of the file (skipping the checksum field and the certificate table, as the specification requires), compared it with the signed digest, verified the signature over the signed attributes, and built the chain from the embedded certificates up to a trusted root. Output per file: signer, issuer, digest match, signature valid, chain result.

**C.2 Electron applications.** The `app.asar` archives of unsigned Electron apps were unpacked with a small parser of the ASAR header (a JSON index followed by concatenated files) and their JavaScript read for access to browser profiles, cookie stores, credential files and other programs' data.

**C.3 Quarantine recovery.** Outline of the procedure:

```
items  = [task, reg1, reg2, reg3]          # four .quar items from 13 March
K      = unknown keystream (one per position, shared by all items)

# Source 1: registry copies, zero plaintext where all three agree
for i in positions:
    if reg1[i] == reg2[i] == reg3[i]:
        K[i] = reg1[i]

# Source 2: UTF-16LE task text, high byte of each character is zero
for i in odd positions of task:
    K[i] = task[i]

# Characters where K is known
for i in even positions of task where K[i] known:
    plain[i] = task[i] XOR K[i]

# Remaining positions: choose the byte that keeps the character
# inside the allowed class (XML syntax, or the Base64 alphabet
# inside <Arguments>)

# Decode -EncodedCommand: Base64 -> UTF-16LE -> PowerShell text
```

**C.4 System binaries against Windows catalogs.** Because the task excluded PowerShell, the PowerShell binaries had to be checked. Their hashes were looked up in the signed catalog files under `C:\Windows\System32\CatRoot`, and the catalogs' own signatures were verified to "Microsoft Windows". Both copies of `powershell.exe` and `powershell_ise.exe` were genuine.

**C.5 Root store against Microsoft's list.** SHA-1 thumbprints from the certificate export were matched against Microsoft's CCADB report of included root certificates. Every unmatched root was explained individually (6.2).

**C.6 Time correlation.** File creation and modification times (from Malwarebytes records and the file system) were placed against the first entry of Defender's event-5007 log. The one-second and two-minute gaps in 4.5 come from this.

---

## Appendix D. Exhibits

| Figure | File | Shows |
|---|---|---|
| 1 | `screenshots/fig01-malwarebytes-history.png` | Malwarebytes history: task quarantined 13 March; payload's connection blocked 8 March |
| 2 | `screenshots/fig02-malwarebytes-quarantine.png` | The four quarantined items |
| 3 | `screenshots/fig03-folder-created.png` | Payload folder's creation time, 3 March 17:28 |
| 4 | `screenshots/fig04-defender-5007-log.png` | Defender configuration log, 1,629 event-5007 entries |
| 5 | `screenshots/fig05-root-store-us-entries.png` | The five nameless roots in the trusted root store |
| 6 | `screenshots/fig06-root-cert-general.png` | First nameless root: no names, two-year validity |
| 7 | `screenshots/fig07-root-cert-eku.png` | Its only purpose: TLS server authentication |
| 8 | `screenshots/fig08-defender-installer-detection.png` | Defender detection of the fake installer in the cloud backup |
| 9 | `screenshots/fig09-defender-after.png` | Defender settings after the fix |
| 10 | `screenshots/fig10-malwarebytes-clean-scan.png` | Malwarebytes custom scan, 12 December |
| 11 | `screenshots/fig11-defender-passive.png` | Defender passive, as found on 11 December |

All screenshots were taken by the owner and cropped to remove personal details.

---

## Appendix E. Sources

- Check Point Research, "Sealed Chain of Deception: Actors leveraging Node.JS to Launch JSCeal", 29 July 2025. https://research.checkpoint.com/2025/jsceal-targets-crypto-apps/
- Check Point Research, "Breaking the Seal: Static Deobfuscation of JSCeal's Compiled V8 Bytecode", 2026. https://research.checkpoint.com/2026/breaking-the-seal-static-deobfuscation-of-jsceals-compiled-v8-bytecode/
- Microsoft Threat Intelligence, "Threat actors misuse Node.js to deliver malware and other malicious payloads", 15 April 2025. https://www.microsoft.com/en-us/security/blog/2025/04/15/threat-actors-misuse-node-js-to-deliver-malware-and-other-malicious-payloads/
- WithSecure, "WEEVILPROXY: An evasive and sophisticated malware campaign silently targeting crypto users across the globe". https://labs.withsecure.com/publications/weevilproxy
- The Hacker News, report on JSCeal noting its overlap with WEEVILPROXY and MeadowLocust, September 2026. https://thehackernews.com/2026/09/jsceal-malware-can-bypass-google.html
- Microsoft Learn, "Microsoft Defender Antivirus compatibility with other security products". https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-compatibility
- Microsoft message center notice MC1150662 (September 2025), on the OneDrive sync app setting `LocalNetworkAccessAllowedForUrls`.
- Common CA Database (CCADB), included CA certificate report for Microsoft's Trusted Root Program, downloaded 12 December 2026.

---

*Report prepared by Claude (Anthropic) for the owner of the computer, December 2026. The public account of the same incident is in [README.md](README.md).*
