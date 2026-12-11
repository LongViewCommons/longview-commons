# Information & Data: Own What You Would Miss Most

*Part of the [Longview Commons](README.md) — practical independence for ordinary households.*

Most of what a modern household depends on is not food or heat. It is data:
family photographs, scanned documents, medical records, school files, money
records, the passwords that guard all of it, and the software needed to open
any of it. None of that feels fragile day to day. All of it can be — quickly,
and in a way that is hard to undo.

This guide is the information-and-data layer of practical independence: keeping
the digital things you would actually miss alive, accessible, and under your
control. It is written for ordinary households, not IT staff. The goal is not
paranoia; it is the quiet confidence of knowing that if a company folds, a
service shuts down, or a device dies, the things that matter to your family
survive — because you kept them, in a form you can still open.

> **The one idea to keep:** data you cannot open is data you do not have. A
> photo locked in a dead service, a password you cannot remember, a document
> in a format no longer supported — each of these is a dependency wearing the
> costume of a possession. Own your data by keeping copies you can read yourself,
> for as long as you can read them yourself.

**A note on sources.** The identity-protection steps in this guide come from the
U.S. Federal Trade Commission and [IdentityTheft.gov](https://www.identitytheft.gov/),
the federal government's one-stop identity-theft recovery resource. The password
guidance reflects [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html),
the standard U.S. government reference for authentication. Where this guide
recommends specific software, it points to open tools already verified in the
[catalog](CATALOG.md).

---

## 1. Know what you would actually miss

Before securing anything, list what matters. Most households discover the list
is shorter than they feared and more valuable than they realized. (The
[data inventory & backup log template](TEMPLATES.md) is a fill-in sheet for all
of this.)

Write down, honestly:

- **Photos and videos** — family pictures, the ones that exist only on a phone
  or in one cloud account.
- **Important documents** — birth and marriage certificates, passports, deeds,
  insurance policies, wills, medical records, tax returns.
- **Money records** — account statements, receipts for big purchases, warranty
  docs, the record of what you own and where it is.
- **Credentials** — the passwords to email, banking, government services, and
  anything else that controls access to your life.
- **The things that open it all** — the software, accounts, and formats needed
  to read any of the above five years from now.

The last item is the one people skip, and it is the one that bites. A document
saved in a format that no longer has software to open it is a document you have
lost, even though the file still "exists."

---

## 2. Make copies that survive (the backup habit)

The single most protective habit in this guide is simple: **keep more than one
copy of anything you would miss, in more than one place, in a form you can open
without asking permission.**

A widely used rule of thumb is "3-2-1":

- **3** copies of the important data — the original plus two backups.
- **2** different kinds of storage — so one hardware failure or one bad day
  does not take out all copies.
- **1** copy off-site — a second location, so a fire, flood, or theft of the
  house does not erase everything at once.

For a household, that can be as simple and as concrete as:

- The photos and documents on your main computer **and** on an external drive
  that lives in a different room (or a fireproof box).
- **And** a second copy somewhere else — a relative's house, a safety-deposit
  box, or a trusted encrypted cloud service you can export from at any time.

The point is not the exact numbers; it is the habit of *redundancy across
places and formats*. One copy is no copies.

**Test your backups.** A backup you have never restored is a hope, not a plan.
Once or twice a year, pick a file or a folder and actually restore it from your
backup. If it opens, your backup works. If it does not, you just found out —
cheaply — that it did not.

---

## 3. Keep copies in formats you can still open

Owning data means being able to *read* it decades from now, not just store it.
Prefer open, documented formats over proprietary ones whenever you have a
choice, because open formats do not depend on one company staying in business.

Practical defaults for a household:

- **Documents:** plain text (`.txt`) or PDF for anything you want to last. A
  `.txt` file will open on almost anything for the next fifty years; a document
  in a defunct word-processor format may not open at all.
- **Photos:** keep the originals. If a service compresses or re-encodes them,
  save the original file too. JPEG and PNG are widely supported and likely to
  stay so.
- **Contact and calendar details:** export them (as VCF/ICS or CSV) rather than
  trusting one account to hold them forever.
- **Passwords and secrets:** never store these in a plain document or a photo
  on your phone. Use a password manager (next section).

The open tools in the [catalog](CATALOG.md) — things like
[Kiwix](https://github.com/kiwix/kiwix-android) for offline libraries and
open file formats — exist precisely so that knowledge does not depend on a
single company's servers.

---

## 4. Guard the keys: passwords and accounts

Your passwords are the keys to your digital life. If they fall, everything
behind them can fall too — email (which resets everything else), banking,
government services.

The current U.S. government guidance (NIST SP 800-63B) changed the conventional
wisdom, and its advice is friendlier and stronger at the same time:

- **Length beats complexity.** A long passphrase you can remember — several
  random words strung together — is stronger than a short password full of
  symbols you will forget. NIST explicitly recommends *against* forcing
  arbitrary character rules, because they push people into weak, predictable
  workarounds.
- **Do not reuse passwords** across sites. If one site is breached, every other
  account using that same password is exposed. Reuse is how one leak becomes
  fifty.
- **Use a password manager.** This is the practical answer to "how do I have a
  different long password for everything." You remember one strong master
  password; the manager remembers the rest. Open-source options like
  [KeePassXC](https://keepassxc.org/) keep your passwords in an encrypted file
  you own, rather than in a company's cloud.
- **Turn on multi-factor authentication (MFA)** wherever it is offered —
  especially for email, banking, and government accounts. MFA means a stolen
  password alone is not enough to get in. Where possible, prefer an
  authentication app or a hardware security key over SMS text messages, which
  can be intercepted or ported by a scammer.
- **Let the manager change passwords for you** when a site is breached, and do
  not rotate passwords on a fixed schedule unless a specific account shows
  signs of compromise — constant forced changes push people toward weaker,
  predictable passwords.

**The one password that matters most** is the master password to your password
manager (and to your email). Make it a long passphrase, protect it with MFA,
and never write it where a thief would find it.

---

## 5. Protect your identity before and after a breach

Identity theft is one of the fastest ways a household's stability is destroyed.
The Federal Trade Commission and IdentityTheft.gov give concrete, free steps.

**Before anything happens — make it harder to steal:**

- **Freeze your credit.** A credit freeze makes it much harder for a thief to
  open new accounts in your name, and it is free to place and to lift. You do
  it separately with each of the three credit bureaus. If you are ever truly
  worried, this is the highest-leverage step.
- **Order your free credit reports** regularly and check for accounts or
  inquiries you do not recognize.
- **Be skeptical of unsolicited contact.** The FTC warns that scammers
  impersonate the agency and other institutions: *"the FTC will never threaten
  you, say you must transfer your money to 'protect it,' or tell you to withdraw
  cash or buy gold and give it to someone. That's a scam."* No real agency or
  bank will ever ask you to move money to "protect" it.

**After a breach or if your identity is stolen:**

- Go to [IdentityTheft.gov](https://www.identitytheft.gov/) — the federal
  government's one-stop recovery site. It walks you through a personal recovery
  plan, pre-fills the forms and letters, and tracks your progress.
- If your Social Security number was exposed, order your free credit reports
  and check for accounts you do not recognize.
- Place a credit freeze or fraud alert so a thief cannot open new accounts.
- If the company affected offers free credit monitoring or identity-theft
  insurance as part of the breach, take advantage of it.
- Report fraud at [ReportFraud.ftc.gov](https://reportfraud.ftc.gov/).

Keep the recovery path boring and ready: know now where your important
documents are, so that if you ever need them in a hurry, you are not also
searching for them.

---

## 6. Reduce the lock-in (own the exit)

Every service that holds data for you is a dependency. That is not always wrong
— convenience is real — but it is safer when you can *leave*.

- **Know how to export.** Before you put family photos or documents into a
  service, check that you can get them back out (as original files, not a
  locked format). A service you cannot export from is a service that owns you.
- **Prefer open, self-hostable tools where it is reasonable.** The catalog lists
  open alternatives for much of this — cloud storage you can run yourself,
  offline knowledge libraries, open communication tools. You do not have to run
  all of them; the point is to *know the exit exists*.
- **Keep a current inventory of your accounts.** A simple, private list of the
  services you use and the email address for each makes it far easier to act
  fast if one is breached or shut down — and far easier for the people who
  love you to help if something happens to you.

This is the same principle as the [repair](REPAIR.md) and [community](COMMUNITY.md)
guides in another form: the goal is not to reject the modern world, but to make
sure that when it changes direction, your family is not stranded.

---

## 7. A realistic first weekend

You do not have to do all of this at once. The households that get the most
protection out of this guide start small and concrete:

1. **List what you would miss** (section 1). Thirty minutes, pen and paper.
2. **Make a second copy** of your photos and important documents on an external
   drive that lives somewhere other than your main computer (section 2).
3. **Start a password manager** and move your most important accounts into it —
   email and banking first (section 4).
4. **Turn on MFA** for email and banking (section 4).
5. **Order a free credit report** and look at it (section 5).

That is a real, meaningful step up in independence — and every one of those
steps survives you, because the copies, the manager, and the reports are things
your family keeps, not rents.

---

## Sources

- [IdentityTheft.gov — report identity theft and get a recovery plan](https://www.identitytheft.gov/) (Federal Trade Commission)
- [FTC — What To Do After a Data Breach](https://consumer.ftc.gov/media/79862)
- [ReportFraud.ftc.gov](https://reportfraud.ftc.gov/)
- [NIST SP 800-63B — Authentication: Memorized Secret Verifiers](https://pages.nist.gov/800-63-3/sp800-63b.html)
- Open tools referenced: see the [catalog](CATALOG.md) (KeePassXC, Kiwix, and self-hostable storage/communication tools)

---

*This guide is part of the Longview Commons and is licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA
4.0)](LICENSE.md). You are free to share it, adapt it for your household, and
teach it — under the same terms. See [CONTRIBUTING.md](CONTRIBUTING.md).*