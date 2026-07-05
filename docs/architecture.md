# AshpanOS — Architecture Overview

_last updated: sometime in April, definitely before the Mercy General incident_
_maintained by: Yusuf (that's me) — ping me if anything here is wrong, I'll fix it eventually_

---

## What Even Is This

AshpanOS is the control and monitoring layer for steam plant operations in hospital facilities. Not the glamorous part of healthcare infrastructure. Not the part anyone budgets for. The part that, when it breaks at 3am in February, means autoclave sterilization goes down, heating loops fail, and suddenly the OR is unusable.

I started this after working a six-week contract at a regional hospital that was still running their boiler monitoring on a Windows XP box with a USB-serial dongle held in place with electrical tape. There was a Post-it note on the monitor that said "DO NOT REBOOT." That was the documentation.

So. Here we are.

---

## Why Five Languages (this was not intentional, do not let Fatima tell you it was intentional)

The honest answer is that the system grew in layers, each layer added under a different kind of pressure, and at no point did anyone sit down and say "yes, five languages, that's the plan." Here's how it actually happened:

### 1. C — the sensor polling layer (`/kern/`)

The PLCs and sensor interfaces speak Modbus. Modbus doesn't care about your feelings or your garbage collector. C was the only real choice here. We're doing 10ms polling loops on flow meters, pressure transducers, steam trap monitors. A JVM pause would be a facilities incident.

There's maybe 4,000 lines of C in here and I am not proud of all of it. Some of it was written when I was on my third coffee and running on two hours of sleep during a site retrofit at St. Augustin. You'll know which functions those are because the variable names get increasingly abstract.

```
// этот раздел стабилен, не трогай — Y.K. 2024-11-03
// (do not ask me why it works, I tested it for 3 days and gave up asking)
```

See: `CR-2291` for the blowdown sequence logic that I still don't fully understand but cannot break.

### 2. Rust — the message bus (`/bus/`)

Added in the v0.4 rewrite after the C message queue implementation had a race condition that dropped pressure alerts under high load. Lost a week to that. Dietrich found it, I owe him a beer, he has not forgotten.

The bus handles routing between the sensor layer, the control logic, and the dashboard. Zero-copy where possible. I chose Rust because I was tired of being afraid of the memory stuff and wanted the compiler to yell at me instead of production.

There are still some `unwrap()` calls I haven't cleaned up. JIRA-8827 is tracking that. Theoretically.

### 3. Python — control logic and rule engine (`/logic/`)

Okay look. The rule engine for boiler sequencing, load balancing, and alarm escalation needed to be something that a facilities engineer could *read*. Not necessarily modify — that's what I'm for — but read. Show to a chief engineer and have them say "yes, this is what happens when Header 2 pressure drops below 80 PSI." That conversation cannot happen in Rust.

Python also made it easy to iterate. The alarm logic has changed probably forty times based on feedback from actual plant operators. You cannot do that velocity in a compiled language, or at least I can't.

```python
# TODO: ask Miriam about the steam trap failure classification thresholds
# she has opinions and they are probably right — blocked since March 14
```

### 4. TOML — primary configuration format (`/config/`)

This one was intentional. TOML for everything that plant operators configure: alarm setpoints, equipment IDs, shift schedules, escalation contacts. It's readable. It's not YAML (I have been bitten by YAML indentation bugs in production more times than I will admit publicly). It's not JSON (no comments = no explanations = someone misconfigures a setpoint at 2am and doesn't know why).

If you hate TOML I don't want to hear it.

### 5. Lua — dashboard scripting and custom display logic (`/ui/scripts/`)

This one I have to defend every time. The dashboard is built on top of a Grafana fork that exposed Lua for panel scripting, and then we started using it for the custom operator display pages, and then somehow it became the thing facilities managers use to configure their shift-handover summaries, and now there's about 800 lines of Lua that I didn't write and cannot fully audit.

Nkechi wrote most of it. She learned Lua in a weekend. I have complicated feelings about this.

---

## System Diagram (approximate, last verified Q3 2025)

```
[ PLCs / Sensors ]
       |
       | Modbus TCP / Serial
       v
[ kern/ — C polling layer ]
       |
       | internal socket
       v
[ bus/ — Rust message router ] <——— [ logic/ — Python rule engine ]
       |                                        |
       | WebSocket                      alarm escalation
       v                                        |
[ Dashboard — Grafana + Lua ]          [ SMS/email/pager ]
       |
  operators
```

This is simplified. The actual data flow has a Redis instance in the middle that I keep meaning to document. See `#441` (internal Notion, ask me for access).

---

## Data Stores

**Redis** — live sensor values, last-known-good cache, alarm state. TTLs set aggressively because stale pressure readings are worse than no readings.

**TimescaleDB** — time series for trending, compliance logs, and post-incident review. Postgres under the hood so at least I know how to debug it.

**SQLite** — equipment registry, maintenance records, site config. Per-installation. Yes I know, yes it's fine for this use case, no I'm not switching to Postgres for a 40-table schema that gets maybe 200 writes a day.

---

## Deployment

Single-binary-ish. The Rust bus binary is the "main" process, it forks the Python logic engine and manages the C sensor daemon. Lua runs inside Grafana. It's not clean but it works and I've shipped it to eleven hospital sites now without incident.

Runs on a hardened Ubuntu 22.04 image on whatever industrial PC the facilities department had. Usually a Beckhoff or an OnLogic box. Sometimes something terrifying from 2011 with 2GB RAM that somehow still clears the minimum spec.

```
# do not run this on shared infrastructure
# this is for dedicated edge hardware only
# я уже объяснял это три раза — если снова спросите, покажу переписку
```

---

## What I Would Do Differently

Honestly? Probably not much on the language side. The polyglot thing is annoying for onboarding but each layer is doing something different enough that the tool choices make sense in context.

What I *would* do differently: write the documentation from the start instead of trying to reconstruct it eighteen months later at 2am while a production alert is going off in a different tab.

아무튼 — the system works. Don't touch the blowdown sequencer.

---

## Contact / Ownership

- **Yusuf Karimi** — everything in `/kern/`, `/bus/`, `/logic/`, overall architecture
- **Nkechi Obi** — `/ui/scripts/`, dashboard templates, operator UX
- **Dietrich Müller** — on-call rotation, site deployments, the person who actually understands the TOML config inheritance model because he wrote it and did not document it

For emergencies: check the RUNBOOK.md first. If the runbook doesn't cover it, call Dietrich. If Dietrich doesn't answer, call me. If I don't answer, you're on your own and I'm sorry.

---

_این سند کامل نیست و احتمالاً هرگز کامل نخواهد شد._