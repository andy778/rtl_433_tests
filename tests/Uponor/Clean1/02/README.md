# Uponor Clean 1 — capture set 02

Recorded at 868.05 MHz (tuned low to clear the DC spike), 1000k sample rate.

- chemical_low: the outer unit (`c0234b`) raises the low-chemical alarm
  (E021 on the indoor panel). One file holds a heartbeat and its ACK, then
  the `chemical_low` alarm frame with `msg_state=1` and its ACK, all within
  about 110 ms. The alarm is sent once, when it changes.

## Decoding

```
rtl_433 -R "$(cat protocol)" -r chemical_low_868.05M_1000k.cu8
```

The reference output is `chemical_low_868.05M_1000k.json`. `protocol`
restricts the run to this decoder, because the Elsner-Solexa decoder also
accepts these frames (another nRF905 device with the same hardware CRC).
