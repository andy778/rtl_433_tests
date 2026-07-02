# Uponor Clean 1 — capture set 01

Recorded at 868.2 MHz, 1000k sample rate.

- g001: one full transmit event — the two-packet exchange (near unit packet A
  followed ~19 ms later by far unit packet B).

## Decoding

The decoder (`uponor_clean1`) is **disabled by default** and this signal needs
the min/max FSK peak detector, so it is not decoded by the default operation of
rtl_433. Enable the decoder and select `-Y minmax`:

```
rtl_433 -Y minmax -R uponor_clean1 -r g001_868.2M_1000k.cu8
```

Expected output — two rows, e.g.:

```
model : Uponor-Clean-1  header : fd7abababa83  payload : 731b93e0035bb008d2c0492e71b02f4ffcbd2e2aff97aff65ffffde9bfdafbbb42  payload_len : 33
model : Uponor-Clean-1  header : fd7abababa83  payload : 331ba3f008d2e0035b801c1171f51d2cffef7f3bbcf7de9fadb5fbabcfa2ffccd3  payload_len : 33
```

No reference `.json` is provided because the default detector does not fire on
this signal and the decoder is disabled; the sample is here for field-mapping
work and as a regression capture once the payload layout is pinned down.
