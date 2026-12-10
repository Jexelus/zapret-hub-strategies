# Flowseal strategy data

The strategy presets are adapted from
[Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube)
(MIT), commit `7c8937de28e0cf6534e565f2ee3820450018e7f0` (2026-12-03).

The Windows source files are `general*.bat` (winws2 command lines). The
`.strategy` files keep the profile blocks (`--template`, `--import`,
`--filter-*`, `--payload`, `--lua-desync`) and drop Windows-only pieces:

- `--wf-tcp-out` / `--wf-udp-out`: traffic selection is done by the Linux
  firewall setup, not by the engine;
- `%YoutubeWS*%` placeholders and the `GameFilter TCP/UDP` profiles, which
  depend on `service.bat` toggles;
- per-user list files (`*-user.txt`), which Flowseal creates at first run.

`%LISTS%`, `%LUA%` and `%BIN%` are replaced with the `<LISTS>`, `<LUA>` and
`<BIN>` placeholders that zapret-hub expands against the engine directory.
