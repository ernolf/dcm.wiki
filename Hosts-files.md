# Hosts files

dcm keeps its host records in a **directory**, not in a single file: `addn-hosts = /etc/dnsmasq.d/hosts` makes dnsmasq load every file in it, which is what lets one page of the UI own one file.

| File | Page | Owner | Purpose |
|---|---|---|---|
| `hosts/local` | Hosts | `www-data` | LAN hosts, including one entry per cluster node |
| `hosts/vms` | Virtual Machines | `www-data` | virtual-machine records, relocatable between subnets |
| `hosts/isolated` | Isolated Hosts | `root` | phone-home endpoints pinned to `127.0.0.1`, read-only in the UI |

All three are ordinary dnsmasq hosts files — one `<ip> <name>` record per line, `#` disables a line. The UI's add, edit, enable/disable and delete actions write exactly that, and lines it does not own (a hand-written comment header, for instance) stay untouched. All three are synced to every node.

## hosts/local — and why the nodes belong in it

`hosts/local` must contain one line per node mapping its hostname to its IP — `dcm-cli` reads these to generate each node's `listen.conf`:

```
192.168.2.10  node-a
192.168.2.11  node-b
```

That is the single source of truth for the listen addresses: no node IP is written into dcm itself, and `listen.conf` is the one file never copied between nodes — it is regenerated locally after every sync.

## hosts/vms — subnet relocation

VMs in `hosts/vms` keep a fixed last octet across all networks. When the laptop connects to a different network, one click in `vms.php` replaces all IP prefixes while preserving last octets.

```
192.168.78.40  freetz        →   10.1.10.40  freetz
192.168.78.50  freetz-linux  →   10.1.10.50  freetz-linux
192.168.78.84  vm-ubuntu     →   10.1.10.84  vm-ubuntu
192.168.78.85  vm-2404       →   10.1.10.85  vm-2404
```

*(Interim solution: a future version will drop manual relocation and auto-detect the network, so a VM is always reachable by name no matter which connected network it is started in.)*

## hosts/isolated — quarantined names

Software *phone-home* endpoints (e.g. the license-check servers of Acronis, Adobe, …) pinned to `127.0.0.1` so those lookups fail silently. This is **not** an ad-blocking list; ad-list blocking is a separate, still-planned feature (see [[Roadmap]]).

The file is root-owned and the page is read-only by design. Editing it in the UI would require `hosts/isolated` to be owned by `www-data`.

## Hosts files versus `address=`

A hosts file answers per **name**, and a name it knows wins over an `address=` line covering the same domain. `address=` answers a whole domain from one fixed address and belongs to the **Fixed Addresses** page; since dnsmasq 2.86 it needs a matching `local=/domain/` to keep other query types from being forwarded upstream. Both rows are documented in [[Directive catalog]].
