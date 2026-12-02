# arthur-nikki-build

Cloud build for JDCloud Arthur AX1800 Pro (RE-SS-01): LibWrt 25.12-nss
(ImmortalWrt 25.12 + NSS offload, kernel 6.12) with Nikki (luci-app-nikki +
mihomo-meta) baked in at compile time, for the 1G GPT partition layout.

Push to `main` triggers the build. When it finishes, the firmware
(`factory.bin` + `sysupgrade.bin` + `FIRMWARE.sha256` + manifest) is
published as a GitHub Release named `build-<run number>`.

- `arthur-nikki.config` — the .config fragment (target jdcloud_re-ss-01,
  ATH11K 512M memory profile, NSS 12.5, firewall4, Nikki + all kmod deps).
- Flashing: uboot web UI (192.168.1.1) → upload factory.bin → do not keep
  settings. Verify the file's sha256 against FIRMWARE.sha256 first.
