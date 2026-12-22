# xutuv

Dual stack record checker CLI: xutuv compares A and AAAA entries across your hostnames and finds services reachable over only one protocol.

I wrote xutuv when half our mobile users could not reach a new endpoint that had no version four address. It is a single Python module.

## Manual

- USAGE.md for the switches
- DESIGN.md for the pairing logic
- FAQ.md about address families
- CHANGELOG.md for release differences
- EXAMPLES.md with host lists and reports
- releases and a wiki are kept with the project

## Why pairing matters

Clients try both families and use whichever connects first. A stale AAAA entry pointing at a decommissioned box therefore produces intermittent slowness for some visitors, while your own laptop, stuck on version four, sees nothing wrong.

## Installing

```sh
pipx install ./xutuv
```

Python 3.11, using the resolver that ships with the operating system.

## Using it

```sh
xutuv pair --hosts fleet.txt --probe 443
```

As a library:

```python
from xutuv import survey

for row in survey(["shop.corp.internal"], port=8443):
    print(row.name, row.v4_ok, row.v6_ok)
```

The command ends with 0 if every host is paired and answering, 7 for gaps, and 11 if resolution itself failed.

## Switches

| Switch | Result |
|---|---|
| `--probe 443` | open a connection on each address |
| `--wait 2.5` | seconds before an attempt is abandoned |
| `--allow-v4-only list.txt` | accept known single family hosts |

## Findings you may see

- A name with several addresses where one refuses connections.
- An IPv4 mapped value published as AAAA, which clients cannot use.
- Differing lifetimes on the two record sets, causing staggered cutovers.

## Questions

**Does it need a version six uplink?**
Probing does; without one those columns read `skipped`.

**Can it read a zone file instead?**
Yes, with `--from-zone`.

**Is the report stable?**
Hosts are printed in input order.

**How many hosts can it take?**
A thousand finish in under a minute at the default concurrency of 50.

## What it leaves out

Routing quality and path MTU problems are outside a simple connection attempt.

## Contributing

Paste the row that looks wrong together with what `dig` shows for that name.

## Notes on address families

Publishing AAAA is a promise that the service listens there. Firewalls often have a separate rule set for the newer protocol, and it is commonly forgotten. Some mail receivers demand reverse entries for sending addresses on version six. Networks with translation can synthesise AAAA answers, which masks a missing record during office trials. Load balancers may accept one family and reset the other.

## Sample survey

```
host                  A   AAAA  v4     v6
shop.corp.internal    2   2     ok     ok
api.corp.internal     1   0     ok     -        v4 only
img.corp.internal     1   1     ok     refused
mail.corp.internal    1   1     ok     timeout
4 hosts, 3 need attention
```

## Verification

A stub resolver with scripted answers and local listeners reproduces each finding, so no real network is involved in a build.

## Decisions

A missing address and a dead address are reported differently, as their fixes differ. Exceptions live in a file under version control, where someone can review why they exist.

## Versions

- 1.1: zone file input.
