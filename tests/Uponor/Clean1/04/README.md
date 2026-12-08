# Uponor Clean 1 — capture set 04

Recorded at 868.05 MHz (tuned low to clear the DC spike), 1000k sample rate.

Read commands sent with a HackRF from sender ID `5a5a01` to the outer unit
(`c0234b`). The unit ACKs the command, then replies to the sender with ctrl
`0x0F` (`role` `reply`). The HackRF stood next to the receiver, so its own
command frame is too strong to decode in these files; the ACKs and replies
from the unit decode.

- status: reply `0x42`, raw data in `msg_data`.
- batches: reply `0x45`, `batch_count` 1388 (matches the unit's display) and
  `batch_e021` 22. The ACK in this file does not decode.
- inputs: reply `0x43`, no input active.
- outputs: reply `0x44`, `0x21` (compressor and MV5 on).
- sludge: reply `0x46`, `sludge_count` 127, `sludge_limit` 800.

## Decoding

```
rtl_433 -R "$(cat protocol)" -r status_868.05M_1000k.cu8
```

The reference outputs are the `.json` files. `protocol` restricts the run to
this decoder, because the Elsner-Solexa decoder also accepts these frames
(another nRF905 device with the same hardware CRC).
