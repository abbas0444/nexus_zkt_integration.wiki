# How IN and OUT are decided

## When your machine tells you

A ZKTeco machine records a *punch direction* with every punch **if** its Punch
State option is switched on. On an F22 that is:

> Menu → System → Attendance → Punch State Options → Manual or Auto

When it is on, direction `0` and `4` become **IN**, and `1` and `5` become
**OUT**. The app believes the machine and stops there.

## When it does not

Most machines are left with Punch State **off**. They then report `255` for every
punch, which means "no opinion".

With **In or Out** set to `AUTO`, the direction is worked out per person, across
every door they used:

- the **first** punch of the day is **IN**, the next **OUT**, the next **IN**, and
  so on;
- an **IN** more than **14 hours** old is treated as a day somebody forgot to
  close, so the next punch starts a fresh **IN** rather than closing yesterday at
  breakfast time;
- a second punch within **2 minutes** of the last one is the same finger pressed
  twice, and is ignored.

Those last two rules are what keep the alternation honest. Without the fourteen
hour limit, one forgotten punch-out would corrupt every day after it. Without the
two minute window, a double press would record a shift lasting seconds.

## When you want to force it

Set **In or Out** on the device row:

| Setting | What happens |
|---|---|
| `AUTO` | The rules above. Right for almost everyone. |
| `IN` | Every punch from this machine is an arrival. For an entry-only reader. |
| `OUT` | Every punch is a departure. For an exit-only reader. |
| `None` | Punches are stored with no direction at all. Your Shift Type decides. |

`IN` and `OUT` override the machine's own reported direction too.

## Changing the limits

Both live at the top of
[`punch.py`](https://github.com/abbas0444/nexus_zkt_integration/blob/version-16/nexus_zkt_integration/nexus_biometric_attendance/punch.py):

```python
DEFAULT_REPEAT_WINDOW = timedelta(minutes=2)
DEFAULT_OPEN_SHIFT_LIMIT = timedelta(hours=14)
```

A night shift running longer than fourteen hours is the usual reason to raise the
second one.

## What is never changed

Check-ins that already exist are never modified, and never duplicated. If you want
IN/OUT on check-ins that were created before you installed this, delete those
records and sync again — the punches are still on the machine.
