# bert

`bert-dump` reads, decodes and archives the platform's BERT error record, so that a
machine which dies without leaving a kernel message leaves something behind anyway.

A Linux system that hangs or loses power abruptly writes no shutdown sequence, no panic
and often nothing at all to the journal. Firmware does keep a record: the ACPI
**BERT** (Boot Error Record Table) points at a region where the platform stores a
Common Platform Error Record describing the error it detected. Linux reads that region at
boot and, for anything larger than 1,024 bytes, prints only a count:

```text
kernel: ACPI:  BERT 0x0000000045B6F000 000030 (v01 INSYDE TGL-ULT  00000001 ACPI 00040000)
kernel: BERT: [Hardware Error]: Skipped 1 error records
kernel: BERT: Total records found: 1
```

This tool turns those bytes into fields: severity, which subsystem reported the error,
which firmware record it references, and the raw vendor payload.

## Install

```bash
sudo install -m 0755 bert-dump /usr/local/bin/bert-dump
sudo install -m 0644 bert-capture.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now bert-capture.service
```

`bert-capture.service` is a oneshot unit ordered before `multi-user.target`. The BERT
region is populated at POST and readable during the boot that follows an event, so
capturing early in every boot archives every future event — including events that leave
the machine unable to come back on its own. On a clean boot the region holds no record
and the unit is a no-op.

Archives are written to `/var/log/bert/<timestamp>/`, one directory per boot, so the
directory listing becomes a timeline of every boot the machine has taken:

```text
cper.bin     the raw region, exactly as the firmware wrote it
report.txt   the decoded report
no-bert.txt  written instead, when the firmware published no BERT table
```

The `no-bert.txt` case is evidence, not an error. Intel/INSYDE firmware publishes the BERT
table only when it has a boot error to report, so an absent table means the boot carried
no firmware-level error record — which is exactly what distinguishes a platform-level stop
from an OS-level freeze.

## Usage

```bash
sudo bert-dump                     # capture, decode, archive
sudo bert-dump --dir /tmp/bert     # archive elsewhere
bert-dump --file cper.bin          # re-decode an archive, no root needed
bert-dump --selftest               # verify both decoders on synthetic records
```

`bert-dump` reads `/dev/mem` at the address the BERT table gives. With
`CONFIG_STRICT_DEVMEM=y` this is normally permitted for the region, because it lies in
e820 *reserved* memory rather than System RAM; if the read returns `EPERM`, boot once
with `iomem=relaxed`.

## The two record encodings

The region is not always a CPER. Both forms occur:

| Form | Header | Entries | Notes |
|---|---|---|---|
| ACPI/HEST generic error status block | 20 bytes | 72-byte entry headers + payload | `data_length` at `+0x0c`, block severity at `+0x10` |
| UEFI CPER | 128 bytes | 72-byte section descriptors | signature `CPER` at offset 0 |

The HEST entry header is 16-byte section type GUID, 4-byte severity, 2-byte revision,
validation bits, flags, 4-byte payload length, 16-byte FRU id, 20-byte FRU text, and 8
extension bytes. Getting that header size wrong makes the second entry appear to start in
the middle of the first payload, which is exactly the failure mode this tool had in its
first version.

The kernel does not print large records because `drivers/acpi/apei/bert.c` caps its
message at 1,024 bytes; a 3,280-byte record is counted and skipped. `Skipped N error
records` is therefore a size limit, not a decode failure.

## Firmware record GUIDs

`Firmware Error Record Reference` payloads begin with a type byte, a revision byte, 14
reserved bytes and a record identifier GUID. GUIDs the tool names:

| GUID | Meaning |
|---|---|
| `8f87f311-c998-4d9e-a0c4-6065518c4f6d` | Intel SoC Firmware Error Record Type 2 (Windows WHEA: `FirmwareRecordExt` / `SocFirmwareType2`, seen in `0x124` firmware buckets) |

Other GUIDs print as raw values. Everything after the 32-byte preamble is vendor data.

## Case study: Framework Laptop 13, 2026-12-06

A Framework 13 (11th Gen i7-1165G7, BIOS 03.07) stopped at `22:04:31.515` mid-write, with
no shutdown sequence, a `wtmp` `crash` record, an ext4 journal to recover and a dirty FAT
boot sector. It came back at `22:07:22` after a manual power cycle. Boots `-4` through
`-1` printed no `BERT` line, so the region was empty before the stop; the record captured
at `22:47` therefore belongs to that event.

The region divides exactly, with no padding:

| Offset | Size | Part |
|---|---|---|
| `0x000` | 20 | status block: `data_length` 3280, `error_severity` 1 (fatal) |
| `0x014` | 72 | entry 1 header: `Firmware Error Record Reference`, fatal, rev `0x0300` |
| `0x05c` | 2592 | entry 1 payload: type 2, rev 2, id `8f87f311-…` |
| `0xa7c` | 72 | entry 2 header: same type, fatal, payload 544 |
| `0xac4` | 544 | entry 2 payload: type 2, rev 2, id `8f87f311-…` |
| | **3300** | region |

Conclusion: the platform classified the failure as a **fatal SoC firmware error**. No
processor machine-check section, no PCIe section, no memory section — so the SSD
(SMART: `PASSED`, zero media errors) and the kernel were not what the platform blamed.
The remaining lever is firmware: BIOS/EC `3.23 → 3.24`.

## Catching a power-off

A spontaneous power-off leaves nothing in the journal, nothing in pstore and no BERT
record: the OS never sees it and the firmware does not classify it. All that survives is
whatever reached the disk in the last few seconds. `flight-recorder` writes one fsynced
sample every five seconds — wall time, uptime, load, package temperature, battery voltage
and current, charge, status, AC state, available memory — to `/var/log/flight/<date>.log`,
keeping seven days.

```bash
sudo install -m 0755 flight-recorder /usr/local/bin/flight-recorder
sudo install -m 0644 flight-recorder.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now flight-recorder.service
tail -3 /var/log/flight/$(date +%F).log
```

A sample line:

```text
2026-12-08T17:43:16-0500 | 675 | 0.77 | 69 | 17293000 | 1603000 | 82 | Charging | 1 | 60486
```

Read it after a stop: a collapsing `bat_V` or `bat_A`, or a package temperature spike in
the last lines, points at the power path rather than at software.

## Limits

- The vendor payload is not documented publicly. Entry 2's body is a repeating 80-byte
  block carrying three 8-byte tagged fields per block (`0x2407`, `0x2403`, `0x2402`);
  decoding it further needs INSYDE/Intel documentation.
- The region is overwritten at the next POST, which is why capture happens at boot.
- A record's presence proves the firmware saw an error; it does not prove the firmware
  caused it.
