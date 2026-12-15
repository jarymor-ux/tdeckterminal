# T-Deck Plus receive-only terminal

The upstream demo creates unencrypted test payloads. This branch blocks transmission at Radio::send, including automatic replies. It starts at the RU LongFast channel frequency. It is an experimental keyboard-driven terminal. Use Meshtastic for real messages.

Build with `pio run -e tdeck-plus`. Use the freshly built application binary through Launcher SD Install. Ignore upstream files under .pio in Git. For a clean build start in a sparse checkout with src and the root PlatformIO configuration. Do not write a bootloader or partition table.
