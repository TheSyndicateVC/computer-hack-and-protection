# Nine months undercover: it fooled techs and scanners, Claude caught it in hours

**How data-stealing software was on a PC two minutes after Windows was reinstalled, sat through 26 antivirus scans, and was still there when someone got past an authenticator app and tried to wire out an investor's entire balance**

*An account of an investigation carried out in December 2026 by the computer's owner together with Claude, an AI model made by Anthropic. Names, places, amounts and account details have been removed. The technical facts have not.*

*For security engineers: the full technical report, with screenshots, indicators and method, is in [TECHNICAL-REPORT.md](TECHNICAL-REPORT.md).*

## Part I. The inbox that went quiet

Nothing warned him. No antivirus alert appeared. The warnings Google had sent were not in his inbox, and neither were the notices from the platform that holds his investments.

What he noticed was an absence. He had been waiting for replies to several emails, and none came. He sent reminders to the people he had written to. Still nothing came. On 10 December the explanation changed in his mind: people were not slow to answer. The mailbox itself had gone quiet.

So he went through the other folders of the mailbox, one after another. Spam first. Then the Trash.

Almost nobody would look for incoming mail in the Trash, and nothing had pointed him there. He looked because he had been through a break-in once before, about a year earlier, and remembered one detail of it: that time, the attackers had sent his incoming mail to the deleted folder.

They had done it again. The Trash held dozens of messages going back a month, put there by a rule that someone else had added to the mailbox. None of them was in the inbox, where he would have seen them. Read in order, they told the story of the attack while it was happening:

- **From Google:** two critical security alerts, dated 14 and 24 November, each warning of suspicious activity on the account.
- **From the investment platform, sign-in links:** emails dated 11, 16 and 22 November, each carrying a link that signs the reader in to the platform. The owner had asked for these himself, from his usual location, and had signed in with his password and authenticator code.
- **From the investment platform, account notices:** confirmations and reminders about deposits and withdrawals between 18 and 27 November. These were transactions the owner had made himself. He had simply never seen the emails about them.
- **From the platform's banking team:** three messages about a wire.

The last three mattered most. The first was dated 30 November. It said a request had come in to wire money out of one of his company accounts to a payee the bank did not know. Before the bank partnering with the platform would release the wire, it needed two things: a description of his relationship with that payee, and documents to prove it. The same request had been sent again on 4 December and again on 8 December.

There was no longer any doubt. The account had been broken into. The next moment he was on the investment platform, signing in to see what had been done there. The wire was in the account's ledger: entered on 30 November, to a bank overseas, for the whole balance.

He had asked for no such wire. Since April, every withdrawal from that account had gone to one place only, the company's own bank account.

One more thing had been changed without his knowledge. The account's second sign-in step, the extra check that is supposed to stop a stranger who has the password, was switched off.

For ten days, from the day the wire was requested to the day he found it, he had used the same computer every day and noticed nothing.

That same evening he changed the mailbox password and switched the second sign-in step back on. Less than half an hour after the password change he reported the wire to the platform as fraud. The next afternoon the wire was cancelled and the money returned.

The money was safe for three reasons, and none of them was an alarm going off. The bank partnering with the platform had refused to release a wire to an unknown payee without an explanation, and the request was repeated for ten days. The owner checked the Trash even though nothing had warned him to. And once he saw the request, he acted within half an hour.

Take away the bank's hold, and the wire leaves on 30 November. Take away that look into the Trash, and nobody can say how much longer it would have gone unseen. A person without his earlier experience would have had no reason to look there at all.

### He had been here before

About a year earlier, a money-transfer account of his had been broken into. That time the bank investigated and recovered the funds.

He did what a careful person does. He changed his logins. The computer's fan had been running for long periods with no programs open, and he suspected an infection. Remote support technicians spent about three hours on the machine and found nothing. A repair shop then scanned it with several tools, found nothing conclusive, and reinstalled Windows. That was in March 2026. Twice more in the following months, support staff connected to the reinstalled machine. They told him malware was probably present, and they could not locate it. A paid antivirus program recorded 26 scans between March and December. As far as its owner could tell, the machine was clean.

His passwords for these accounts were long, random, generated by the browser, and different for each service. He had typed his mailbox password into no fake page.

So the question behind this story is not "who would fall for that?" It is harder. How does a stranger get into a mailbox guarded by a unique password and a second sign-in step, hide every warning from its owner, pass the authenticator check of an investment platform, and come within one compliance check of emptying an investment account? And how does that happen on a computer that technicians had examined, that had been reinstalled, and that its antivirus had scanned 26 times?

### What the search turned up

In December the owner gave Claude read-only access to folders on the computer and, through his own browser, to the mailbox, and asked it to work as a security engineer would. It ran no scanner. It read: first the Google account's own security log, then the record files that the antivirus program keeps about its own work.

Those files held a story nobody had read. In the first week after the reinstall, the antivirus had detected a suspicious scheduled task on the machine and recorded its own action as "ignore". About a week later it quarantined the task. It never flagged the program that the task had been starting.

That program sat in a folder inside Windows' own system directory, under a name borrowed from a chip maker. The folder held a copy of Node.js, a widely used programming tool, and one large encrypted file. It had been written to the disk two minutes after the freshly reinstalled Windows began keeping its security log. It was still there on 11 December, nine months later.

In its main features the folder matched a family of malware that security researchers had already described in public: software built to steal signed-in sessions and saved passwords out of a browser, and spread through fake installers of trading apps. One such installer, signed with the certificate of a company in Moscow, lay in a backup copy of an old Downloads folder. The owner had installed that trading app in 2025.

The rest of this account explains what the software is and how it hides, why a reinstall and an antivirus did not remove it, what the attacker did by hand once inside the mailbox, and how the pieces were found. It ends with a short list of checks that any Windows user can run on their own machine.

## Part II. Synopsis

**The case in brief.** A Windows PC belonging to a private investor carried data-stealing malware from March to December 2026. In that time someone took over his personal Gmail account, hid his incoming mail from him, and on 30 November asked his investment platform to wire out the entire balance of one account to a payee overseas. The bank partnering with the platform held the wire for a compliance check. The owner found it on 10 December and the wire was cancelled the next day. No money was lost.

**How it came to light.** No alarm found it. On 10 December the owner realised that mail was no longer reaching his inbox. He went through the other folders one after another, Spam and then Trash. In the Trash were dozens of messages he had never seen: Google's security alerts, the platform's emails, and three requests about a wire he had never ordered. From that moment it was certain that the account had been broken into. The next moment he was on the investment platform, where the wire was waiting. The same evening he locked the mailbox and reported the wire as fraud. He had thought to look in the Trash for one reason only: in a break-in a year earlier, attackers had hidden his mail the same way.

**What was on the machine.** The malware sat in `C:\Windows\System32\IntelVersionHealthChecker-sbwvqr9`, inside Windows' own system directory. The folder held a Node.js program (`node.exe`), an encrypted script (`app.js`) and helper modules. A scheduled task of the same name started it under SYSTEM, the highest account on Windows. The task was set to fire on every new entry in the Windows Application event log, so it restarted constantly and needed no entry in the usual startup places. On each run it told Microsoft Defender to stop scanning PowerShell and the task's own working folder, which in practice meant all of System32, and it fetched further code from two servers. The files and the behaviour match a malware family published by security researchers as JSCEAL, also reported as WEEVILPROXY and MeadowLocust. That family spreads through fake installers of trading apps. According to the published analyses, it steals a browser's signed-in sessions and saved passwords, records keystrokes, and takes crypto wallets.

**Where it came from.** A fake TradingView installer dated June 2025 lay in a backup copy of the owner's old Downloads folder. It was signed with a certificate issued to a Moscow company, LLC Torgovyi Dom Energia, a name that researchers had already listed among the signers used by this campaign. The owner had installed TradingView in 2025 and later uninstalled it. He has never been to Moscow and has never had any dealings with that company. He does not generally use websites or services connected to Russia.

**Why nothing caught it.** Windows was reinstalled on 3 March 2026. Defender's own log begins that day. The malware's task file was changed one second after the log's first entry, and the folder was written two minutes later. Defender exclusions for PowerShell and for System32 were in place from the start, and the log never shows them being added. The antivirus product on the machine detected the task on 5 and 6 March and recorded its action as "ignore". On 8 March it blocked a connection made by `node.exe` from that folder. On 13 March it quarantined the task. In 26 recorded scans it never flagged the folder. Because that product was registered as the main antivirus, Defender itself stayed in passive mode from 5 March until 11 December.

**What the attacker did.** Google's records show a Windows session with no device name that first signed in to the account on 19 March, sixteen days after the folder was written. The attacker's later searches ran in that session. By mid-November the account's second sign-in step was off. On 23 and 29 November Google recorded new sign-ins from a Windows computer in Romania, made with the current password. A rule sent incoming mail to the Trash. On 29 and 30 November someone in that session searched for the service that locates the owner's phone, for the town where he lives, and for his name, including in Google's AI Mode. They searched for a remote desktop tool and opened the sign-in pages of several crypto services. This is the pattern of a person at a keyboard, not of a program. Two minutes after the Romania sign-in of 29 November, the attacker signed in to the investment platform from Romania, using its "Sign in with Google" button and a valid code from the owner's authenticator app. The authenticator code, the step meant to stop exactly this, did not stop it. Section 5 explains how a stranger's phone can show the same code as the owner's. The owner's authenticator app was backing up its codes to a second Google account of his, and that account had three Android devices signed in that were not his: from 28 February, from 4 March, and from Ukraine in July. The code most likely came from there. The next morning, from the same browser, the attacker added a new payee and asked for the wire. The Google session went quiet early that afternoon, and about half an hour later the platform sent its first email about the wire.

**How it was found.** Not by a scanner. Claude read the Google account's security log and activity record. On the PC it read the antivirus's own history and its quarantine files, and the record of the March detections led to the folder. It then read Defender's log of settings changes, 1,629 entries long, and the Windows certificate stores, where five nameless root certificates were trusted to vouch for any website. It checked the browser's policies and the extensions in all 13 browser profiles, and compared every finding with the published research.

**What was done.** The owner made every change himself. He deleted the folder, removed the four Defender exclusions and deleted the five certificates. He turned Defender's real-time protection on alongside the other antivirus, scheduled a weekly full scan, and placed System32 under Windows' controlled folder access. On the account he set a new password, added passkeys and an authenticator app, and signed out every session. In the second Google account he signed out the three strangers' Android devices and set a new password. He switched off the authenticator app's backup and moved the codes for the investment platform, the money-transfer service and his main business mailboxes to a different authenticator app that keeps no copy anywhere, each with a new QR code from the website. A full scan of 1,062,740 items on 12 December found nothing. That scan came from the same product that never flagged the folder, so it shows that nothing known to it remains, and no more than that.

**What is not established.** Five things are not proven, and they are stated here once. It is not shown that the installer in the backup is the exact copy that was run. It is not known how the malware came through the reinstall. It is not known who created the five certificates. It is not proven that the attacker took the authenticator codes from the backup in the owner's second Google account, although everything found fits that explanation. And there is no direct proof that this malware is what opened the mail account. Everything found fits that explanation.

**Why it matters to other people.** Nothing here depended on a careless owner. The passwords were unique, the machine had been examined and reinstalled, and an antivirus was running. The checks that would have exposed it take minutes, and they are listed at the end of this account.

## Part III. The full account

### 1. The second time

The first break-in came about a year before this one. A money-transfer account was entered, the bank investigated, and the money was recovered. One detail of that episode stayed with the owner: while it was going on, his incoming mail had been diverted to the deleted folder.

Afterwards he changed his logins. He also suspected that the computer itself was the problem. Its fan would run for long periods with no programs open, which is what a machine does when something is working in the background.

Three attempts were made to find out what.

First, a remote support service connected to the PC through a remote-access tool and spent about three hours on it. It found nothing.

Second, the PC went to a repair shop. The technicians scanned it with several tools, found nothing conclusive, and reinstalled Windows.

Third, on the reinstalled system, remote support connected twice more, on 4 March and on 25 May 2026. The technicians told the owner that malware was probably present. They could not locate it.

As far as the record shows, all three relied on what scanning tools reported. That was the weak point. As the next sections show, this malware is built so that a scanner has nothing to give a verdict on, and Windows' own antivirus had been told not to look at the folder it lived in.

The owner then used a machine he took to be freshly cleaned for another nine months.

### 2. A clean machine that wasn't

The reinstall is the hinge of this case, because it is the step people trust completely.

Windows keeps its own record. Microsoft Defender logs every change to its settings, and on this PC that log runs to 1,629 entries. Its first entry is dated 3 March 2026 at 17:26:10 (times are UTC−5). That is the reinstalled Windows beginning its life.

One second later, at 17:26:11, the malware's scheduled-task file was last modified. At 17:28 the files of the malware's folder were written into System32.

So within two minutes of its first recorded moment, the new Windows already had the malware's launcher and its program on board.

Defender's settings held something else from the start: four exclusions, which are entries telling Defender never to scan a given program or folder. One covered PowerShell, the Windows tool this malware uses to act. Another covered `C:\Windows\System32`, the whole system directory, with the malware's folder inside it. The log records every change to the exclusion list. It has no entry for the moment any of the four was added. Its only entries about them are from 11 December, when the owner removed them.

How the malware and its exclusions came through the reinstall is not established. One fact bears on it. The previous installation had not been wiped: a `Windows.old` folder, where Windows keeps data from an earlier installation, was still on the disk in December.

**What the antivirus saw.** A paid antivirus product, Malwarebytes Premium, ran on the reinstalled machine and was registered with Windows as its antivirus. Its own history files record what happened next.

- **5 and 6 March:** its scans detected the scheduled task. The recorded action was "ignore". The task stayed in place.
- **8 March:** it blocked a connection that `node.exe`, running from the malware's folder, was making to an outside server, `orneryspeed[.]pro`.
- **13 March:** it quarantined the task file and its three registry entries.
- **15 March:** a data subfolder inside the malware's folder was written to again, two days after the launcher had been removed. That suggests the program was still running.

Malwarebytes recorded 26 scans between 5 March and 11 December. None of them flagged the folder, with its 90-megabyte program and its encrypted script.

**What Defender did not see.** When another product registers as the antivirus, Microsoft Defender steps back into what Microsoft calls passive mode. On this PC, Windows Security showed Defender's real-time protection as off, with the notice that another antivirus provider was in use. Defender's log shows it in passive mode from 5 March until 11 December.

So for nine months the arrangement was this. Defender was not watching in real time, and its exclusions told it to skip the system directory. The one product that was watching had seen the launcher, ignored it, then removed it, and had never looked at what the launcher was starting.

None of this was visible to the owner. Windows reported that an antivirus was in charge. The antivirus reported its scans as complete.

### 3. Built to be invisible

What follows is Claude's reading of the files found on this PC, set beside the published research on the same malware family.

**It hides where nobody looks.** The folder was `C:\Windows\System32\IntelVersionHealthChecker-sbwvqr9`. System32 is Windows' own core directory. It holds thousands of files that almost no user ever opens. The name sounds like one of the utilities that hardware makers install, and the random letters at the end make it look machine-generated, as real components often are.

**Its main file is a tool, not a virus.** The 90-megabyte program inside is `node.exe`, the runtime of Node.js, which developers everywhere use to run JavaScript. The harmful part is a separate file, `app.js`, 4.9 megabytes and encrypted. To a file scanner that is unreadable data. It becomes a program only when Node.js loads it. A small helper beside it, `winpty`, lets the program run command windows that never appear on screen.

**It restarts without using any startup setting.** People who check a PC look at the Startup folder, the list of startup apps, and the tasks that run at sign-in. This malware uses none of them. It registered a scheduled task under SYSTEM, the highest account on Windows, and tied the task to the Windows Application event log. Every time any program writes a routine entry to that log, which happens constantly, the task fires.

The task was recovered from the antivirus's quarantine copy. On each run it does five things:

1. It starts itself again.
2. It tells Defender to exclude the program running it, which is PowerShell.
3. It tells Defender to exclude the folder it is running in. A task with no folder of its own runs in System32.
4. It downloads code from `wideonplains[.]com` and runs it.
5. It downloads code from `steadyfield[.]org` and runs it.

So the protection renewed itself. While the task existed, anyone who noticed the exclusions and deleted them would have seen them return with the next log entry.

**What the family does once it runs.** The published analyses describe the payload. It takes the saved passwords and the sign-in cookies out of Chrome and similar browsers, including the cookies Chrome protects with its newer encryption. It records keystrokes and takes screenshots. It takes Telegram sessions and the recovery phrases of crypto wallets. It accepts remote commands. It can install a root certificate of its own and run a hidden local proxy, which lets it read and alter the traffic to sites the user believes are secure.

One capability matters more than the rest for this story. According to those analyses, the malware uses the stolen cookies to sign in to Google as the victim from an automated browser of its own, and obtains a long-lived access token of the kind Google issues to an Android phone. That token works without the password and without the second sign-in step, and Google lists it among the account's devices as an Android device.

**The certificates.** On this PC the Windows store of trusted root certificates held five entries with no name at all, only the country code "US". Each was trusted to vouch for websites, and each was valid for two years. A root certificate of that kind lets whoever holds its key present a fake or intercepted website as secure on this machine. That fits the proxy capability described above. Who created the five is not established.

**Each layer answers one defence.** System32 and a hardware-style name answer a look through the folders. A known runtime with an encrypted script answers the file scanner. The event-log trigger answers the usual startup checks. Self-renewing exclusions answer Windows' own antivirus. Stolen sessions answer the password and the second sign-in step. The owner keeps working and sees nothing.

### 4. A signature from Moscow

The folder explained how the malware lived on the machine. It did not explain how it arrived. That answer came from a place nobody had scanned: a backup.

Once Defender was switched back on in December, it ran a full scan that also covered the owner's cloud drives. Among its findings was one file in a backup copy of an old Downloads folder: `installer.msi`, dated 9 June 2025. Defender identified two components inside it as trojans.

Claude read the installer without running it. It presents itself as "TradingView", published by "TradingView Inc.", the charting application that traders use. It was built on 16 May 2025. And it carries a digital signature issued not to TradingView but to "LLC Torgovyi Dom Energia", Moscow, through an extended-validation code-signing certificate from GlobalSign.

"Torgovyi dom" (Торговый дом) is Russian for "trading house", a common form of company name. An extended-validation certificate is the strictest kind sold for signing software. Its practical effect is that Windows shows the user a named publisher where it would otherwise warn of an unknown one.

The name was already known. Check Point's research on JSCEAL lists the companies whose certificates signed this campaign's installers, eight names in all, and LLC Torgovyi Dom Energia is among them. A security researcher, Germán Fernández, had separately traced one chain from start to finish: an advertisement on a social network, a look-alike TradingView download site, and an installer signed with this same name.

The published description of that installer matches the file from the backup and the folder on the PC. It names the same two components and describes a scheduled task fired by event-log entries. It describes the same Defender exclusions for PowerShell and the current folder, and a later download of Node.js with an encrypted payload. According to the research, the installer shows the user the real TradingView site while it works, so nothing looks wrong.

A certificate says who it was issued to. It does not say who wrote the code. Eight company names on one campaign suggest names that are used and then discarded.

The owner's side of this is short. He installed TradingView in 2025 and later uninstalled it because he did not need it. It cannot be shown that the file in the backup is the exact copy he ran. He has never been to Moscow and has never had any dealings with this company. He does not generally use websites or services connected to Russia. The signature on that installer is the only thing that connects his computer to it.

One more point, for researchers. No public report that could be found mentions the folder name `IntelVersionHealthChecker` or the two download servers `wideonplains[.]com` and `steadyfield[.]org`. They are listed with the other indicators at the end of this account.

### 5. Someone at the keyboard

The malware stole the keys to the account. A person used them. Google's own records show both.

**What the records show.** On 19 March, sixteen days after the malware folder was written, a Windows computer with no device name signed in to the account. It stayed signed in for more than eight months. Every search and page visit the attacker later made through Google shows up under that one sign-in.

The first activity the owner did not recognize came on 30 October. In that session, someone searched for a crypto lending service and opened its website. So a stranger was inside the account by the end of October at the latest.

By mid-November the account's second sign-in step was off. Google's security log only goes back to 13 November, and it shows no password change or account recovery between then and 10 December. On 14 and 24 November Google sent critical alerts about suspicious activity. Both went to the Trash.

On 23 November Google recorded a new sign-in from a Windows computer in Romania. It lasted about ten minutes. On 29 November there was another new sign-in from Romania, made with the account's current password. The owner was not in Romania in 2026.

Two minutes after the 29 November sign-in, the attacker was inside the investment platform. The platform's sign-in records show a sign-in from Romania on a Windows computer running Chrome. It came through the platform's "Sign in with Google" button, so the Google account the attacker had just signed in to took the place of the platform password. The platform then asked for a code from the owner's authenticator app, and the attacker entered a valid one. It was not an emailed sign-in link and not a backup code. In that session the attacker looked through the owner's investments, positions and transactions, and tried five times to link a new bank account. All five attempts failed.

**Warning: an authenticator code is not proof that it's you.** This is the most important fact in this story for anyone who relies on an authenticator app, and it is far from obvious, so here is how it works.

Open an authenticator app such as Google Authenticator and you see a list. Each line carries the name of a website and a six-digit number that changes every 30 seconds. A line appears on the day you turn on two-step sign-in at that website. The website shows a square QR code on your computer screen, you point your phone at it, and the line is created.

That QR code works like a mold. Every phone that scans the same QR code gets an identical line, showing the same six digits at the same moment. Your phone never talks to the website when it shows you a code. The website only checks that the number typed in is the number it expects at that moment. It cannot tell whose phone the number came from.

So an attacker never needs the victim's phone. A copy of the same line, on a phone of the attacker's own, is enough. There are two well-documented ways for that copy to be made without the owner noticing:

- **A picture of the QR code.** During set-up the QR code is on the computer screen, and many people keep a screenshot or a photo of it as a backup. Malware that takes pictures of the screen, or copies files, can capture it. According to published research, the malware family found on this computer can take screenshots. Whoever holds that picture scans it with their own phone and gets the line.
- **The app's backup to a Google account.** Since April 2023, Google Authenticator can be signed in to a Google account. When it is, Google keeps a copy of every line in the app inside that account, so that losing the phone does not mean losing the codes. Anyone who signs in to that Google account in Google Authenticator on another phone gets every line copied onto that phone. Whoever takes over the Google account can take the codes with it.

A third route is simpler: a fake sign-in page that asks for the current six digits and passes them on within the 30 seconds.

Which route the attacker used here is not proven, but the records point to the second one, the app's backup, as the next part explains. What is established is that the attacker typed a valid six-digit code into the investment platform, and that the code did not stop the attacker.

**Where the code most likely came from.** The owner's authenticator app was not backing up its lines to the mailbox the attacker had taken over. It was backing them up to a second Google account of the owner's, a personal one. Every line in the app had been copied there: the investment platform's, the money-transfer service's, the crypto exchanges', and the second sign-in step of about a dozen of his other Google accounts. Whoever got into that one account could get all of them. To sign in to the platform, the attacker needed the hijacked mailbox. To get the platform's code, the attacker needed this second account.

That second account's list of devices held three entries the owner could not explain. All three were Android devices, and he has never owned an Android phone:

- an Android device first signed in on 28 February, three days before the Windows reinstall, with no place recorded;
- an Android device first signed in on 4 March, the day after the reinstall, and last used on 29 July from Cherkasy, Ukraine;
- an Android device first signed in on 29 July from Cherkasy, Ukraine, and used only briefly.

All three were still signed in when they were found.

Here is how these devices fit with everything else in this story. Some of it is proven by the records, and some of it is Claude's reading of them. The two are kept apart below.

*Proven.* The malware was on this computer before the reinstall, because it was back on the disk two minutes after the new Windows started. It copies the passwords and sign-ins saved in the browser, and the second Google account was signed in on this computer. The strangers' Android devices appeared in that account in the same weeks, starting just before the reinstall.

*Claude's reading, based on the published research.* An Android device in an account's list does not have to mean that someone is holding an Android phone. The researchers who studied this malware family describe how it takes a stolen browser sign-in to Google and turns it into the kind of long-lasting sign-in that Google gives to an Android phone. That sign-in needs no password and no second step, and Google lists it as an Android device. "Ukraine" would then be the place the attacker's computers were connecting from, not the place where a phone was.

*Likely, but not proven.* An Android-type sign-in to an account is exactly what Google Authenticator uses when it restores its backed-up lines onto a new phone. With such a sign-in to the second account, the attacker could load every one of the owner's lines into an authenticator app of the attacker's own. Google's records do not show whether the attacker actually did that.

*Proven, and the reason it still mattered months later.* A copied line never expires. The six digits change every 30 seconds, but the line behind them stays the same until the website issues a new QR code. A line copied in July still produced valid codes in November, and it would have gone on producing them for as long as the owner kept the old line.

*The times are proven; the link between them is Claude's reading.* On 29 November at 7:14 a.m. the attacker signed in to the hijacked mailbox from Romania, with its password. At 7:16 the attacker used "Sign in with Google" on the investment platform and typed a valid code. That code most likely came from the platform's line, copied out of the backup in the second account. The next morning came the new payee and the wire.

Romania on one day and Ukraine on others means only that the attacker connected through different places on different days. It does not show two different groups.

Two things remain unproven: that the Android devices were created by that trick, and that the attacker actually took the backed-up lines. Everything found fits that explanation.

The three Android devices were signed out the evening they were found. The second account got a new password, set from the owner's iPhone, and the authenticator app's backup was switched off.


Six minutes after entering the platform, the attacker began searching in Google. Over the next two days, in the hijacked Google session, someone:

- opened Google's phone finder, which shows where the owner's phone is and can ring, lock or erase it;
- looked up the owner's home town, in Search and in Images;
- went back to the crypto lending site;
- searched for "remote desktop chrome" and opened Google's remote-access page;
- searched for the owner's full name, in regular Search and in Google's AI Mode;
- opened the sign-in page of a large crypto exchange, and the next day its email-verification page;
- opened the sign-in pages of a company that issues a dollar-backed cryptocurrency;
- went through another crypto exchange's sign-in, deposit and authenticator-settings pages;
- looked at a crypto wallet extension in the Chrome Web Store;
- opened TRONSCAN, a public website used to track transfers of the dollar-backed token USDT on the TRON blockchain.

On the morning of 30 November, before that day's visits to the crypto sites, the attacker went back to the investment platform from the same browser, added a new payee and, one minute later, asked for the wire. Early that afternoon the Google session went quiet for good. About half an hour later the first email about the wire arrived, and went straight to the Trash.

**What is missing.** Google's activity record shows no visit to the investment platform on 29 or 30 November. That record covers Google's own services and websites that report visits to Google, and the platform is not one of them. The mailbox holds no emails from any of the crypto services from that period, in any folder. One of the exchanges had been put on the mailbox's blocked-senders list, and the owner did not put it there. Google's "new sign-in" alerts for the two Romania sign-ins are not in any folder either. Most likely they were deleted for good.

**How it most likely went.** What follows is Claude's reconstruction. It fits every record above, but parts of it cannot be proven from the records alone.

*The way in.* The malware on the PC copied the browser's signed-in sessions and its saved passwords. With a copy of the owner's Google session, the attacker could work inside the account as if he were sitting at the owner's own browser, with no password and no second step. That explains a sign-in with no device name that lasted eight months. The saved password explains the sign-ins from Romania.

*Reading.* The mailbox held years of email. Reading it would quickly show who the owner is: an investor with company accounts, regular deposits and withdrawals, and an investment platform that sends its notices to this very mailbox.

*Hiding.* The second sign-in step went off. A rule sent incoming mail to the Trash. One crypto exchange was blocked as a sender. Google's alerts disappeared. The owner kept working and saw nothing.

*The platform.* The platform was the attacker's first stop, two minutes after the Romania sign-in to Google. The "Sign in with Google" button turned the stolen Google account into the key to the platform, and the attacker also had a valid code from the owner's authenticator app, most likely produced from the platform's line copied out of the backup in the owner's second Google account. The attempts to link a new bank account failed. The next morning the attacker added the payee and asked for the wire, for the whole balance, to a person overseas.

*Sizing up.* Right after entering the platform, the attacker checked where the owner's phone was, looked up his town and searched his name. That is what a person does to find out who the victim is, and how likely he is to notice, before making a move. The search for a remote desktop tool fits someone looking for another way to control a computer from a distance.

*Crypto on the side.* Alongside the platform, the attacker tried the crypto services. Crypto transfers are fast and hard to reverse. This went nowhere. The owner's exchange accounts have protections of their own, including two-step verification on his iPhone, and the attacker could not get into them. The owner has no account at all with two of the services the attacker tried.

*Not through AI.* The AI search did not lead the attacker to the platform. The attacker was already inside the platform twenty-five minutes before searching the owner's name. The mailbox already named the platform on dozens of emails. The search on the owner's name was about the owner, not about a way in.

**Was AI used?** Once, on the record: the attacker searched the owner's name in Google's AI Mode. What it returned is not known. Anything more about AI in this attack would be guesswork.

**A side note on text-message codes.** Many accounts confirm a sign-in with a code sent by text message. Criminals can sometimes get those codes by persuading a phone company to move the victim's number to a new SIM card. This is known as a SIM swap. Romania has a documented record of this fraud. Gang members used forged documents to get phone companies to issue duplicate SIM cards, and victims in Austria lost more than €500,000 to one such gang, broken up in Romania in a 2020 operation with Europol. This is general background for readers. An authenticator app or a passkey is not tied to the phone number, so a SIM swap does not reach it.

### 6. Ten days on hold

On the morning of 30 November the attacker asked the investment platform to wire the entire balance of one of the owner's company accounts to a private person at a bank overseas. Early that afternoon the attacker stopped using the hijacked Google session.

The account's transaction list showed the money as withdrawn. In fact, it never left. The investment platform is a back office, not a bank. The money sits in an account at the bank partnering with the platform. That bank makes every payment, and the platform's screens only mirror the account. The bank put the wire on hold before sending it anywhere.

Nobody at the bank suspected fraud. The hold came from the bank's standard compliance rule. Before the bank sends money to someone it doesn't know, its compliance team reviews the payment. For that review, it asks the account holder to explain the relationship with the person being paid and to send documents that prove it. This payee was completely new. Since April, every withdrawal from that account had gone to the company's own bank account. A first-ever payment to a stranger abroad, for the whole balance, is exactly what this kind of rule is meant to catch.

But the rule had a weakness. The bank's questions were passed on by email, through the platform. The emails went to the mailbox the attacker controlled, and the attacker's mail rule moved each one straight to the Trash. The request was sent three times over ten days. The owner saw none of them.

For the owner, those ten days were normal. He used the same computer every day. He doesn't check the investment platform daily, and he had no reason to look in the Trash. All the warnings were there: Google's security alerts, the platform's sign-in links, and its questions about the wire. None of them reached his inbox.

The records show almost nothing of the attacker during those ten days. Google's records show no activity in the hijacked session after 30 November, and the platform saw no activity from the attacker's location after 1 December. The attacker's attempts on crypto services failed. The owner's exchange accounts have their own protections, including two-step verification on his iPhone, and the attacker couldn't get into them.

So the wire was the attacker's best chance, and it was stuck. The bank would not send the money until someone answered its questions.

On 10 December the owner finally understood why his mailbox had gone quiet. The three requests about the wire had never reached his inbox. The mail rule the attacker had added to the mailbox moved each one straight to the Trash. Google's security alerts and every other message that could have warned him went there too.

He found them only because he decided to look in the Trash, and that was not luck. About a year earlier, his money-transfer account had been broken into, and during that attack the attackers had sent his incoming mail to the deleted folder. He remembered that. When his inbox went quiet, he checked Spam, then the Trash. Almost nobody looks for incoming mail in the Trash. A person without that earlier experience would have had no reason to look there.

That evening he secured the mailbox and reported the wire as fraud. The next day the wire was cancelled and the full balance returned to the account.

Two things saved the money, and neither of them was security software. First, the bank's compliance rule: it refused to send money to an unknown person without an explanation, and it kept the wire on hold for ten days. Second, the owner's memory of the earlier attack, which made him check the Trash, where the attacker had been hiding every warning. Without the hold, the money would have left on 30 November. Without that look in the Trash, nobody can say how much longer the attack would have gone unnoticed.

The lesson for others: if a bank or investment platform confirms payments only by email, that check is useless once someone else controls your mailbox.

### 7. What the records showed

Every earlier attempt to clean this computer started the same way: run a scanner and wait for the result. The scanners found nothing. This time Claude ran no scan. Instead it went through the records that Windows, the antivirus program and Google had been keeping all along.

**The account pointed to the computer.** The first records were Google's. The account's security page lists every device that is signed in and when each one first signed in. One entry stood out: a Windows computer with no name and no location, first signed in on 19 March. Google tied every one of the strange November searches to that entry, from the phone finder to the owner's own name. The same entry also showed activity on 30 October that the owner had not made.

A sign-in that stays open for eight months with no device name is unusual. It fits one explanation best. The attacker wasn't signing in at all. He was using a copy of a browser session that was already signed in. That kind of copy is exactly what data-stealing malware takes from a computer. So the search moved from the mailbox to the PC.

**The antivirus program's own records.** The owner gave Claude read-only access to folders on the computer. Claude did not run a scan. It read the files where the antivirus program records its own work: every scan, every detection, every blocked website, and copies of everything it had quarantined.

Those files held the clue. In March the antivirus had blocked a connection to a website it classed as malicious advertising. The record named the program that tried to connect: `node.exe`, in a folder inside System32 called `IntelVersionHealthChecker-sbwvqr9`. Nobody had followed up on that line.

The folder was still on the disk. The scheduled task that used to start it was gone, but the antivirus had kept a quarantine copy. Claude read that copy, and all five of the task's instructions came out in full, including the two that switched off Defender's scanning and the two download addresses.

**Defender's settings log.** Microsoft Defender records every change to its own settings. Windows would not let Claude read that log directly, so the owner exported it: 1,629 entries, going back to the day Windows was reinstalled. What the log left out mattered as much as what it held. It showed the exclusions for PowerShell and System32 being removed in December, but never being added. It also showed Defender in passive mode for nine months.

**The certificates.** Next came the list of certificates the computer trusts to vouch for websites. Most carry the names of well-known companies. Five carried no name at all. Later, all 340 certificates on the machine were exported and checked against Microsoft's official list of trusted root certificates. Every one except those five could be explained: Microsoft's own, the antivirus program's, the keyboard maker's software, and the owner's electronic-signature provider.

**The browser.** Chrome held 13 profiles, one for each of the owner's email accounts. Every extension in every profile was a known one. Wherever Chrome showed an extension's ID number, it was checked against the official Chrome Web Store listing, and all of them matched. The one browser policy found was a setting that Microsoft's OneDrive app writes itself.

**The installer.** Once Defender was running again, its first full scan reached the owner's cloud drives. It flagged an old installer in a backup copy of a Downloads folder. Claude read the file without running it. That is where the Moscow signature turned up, and where the case connected to the published research described in section 4.

**The final check.** At the end, the owner ran a set of read-only commands that listed every service, every startup entry, every scheduled task and the computer's proxy settings. A proxy is a relay that internet traffic passes through. Almost everything belonged to known software. One item did not. The proxy setting was switched off, but it still held an address that points back to the computer itself: 127.0.0.1, port 60765. Which program wrote it is not known. The published research on this malware family describes a hidden relay of this kind running on the infected computer. The setting was removed.

**The second account.** The last piece came from the owner's own phone. Once the investment platform's records showed that the attacker had typed a valid authenticator code, the next question was where the app's lines were kept. The authenticator app answered it on its first screen. A small cloud icon with a check mark showed that backup was on. Tapping the owner's picture beside it showed the Google account the lines were copied to: a second, personal account that had never been checked. Its list of devices held the three Android devices described in section 5, signed in since 28 February. Nobody had looked at that list in nine months, because nobody knew that this account was the one holding the codes.

**Why the records found what the scans missed.** An antivirus scan checks each file against what is already known to be harmful. This malware was built to pass that test. Its main program is a real developer tool, its harmful part is encrypted, and Defender had been told not to look at its folder. So every scan came back clean, and the technicians who relied on scans found nothing. The records worked differently. They don't judge files. They show what actually happened on the machine and in the account. The antivirus history showed a detection that had been set to "ignore". Defender's log showed exclusions that appeared without ever being added. Google's device list showed a session that had been open since March with no device name. The certificate store showed five certificates with no owner's name. All of this had been sitting on the computer and in the account for nine months. Anyone who had opened these records in March could have found the malware then, months before the attacker tried to take the money. That is the main lesson of this section: when scans say a computer is clean but the problems continue, look at these records. Section 9 explains how.

### 8. Closing the doors

Finding the malware was only half the job. Every door the attacker had used, or could still use, now had to be shut. Following Claude's advice, the owner took these protective measures:

- Deleted the malware folder from System32. The scheduled task that had started it was already gone, because the antivirus had quarantined it in March.
- Removed the four Defender exclusions, including the ones for PowerShell and System32.
- Deleted the five nameless root certificates, and a leftover certificate from a VPN program that was no longer installed.
- Switched Defender's real-time protection back on alongside the other antivirus, with tamper protection on.
- Scheduled a full Defender scan for every Sunday at midnight.
- Turned on controlled folder access, a Windows feature that blocks unknown programs from changing protected folders, and added System32 to it.
- Deleted the fake TradingView installer from the cloud backup.
- Removed the stored proxy address and the leftovers of programs that had already been uninstalled.
- Switched on Enhanced Safe Browsing and secure DNS in the account's Chrome profile, and the antivirus program's browser extension in every profile.
- Changed the Google account password twice, the second time from an iPhone rather than from the PC.
- Turned the second sign-in step back on, with passkeys, Google Authenticator and sign-in prompts on the owner's iPhones.
- Signed out every session on every device, including the one from March and the one from Romania.
- Signed out the three strangers' Android devices from the second Google account, the one holding the authenticator backup, and changed that account's password from the iPhone.
- Switched off the authenticator app's backup.
- Moved the codes for the investment platform, the money-transfer service and the main business mailboxes to a different authenticator app that keeps no copy anywhere. Each website issued a new QR code, so every copy of the old lines stopped working, including any copy the attacker had taken.
- Changed the passwords of the main business mailboxes, and signed out an old unidentified device found in one of them.

Then came the question everyone asks after a cleanup: is the machine clean now? A full scan of 1,062,740 items on 12 December found nothing. But that scan came from the same product that had not noticed the malware folder in nine months, so its clean result proves only that nothing it recognizes is left.

That is also why Windows was not reinstalled a second time. The first reinstall had been trusted completely, and two minutes after it finished, the malware's folder was already on the disk. This time the machine was cleaned against the evidence, one finding at a time. A fresh reinstall stays in reserve for the day anything new turns up.

Those measures dealt with what had been found. The harder part was everything the malware could have touched without leaving a trace. The owner and Claude settled on one working rule: anything that passed through this computer during those nine months counts as exposed until it has been checked. That rule turned the cleanup from a one-time fix into a plan of work.

The plan runs outward from the machine. On the computer, the remaining system records are being read, the remote-access tool that support technicians once used is under review, and every program installed during the weeks of the attack is being confirmed or removed. In the browser, the same protection is going into every profile, not just one. Every password saved in Google's password manager, in every browser profile, is being deleted and then created again from a device the attacker never reached, such as the owner's iPhone. The owner's other mailboxes and accounts, personal and business, are getting the same audit the hacked one received. The investment platform's own records show how the attacker got in (section 5). The platform offers no text or phone confirmation of payments. Its alerts for new payees, wires and withdrawals can also go to a second email address, one the attacker never had.

Two habits will outlast the cleanup. Once a week, Defender's settings and its exclusion list get a quick look, because that is exactly where this malware hid for nine months. And the findings are going to the researchers who track this malware family, so that the next victim's antivirus has a better chance of recognizing it. The doors the attacker used are now shut. The rest are being checked one by one, and the machine will be looked at regularly, not only after the next break-in.

### 9. Reference

**Self-check list for Windows 11.** Each check takes a few minutes and needs no special tools.

1. **Defender exclusions.** Open Windows Security, then Virus & threat protection, then Manage settings, then "Add or remove exclusions" under Exclusions. On most home computers this list should be empty. An exclusion for PowerShell or for a Windows system folder is a serious warning sign.
2. **Is Defender actually on?** On the Virus & threat protection page, a notice that you are using another antivirus provider means Defender is not scanning in real time. Make sure that is your choice.
3. **Your antivirus history.** Open your antivirus program's history or detection log. Look for detections whose action was "ignore" or "allow", and for blocked connections made by programs you don't recognize, especially `node.exe`.
4. **Scheduled tasks.** Open Task Scheduler from the Start menu. Look for tasks that run as SYSTEM and start "on an event" rather than at a set time, and for tasks that run PowerShell with long strings of encoded text.
5. **System32 folders.** Look in `C:\Windows\System32` for folders with product-style names followed by a dash and random letters, especially any that hold `node.exe`.
6. **Trusted root certificates.** Type `certlm.msc` in the Start menu and open Trusted Root Certification Authorities, then Certificates. Look for entries with no company name, or with only a country code such as "US".
7. **Proxy settings.** Open Settings, then Network & internet, then Proxy. "Use a proxy server" should be off unless you set it up. An address of 127.0.0.1 with a port number you didn't set is a warning sign.
8. **Google account devices.** At myaccount.google.com, open Security, then "Your devices". Look for sign-ins with no device name, sign-ins from places you haven't been, and sessions that have been open for months.
9. **Gmail rules.** In Gmail, open Settings, then "See all settings". Check "Filters and Blocked Addresses" for rules you didn't create and senders you didn't block. Check "Forwarding and POP/IMAP" for forwarding you didn't set up. Look in Trash and Spam from time to time.
10. **Payment confirmations.** For every account that can move your money, find out how it confirms a new payee. If the only answer is email, ask what else it can offer.
11. **Authenticator backup.** Open your authenticator app. In Google Authenticator, a cloud icon with a check mark and your picture at the top right mean that your codes are being copied to a Google account. Tap the picture to see which one. Then check that account's devices, as in step 8, and look for any device you don't own, especially an Android device if you have none. If you want your codes kept only on your phone, tap the picture and choose "Use Authenticator without an account".

**Indicators from this machine.**
- Folder: `C:\Windows\System32\IntelVersionHealthChecker-sbwvqr9`
- Scheduled task: same name; runs as SYSTEM; triggered by every Application event log entry; adds Defender exclusions for PowerShell and its working folder.
- Download servers: `wideonplains[.]com`, `steadyfield[.]org`
- Connection blocked on 8 March 2026: `orneryspeed[.]pro` (74.117.179.27)
- SHA-256 of files in the folder:
  - `app.js` 40eab7c43abf65dfc4035d3bdf49ce2d5062d4404b7d53466876898c573f68ac
  - `preload.js` aaee9eb87984ca884617a521429ba564b74fb8c9b09408eec8227a705d1d002c
  - `build.zip` b222d6520ece9bb20b99e3f902b25079268885b53d8eda84028cdd82f0c09304
  - `node.zip` 740131dbee1c439dd3fd8c30cfd001e71f82e80e8840a138f5352a7b3edcf58d
- Installer: `installer.msi`, product "TradingView", built 16 May 2025 with WiX, signed "LLC Torgovyi Dom Energia", Moscow, through GlobalSign GCC R45 EV CodeSigning CA 2020. SHA-256 4e8dcef6a5c8c44a2910d0dc0b300f4d88ee5d4c71c9e5a710564062ca1c5f9f
- Five self-signed root certificates with subject "C=US" only, server authentication only, valid for two years and twelve hours. SHA-256:
  - d424370f6be13a211c392286efab13fdf7a47d0cd627c3ebf79b63c434a752a7
  - ea412c6815c220295dfb99fd0e5d8e456f1ed62126de313b5088666be4ec3cfd
  - 1438ab4b2cd188107a133a29496b53fb32f6ae31e8ef936ea7567514c9a1c9f1
  - 6dfb024d599bfe6bc498efbd949824cf1fcda9446a5378a812ca8821700cd45c
  - 7531b153d32… (full fingerprint not recorded)
- Stored proxy address: 127.0.0.1:60765 (origin unknown)
- A separate attempt, not the cause of this break-in: fake free-zone licence renewal invoices sent from look-alike domains. Meydan Free Zone's only official site is www.meydanfz.ae. The domains were `freezone-renewal[.]com`, `portal.meydanfze[.]com`, `mailer4-freezone-renewals[.]com`, `mailer5-freezone-renewals[.]com`, `uae-licensesrenewals[.]com`, `ae-invoice[.]com` and `ae-invoices[.]com`.

**Sources.**
- Check Point Research, "Sealed Chain of Deception: Actors leveraging Node.JS to Launch JSCeal", 29 July 2025. https://research.checkpoint.com/2025/jsceal-targets-crypto-apps/
- Check Point Research, "Breaking the Seal: Static Deobfuscation of JSCeal's Compiled V8 Bytecode", 2026. https://research.checkpoint.com/2026/breaking-the-seal-static-deobfuscation-of-jsceals-compiled-v8-bytecode/
- Microsoft Threat Intelligence, "Threat actors misuse Node.js to deliver malware and other malicious payloads", 15 April 2025. https://www.microsoft.com/en-us/security/blog/2025/04/15/threat-actors-misuse-node-js-to-deliver-malware-and-other-malicious-payloads/
- WithSecure, "WEEVILPROXY: An evasive and sophisticated malware campaign silently targeting crypto users across the globe". https://labs.withsecure.com/publications/weevilproxy
- The Hacker News, report on JSCeal noting its overlap with WEEVILPROXY and MeadowLocust, September 2026. https://thehackernews.com/2026/09/jsceal-malware-can-bypass-google.html
- Germán Fernández, public post tracing a social-network advertisement to a TradingView look-alike site and an installer signed "LLC Torgovyi Dom Energia". Joe Sandbox analysis 1712521.
- Microsoft Learn, "Microsoft Defender Antivirus compatibility with other security products". https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-compatibility
- The Hacker News, "Europol arrests SIM swappers in Spain and Romania", March 2020. https://thehackernews.com/2020/03/sim-swapping-fraud-hacking.html

## Part IV. Closing

No money was lost, and that was not because a security product worked. A bank's compliance rule held the wire for ten days. And the owner checked his Trash because he remembered how a break-in a year earlier had worked.

There is one more lesson, and it may be the most useful one. For nine months, scanners and the people running them found nothing. A remote support service spent three hours on the machine. A repair shop scanned it with several tools and reinstalled Windows, and two minutes after the new Windows started, the malware's folder was already on the disk. Two more support sessions followed, and the antivirus ran 26 scans. All of them relied on scanners, and a scanner can only flag what it already recognizes. In December the owner tried something different. He worked with Claude, an AI model, as a back-and-forth. He gave it access to the records, exported the logs it could not open itself, told it which programs, sign-ins and certificates were his, and made every change with his own hands. Claude read the records, connected them, and compared what it found with published research. The malware itself was caught within minutes. Its folder turned up a few minutes after the work on the computer began, and the task that launched it, the Defender exclusions that hid it and the installer it most likely came from all followed in the same evening session of about three hours. The five unexplained certificates turned up the next day. Antivirus software still has its place, and Defender is back on and scanning every week. But in this case, an AI model working together with the owner found in a single evening what scanners and professionals had missed for nine months.

What other people can take from this:
- **A reinstall is not proof of a clean machine.** After one, check Defender's exclusions and look for unfamiliar folders in System32.
- **Read your antivirus history, not just its green check mark.** A detection marked "ignore" can be the start of an infection.
- **Know whether Defender is actually on.** If Windows Security says you're using another antivirus, Defender is not scanning in real time.
- **Don't install trading or crypto apps from ads.** Go to the maker's own website.
- **After malware, treat every saved password as stolen.** Change them from a clean device, and sign out every session.
- **An authenticator code is not proof that it's you.** Any phone that holds a copy of the same line in an authenticator app shows the same six digits as yours, and in this case the attacker had a valid code. Never keep a picture of a set-up QR code on your computer. Find out whether your authenticator app backs its lines up to an online account. If it does, that account has to be guarded as closely as the codes themselves: check its list of devices for any you don't own. In this case the account holding the backup had three strangers' Android devices in it for months. Where a site offers a hardware security key or a passkey, prefer it: neither can be copied from a picture or typed into a fake page.
- **Text-message codes are the weakest second step.** If you keep backup codes, keep them off the computer, for example on paper.
- **Your mailbox is the key to everything else.** Check its filters, forwarding and blocked senders, and look in Trash and Spam from time to time.
- **"Sign in with Google" turns your Google account into the password for every site that uses it.** Here it let the attacker into the investment platform two minutes after taking the mailbox.
- **Ask your bank or platform how it confirms new payees.** A check that goes only by email doesn't help once someone else controls your mailbox.
- **Act fast.** The owner secured the mailbox and reported the wire within half an hour of finding it.

The checks in section 9 take minutes. On this computer, nine months went by without anyone running them.
