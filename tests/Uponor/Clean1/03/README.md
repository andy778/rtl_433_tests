# Uponor Clean 1 — capture set 03

Recorded at 868.05 MHz (tuned low to clear the DC spike), 1000k sample rate.

- boot: the outer unit (`c0234b`) after a power cycle. It sends all five
  alarm types as clear (`msg_state=0`), each ACKed by the panel (`800d6e`):
  `chemical_low`, `high_water`, `device_fault`, `sludge_reminder`,
  `gsm_fault`. A heartbeat + ACK comes before and after the burst.

## Decoding

```
rtl_433 -R "$(cat protocol)" -r boot_868.05M_1000k.cu8
```

The reference output is `boot_868.05M_1000k.json`. `protocol` restricts the
run to this decoder, because the Elsner-Solexa decoder also accepts these
frames (another nRF905 device with the same hardware CRC).
