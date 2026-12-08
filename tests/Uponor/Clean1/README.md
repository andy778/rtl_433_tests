# Uponor Clean 1 wastewater treatment unit

## Manufacturer
- Uponor

## Supported Models
- Clean 1 (link between the outer tank unit and the indoor info panel)

## Notes

The radio on both units is a Nordic nRF9E5 (nRF905 transceiver + 8051).
Every parameter below comes from the unit's firmware and was confirmed on
live captures:

- Carrier    : 868.2 MHz (nRF905 channel 117). Record a little low, e.g.
               `-f 868.05M`, so the carrier clears the RTL-SDR DC spike.
- Modulation : FSK, 50 kbps data, Manchester on air (100 kchip/s, 10 us
               half-bit). Needs `-s 1000k` or more.
- Frame      : `[preamble] [address EA EA EA EA] [payload 32 B] [CRC-16]`.
               The address is a firmware constant shared by every unit.
               The CRC is the nRF905 hardware CRC-16/CCITT-FALSE over
               address + payload.
- Payload    : a small message protocol with its own application CRC.
               Each frame carries a recipient and a sender node ID. The
               decoder reports the sender as `id`.
- Traffic    : about every 62 s the outer unit sends a heartbeat to the
               panel, and the panel ACKs ~19 ms later. Alarm frames
               (`chemical_low`, `high_water`, `device_fault`,
               `sludge_reminder`, `gsm_fault`, each clear/active) are sent
               only when that alarm changes, and all five are sent as clear
               at power-up.
- Commands   : the outer unit also answers read commands from any sender
               ID (no pairing): an ACK, then a reply with ctrl `0x0F`
               (`role` `reply`), e.g. its batch counter (set 04).

Decoder: `uponor_clean1`. Full protocol spec, with derivation and test
vectors: <https://github.com/andy778/UClean1/blob/main/docs/rtl433-implementation-spec.md>
