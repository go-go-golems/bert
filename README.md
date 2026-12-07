# Reading the BERT error record on this machine

## The two objects

- **BERT** (Boot Error Record Table) is a 48-byte ACPI table. It contains no error, only a
  pointer: this machine's region is **3,300 bytes at `0x45165018`**.
- The region holds the platform's own error record. Two encodings occur:
  **ACPI/HEST generic error status block** (20-byte header + N × 64-byte entry headers +
  OEM payload) or **UEFI CPER** (128-byte header + N × 72-byte sections).
  This machine writes the HEST form.

The kernel prints only `BERT: Total records found: 1` / `Skipped 1 error records` because
`drivers/acpi/apei/bert.c` refuses to print records above its 1,024-byte budget; the
record here is 3,280 bytes of data.

## What the 2026-12-06 record says

Decoded from the first 64 bytes of the region:

| Offset | Field | Value |
|---|---|---|
| 0x00 | block status | 0 |
| 0x04 | raw data offset | 0 |
| 0x08 | raw data length | 0 |
| 0x0c | data length | 3,280 = 3,300 − 20 (fills the region exactly) |
| 0x10 | **block error severity** | **1 = fatal** |
| 0x14 | **section type** | **81212a96-09ed-4996-9471-8d729c8e69ed = Firmware Error Record Reference** |
| 0x24 | section severity | 1 = fatal |
| 0x28 | revision | 0x0300 |
| 0x2a | validation bits / flags | 0 / 0 |
| 0x2c | payload length | 2,592 bytes |
| 0x30 | FRU id / FRU text | empty |
| 0x54 | payload | OEM firmware error record, 2,592 bytes |

Reading: the platform recorded a **fatal** error and its own classification names
**firmware** as the producer. There is no processor machine-check section, no PCIe
section and no memory section. The payload is the firmware's own (INSYDE/EC) record
format, which is why the section is a *reference* to it rather than a typed decode.

## Capture the payload now

The region is cleared at the next POST, so archive the bytes before rebooting:

```bash
sudo /home/manuel/tmp/bert/bert-dump
```

Writes `/var/log/bert/<timestamp>/cper.bin` (raw 3,300 bytes) and `report.txt`
(decoded, including the first 128 payload bytes and any ASCII runs).

## Install the boot-time capture

The region is populated at POST and readable during the boot that follows an event, so a
oneshot unit that dumps it early in every boot captures every future event automatically.

```bash
sudo install -m 0755 /home/manuel/tmp/bert/bert-dump /usr/local/bin/bert-dump
sudo install -m 0644 /home/manuel/tmp/bert/bert-capture.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now bert-capture.service
```

## Other modes

```bash
bert-dump --file /var/log/bert/<ts>/cper.bin   # re-decode a saved region, no root
bert-dump --selftest                            # verify both decoders
```

If `/dev/mem` returns `Operation not permitted`, boot once with `iomem=relaxed`.
