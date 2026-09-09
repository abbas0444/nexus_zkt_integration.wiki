# More than one door

Add one row per machine. A front door and a back door are two rows, and everyone
who uses either is treated as one person having one day.

## Why that matters

Somebody walks in the front at nine, out the back at one for lunch, in the front
again at two, and home out the back at six.

If each machine were read on its own, the front door would only ever see nine and
two — and would call the two o'clock punch a *departure*, because as far as it
knows the person never left. The back door would get its half wrong the same way.
You would end up with this:

| Time | Door | Wrong | Right |
|---|---|---|---|
| 09:00 | front | IN | IN |
| 13:00 | back | OUT | OUT |
| 14:00 | front | **OUT** | **IN** |
| 18:00 | back | **IN** | **OUT** |

So that is not how it works. **Every machine is read first**, all the punches are
put into one list in time order, and only then is each one called an arrival or a
departure. The order you list your devices in makes no difference to the result.

## Doors with a fixed direction

Each machine still keeps its own **In or Out** setting. A very common two-door
setup is an entry-only reader on the front and an exit-only reader on the back:

| Device Name | In or Out |
|---|---|
| `front-door` | `IN` |
| `back-gate` | `OUT` |

Each machine then says what it is, while everything else alternates around them.
You can mix fixed and automatic readers freely.

## Two readers in one lobby

Walking past two readers a few paces apart is **one arrival**, not an arrival and
a departure a minute apart. A punch within two minutes of the previous one — on
any door — is treated as the same event and dropped.

## Two devices, one address

Two machines cannot share an address on your network. But they very often share
one **public** address: the office router forwards port `4370` to the front door
and, say, `4371` to the back.

Put the same IP on both rows and give each its own **Port**:

| Device Name | Device IP Address | Port |
|---|---|---|
| `front-door` | `203.0.113.7` | `4370` |
| `back-gate` | `203.0.113.7` | `4371` |

On the router, forward each outside port to the right machine's LAN address on
port 4370.

Two rows with the same address **and** the same port are refused when you save.
That combination is one machine listed twice: it would be read twice, and its
punches would all be filed under whichever name came first, which looks exactly
like the other door has stopped working.

## Three or more

There is no limit. Everything above applies unchanged — every machine is read,
every punch joins the same list, and each keeps its own settings.

## Next

→ **[How IN and OUT are decided](How-IN-and-OUT-are-decided)**
