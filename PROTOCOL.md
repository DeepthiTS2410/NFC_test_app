# NFC Lab application protocol v1

This protocol must be implemented on the MCU. It is independent of ST's tag command set. All multibyte application fields are **big-endian**. CRC is CRC-32/ISO-HDLC (Java `CRC32`, reflected polynomial 0xEDB88320, init/final XOR 0xFFFFFFFF).

## Frame layout

| Offset | Size | Value |
|---|---:|---|
| 0 | 2 | ASCII `NL` (4E 4C) |
| 2 | 1 | Version 1 |
| 3 | 1 | START=1, DATA=2, END=3, ACK=0x80 |
| 4 | 4 | Random session ID, opaque uint32 |
| 8 | 2 | Sequence uint16; START=0, increment for each DATA and END |
| 10 | 2 | Body length |
| 12 | 4 | Byte offset; START=0, DATA=start offset, END=total; ACK=next expected offset |
| 16 | variable | Body |
| 16 + body length | 4 | CRC32 over the entire header and body |

Total frame length is 20 + body length, up to 256 bytes. Default DATA body length is 192 bytes. The phone clamps the chunk so the full addressed NFC request fits `NfcV.getMaxTransceiveLength()`. App-configurable DATA length is 16..224 bytes.

## Exchange sequence

1. START body = total byte length (4), expected SHA-256 (32), MIME length (1), UTF-8 MIME bytes (0..100). MCU checks capacity and initializes a new session.
2. MCU ACK body = status (1; zero means accepted), next expected offset (4). ACK echoes request session and sequence. START offset is zero.
3. Each DATA body contains the next file bytes. MCU checks session, sequence, offset, and remaining capacity before appending. It ACKs with the cumulative byte count.
4. END has an empty body and offset=total. MCU requires the exact total and computes SHA-256 over the assembled payload.
5. Successful END ACK body = zero status (1), total (4), computed SHA-256 (32). Only this validated ACK produces PASS on the phone.

The reference C handler returns status 1=invalid START/capacity, 2=unexpected session/sequence/offset, 3=DATA bounds, 4=incomplete END, 5=SHA callback failed, 6=hash mismatch, 7=unsupported type. Rejections carry a 5-byte ACK body and invalidate the active session. Bad CRC/malformed frames return no ACK and cause the phone to fail. The phone may report a generic ACK shape mismatch for an END rejection because a successful END ACK must include the digest.

This version has no replay cache, retry, or resume. On timeout/link loss the phone stops. MCU must drain pending mailbox content before a new run; a fresh START with sequence zero replaces an incomplete transfer. Acknowledging duplicate DATA without a duplicate-handling design is prohibited.

## Android RF transport

Requests use flags 0x22 (addressed, high data rate, single subcarrier), ST manufacturer code 0x02, and the 8-byte UID as returned by Android `Tag.getId()` without reversing it. Android handles the ISO15693 RF CRC16; do not append it yourself.

| Operation | NFC request bytes, excluding RF CRC16 |
|---|---|
| Read dynamic register | `22 AD 02 [UID:8] [register]` |
| Read mailbox control | `22 AD 02 [UID:8] 0D` |
| Check external VCC | `22 AD 02 [UID:8] 02`; inspect returned register bit 3 |
| Write application frame | `22 AA 02 [UID:8] [frame length - 1] [frame]` |
| Read ACK length | `22 AB 02 [UID:8]`; returned byte + 1 |
| Read full ACK | `22 AC 02 [UID:8] 00 [ACK length - 1]` |

Every RF response starts with ISO15693 response flags. Error bit 0 causes failure; otherwise strip this byte before interpreting data. These commands use the standard response rate, avoiding ST-specific doubled response rates.

Mailbox control: MB_EN bit 0; HOST_PUT_MSG bit 1 (MCU → phone); RF_PUT_MSG bit 2 (phone → MCU). Wait for both pending bits to clear before sending. After a write, wait for HOST_PUT_MSG and read the complete ACK. A cleared RF_PUT_MSG alone does not prove delivery: mailbox watchdog expiry can also release it.

Reference MCU integration (pseudocode):

```text
static nl_receiver receiver = {0};
configure tag FTM and enable mailbox using your board driver
loop:
  read MB_CTRL_Dyn
  if RF_PUT_MSG:
    n = MB_LEN_Dyn + 1
    read n bytes from mailbox into rx[256], including final byte and STOP
    ack_n = nl_accept(&receiver, rx, n, ack[57], board_sha256)
    if ack_n:
      wait for mailbox free, with a bounded board-specific timeout
      write ack_n bytes in one mailbox write starting at its first byte
    if receiver.verified:
      expose receiver.data[0..receiver.total) to your test code
```

Use the ST driver for the configured I²C address and register access. Do not reuse EEPROM write functions for mailbox writes. The app assumes FTM is already provisioned and MB_EN is set; it only reads dynamic status and exchanges mailbox messages.
