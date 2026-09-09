<div align="center">
  <img src="images/logo.png" width="88" alt="Nexus ZKT Integration">
  <h1>Nexus ZKT Integration</h1>
  <p><b>Your ZKTeco fingerprint machines, wired straight into ERPNext attendance.</b></p>
</div>

Punches go in one end, **Employee Checkin** records come out the other. No
exports, no spreadsheets, no typing. A front door and a back door are read as one
day, not two half-days.

![The Nexus ZKT workspace](images/workspace.png)

## Start here

| | |
|---|---|
| **[Installation](Installation)** | Get it onto your bench or Frappe Cloud site |
| **[Setting up your devices](Setting-up-your-devices)** | The three things to fill in before your first sync |
| **[More than one door](More-than-one-door)** | Two machines, one office — and two machines behind one address |
| **[How IN and OUT are decided](How-IN-and-OUT-are-decided)** | What happens when your device does not record a direction |
| **[Troubleshooting](Troubleshooting)** | Every message the log can write, and what to do about it |

## Which version do I need?

| Your ERPNext / HRMS | Branch |
|---|---|
| **16** | [`version-16`](https://github.com/abbas0444/nexus_zkt_integration/tree/version-16) — the default |
| **15** | [`version-15`](https://github.com/abbas0444/nexus_zkt_integration/tree/version-15) |

Both carry the same features. Only four files differ between them, and none of
them is Python.

## What a run does

1. **Look up your people.** Collect the *Attendance Device ID* of every **Active**
   employee.
2. **Read the devices.** Pull each machine's log and keep only those people's
   punches. Punches from unknown or inactive users are ignored.
3. **Write the check-ins.** Put every punch from every machine into one list in
   time order, then create one **Employee Checkin** each, marked IN or OUT. A
   punch already recorded is skipped, so a repeat run never doubles anything.

Everything is written to the **Nexus Attendance Log**.

![Employee Checkin records created by the app](images/employee-checkin.png)

## Getting help

- **[Report a bug or ask for a feature](https://github.com/abbas0444/nexus_zkt_integration/issues)**
- **[Changelog](https://github.com/abbas0444/nexus_zkt_integration/blob/version-16/CHANGELOG.md)**

Licensed under MIT — free to use, change and sell.
