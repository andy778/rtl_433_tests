# Uponor Clean 1 — capture set 01

Recorded at 868.2 MHz, 1000k sample rate.

- g001: one heartbeat exchange. The outer unit (`c0234b`) sends a heartbeat
  to the panel (`800d6e`), and the panel's ACK follows ~19 ms later at a
  much lower level.

## Decoding

```
rtl_433 -R "$(cat protocol)" -r g001_868.2M_1000k.cu8
```

The reference output is `g001_868.2M_1000k.json`. `protocol` restricts the
run to this decoder, because the Elsner-Solexa decoder also accepts these
frames (another nRF905 device with the same hardware CRC).
