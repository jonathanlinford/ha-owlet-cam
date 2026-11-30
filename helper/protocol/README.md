# Native helper protocol

The frame, snapshot, and stream helpers read camera credentials and the selected
Kalay region from a single JSON object on stdin. Region `2` is Europe and
`3` is World / US. The parent owns the process and its file descriptors.
The stream helper uses stdout for framed video, stderr for a bounded status
record, and optional file descriptors for framed audio and room telemetry.

Helper 0.9.4 sends telemetry as a fixed 32-byte record in network byte order.
The first word is an unsigned presence mask. Seven signed 32-bit words follow,
in this order.

| Mask bit | Reading |
| --- | --- |
| 0 | Room temperature in Celsius |
| 1 | Relative humidity as a percentage |
| 2 | Sound level in dB |
| 3 | Illuminance in lux |
| 4 | Wi-Fi signal in dBm |
| 5 | Experimental motion flag, 0 or 1 |
| 6 | Experimental sound flag, 0 or 1 |

The mask distinguishes a zero reading from a missing field. A compact realtime
response can report Wi-Fi signal as a single signed byte. The activity fields
merge signals seen between frame samples and are only emitted for extended
metadata. Home Assistant clears both activity states when the producer stops.
