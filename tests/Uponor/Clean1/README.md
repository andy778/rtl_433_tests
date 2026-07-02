# Uponor Clean 1 wastewater treatment unit

## Manufacturer
- Uponor

## Supported Models
- Clean 1 (inner/outer unit radio link)

## Notes

The Clean 1 links the outer (tank) unit and the inner (indoor display) unit on
the 868 MHz band. U1 on the PCB is a Nordic nRF9E5 (nRF905 transceiver + 8051
MCU). The radio PHY is nRF905: GFSK, ~868.3 MHz.

Measured from RTL-SDR captures:

- Carrier    : ~868.3 MHz (a specific nRF905 channel), recorded at 868.2 MHz.
- Modulation : FSK, deviation ~±38 kHz.
- Line rate  : 100 kbps (10 µs/bit), not the nRF905 50 kbps default.
- Coding     : payload is Manchester-encoded in the nRF9E5 firmware (raw
               `01` -> 1, `10` -> 0). Raw 100 kbps line => ~50 kbps of data.
- Framing    : each transmit event (~every 62 s) is a two-packet exchange —
               packet A then a ~19 ms gap then packet B, at very different RSSI
               (the near/far units answering each other).
- Header     : every Manchester-decoded packet begins `fd 7a ba ba ba 83`,
               anchored on `fd 7a`.
- Payload    : ~30 bytes after the header, slowly-changing telemetry (near
               byte-identical across consecutive events).

The exact payload field semantics (water level, temperature, phase, alarm code,
pump state) and any application CRC are not yet resolved, so the decoder ships
disabled and emits the header plus the raw Manchester-decoded payload as hex for
display-correlated analysis.
