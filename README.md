# cepheus-monitor-kernel-ci

GitHub Actions builder for Xiaomi Mi 9 (`cepheus`) Android 16 kernel based on `b3zib3zi/revenir_kernel_xiaomi_cepheus` (`revenir-1.2-a16-susfs-2.4.0`: OpenELA 4.14.357 + KernelSU-Next 3.4.2 + SUSFS 2.4.0) with:

- `CONFIG_FEATURE_MONITOR_MODE_SUPPORT := y` (`qcacld-3.0`, built-in `wlan0` monitor mode)
- `CONFIG_MAC80211=y`, `CONFIG_CFG80211_WEXT=y`
- `aircrack-ng/rtl8188eus` (`v5.3.9`) built-in (`CONFIG_RTL8188EU=y`) for **TP-Link TL-WN722N v2/v3**
