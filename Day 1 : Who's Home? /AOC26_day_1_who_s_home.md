---
event: Advent of Cyber 2026
day: 1
title: Who's Home?
date: 2026-12-01
---

# Advent of Cyber 2026 — Day 1: Who's Home?

> **Target Host:** `MCSKIDY-PC`  
> **Event Window Audited:** `30/11/2026 18:00` – `01/12/2026 08:00` (`dd/MM/yyyy`)  
> **Flag Captured:** `THM{b3tt1_d4ngs_l0ck3d_0ut}`

## Executive Summary

Wareville emptied out on November 30 at 18:00, leaving behind a quiet town and a noisy Security log on `MCSKIDY-PC`. By correlating account creation events (`4720`), overnight logons (`4624`), internal emails, and sticky notes on the Notice Board, we separated legitimate holiday activity from an unauthorized account (`betti_user`). Disabling `betti_user` locked out the intruder and surfaced the flag.

## Investigation & Walkthrough

### Phase 1: Baseline Users & Privileges

We started in **Local Users and Groups** on the desktop to map out local accounts under **Users** and check who holds high-privilege access inside **Administrators**.

### Phase 2: Hunting in the Security Log

Inside **Event Viewer** (Security log), we filtered for two key Windows security events using `dd/MM/yyyy` timestamps:

#### Account Creation (`Event ID 4720`)

| New Account | Created By | Timestamp | Initial Read |
| :--- | :--- | :--- | :--- |
| `holly` | `vihari` | `18/11/2026 11:20:14` | Normal daytime onboarding |
| `betti_user` | `Administrator` | `29/11/2026 23:47:36` | Late-night creation via built-in `Administrator` |
| `buzz` | `vihari` | `30/11/2026 10:05:22` | Daytime onboarding by IT Lead |

#### Overnight Logons (`Event ID 4624` — `30/11 18:00` to `01/12 08:00`)

| Account | Logon Type | Timestamp | Initial Read |
| :--- | :--- | :--- | :--- |
| `vihari` | `10` (Remote) | `30/11/2026 22:15:31` | Remote session during holiday period |
| `svc_backup` | `5` (Service) | `01/12/2026 02:00:03` | Automated background/service logon |
| `betti_user` | `10` (Remote) | `01/12/2026 03:12:47` | Early-morning remote logon |

### Phase 3: Alibi Verification (Mail & Notice Board)

Before touching any account, we checked **Mail** and the **Notice Board** to see who actually had a reason to be active:

- **`vihari` — Cleared:** HR's *Employee of the Month* email (`30 Nov, 15:42`) highlights Vihari as IT Lead handling new starters and explicitly notes she will log in remotely over the holidays to watch the systems.
- **`buzz` — Cleared:** A Notice Board note (*"Welcome to our new intern, Buzz! Be nice, it's his first week."*) and the Secret Santa email (`25 Nov, 10:00`) confirm he is a new intern.
- **`holly` — Cleared:** Her out-of-office reply (`30 Nov, 14:10`) and a Notice Board reminder (*"Holly is off until 2 Jan."*) explain her Town Records status.
- **`svc_backup` — Cleared:** The Notice Board states *"Backups run every night at 2am."*, lining up with the `02:00:03` service logon.
- **`betti_user` — Uninvited Guest:** Zero mentions in Mail or on the Notice Board. Worse, Vihari's notice warns that the built-in `Administrator` account is for emergencies only—yet `Administrator` created `betti_user` near midnight (`23:47:36`), and `betti_user` logged in remotely at `03:12:47`.

> [!danger] Suspect Identified: `betti_user`
> Created late at night under `Administrator` with no operational alibi and followed by an early-morning remote logon (`Logon Type: 10`).

### Phase 4: Containment & Flag

1. Opened **Local Users and Groups** $\rightarrow$ **Users** and double-clicked `betti_user`.
2. Checked **Account is disabled** under the **General** tab and clicked **Apply**.
3. Retrieved the flag from the resulting prompt.

## Answers & Flag

| Prompt | Answer |
| :--- | :--- |
| Who is the Employee of the Month? | `Vihari` |
| Who is the new intern? | `Buzz` |
| Flag after disabling the imposter's account | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

## Key Takeaways

- **Context beats raw log volume:** Event IDs `4624` and `4720` alone look ambiguous until paired with internal comms, schedules, and role context.
- **Watch privileged account usage:** Account creation by the built-in `Administrator` outside normal workflows is a strong signal to investigate further.

## Cross-References

- [[Windows Event Logs - 4720 and 4624]]
- [[Local Users and Groups Account Triage]]
