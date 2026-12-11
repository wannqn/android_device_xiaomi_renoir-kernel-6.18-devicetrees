# Devicetrees for Xiaomi Mi 11 Lite 5G (`renoir`, SM7350) on Linux 6.18

Devicetrees for the **Xiaomi Mi 11 Lite 5G** (`renoir`, Snapdragon 780G /
SM7350 `shima`) on Linux 6.18.

- `qcom/shima.dts` builds the SM7350 SoC base DTB (`shima.dtb`).
- `qcom/renoir-overlay.dtso` builds the `renoir` 6.18 board overlay (`renoir-overlay.dtbo` / `dtbo-618.img`).

The `shima-*.dtsi` and `renoir-*.dtsi` files describe the SoC and board
hardware: clocks, regulators, PMIC/PM8008, SMMU, audio (`tfa98xx`, WCD/Bolero),
camera sensors, K9 AMOLED panels (`36_02_0a` / `42_02_0b`), FocalTech touch,
FPC1020 fingerprint, IR, NFC, QCA6490 Wi-Fi/BT (PCIe + UART/SLIMbus), IPA,
CVP/video, thermal zones, and `qti_battery_charger`.

## Repositories

| Repository | Contents |
|---|---|
| [android_device_xiaomi_renoir-kernel-6.18](https://github.com/wannqn/android_device_xiaomi_renoir-kernel-6.18) | Core Linux 6.18 kernel and SM7350 in-tree drivers |
| [android_device_xiaomi_renoir-kernel-6.18-modules](https://github.com/wannqn/android_device_xiaomi_renoir-kernel-6.18-modules) | Vendor and out-of-tree modules |
| **android_device_xiaomi_renoir-kernel-6.18-devicetrees** (this one) | `shima.dtb`, `renoir-overlay.dtbo`, and port status |

## Building

Preprocess with Clang and compile using the kernel's `dtc` (after building
`scripts_dtc` in the kernel tree):

- Base DTB: `qcom/shima.dts` -> `shima.dtb`
- Board overlay: `qcom/renoir-overlay.dtso` -> `renoir-overlay.dtbo` -> packed into `dtbo-618.img` via `mkdtboimg.py`

## Status

Legend: ✅ works · 🟡 partly working / needs longer testing · ⛔ disabled

### Core & SoC

| Item | State | Notes |
|---|---|---|
| Boot | ✅ | GKI 6.18 (`depmod` 0 unknown symbols) |
| UFS storage & IOMMU | ✅ | `IOMMU_IO_PGTABLE_FAST`, SM7350 reserved IOVA regions |
| Rust Binder & ashmem | ✅ | `CONFIG_RUST`, `binder.impl=rust` |
| Remote processors | ✅ | ADSP, CDSP, MPSS, SLPI/sensors |
| Deep sleep (`s2idle`) | ✅ | Full `s2idle` with `AOSD`, `CXSD`, DDR LPM, and `qcom_lpm` cluster LPM |

### Peripherals

| Item | State | Notes |
|---|---|---|
| Display | ✅ | K9 AMOLED 1080x2400 @ 90 Hz, DSC, AOD/doze |
| GPU | ✅ | Adreno 642 (KGSL, OpenGL ES / Vulkan) |
| Touch | ✅ | FocalTech touch + gestures |
| Audio & calls | ✅ | TFA98xx speaker amp, earpiece, mic, Elliptic ultrasound proximity |
| Bluetooth & LDAC | ✅ | QCA6490 BT + SLIMbus offload, UART `hs_uart_wakeup` (`gpio71`); LDAC ABR fixed (`MAX_ABR_LEVELS=6`, 0 overflows with 2.4 GHz Wi-Fi active) |
| Wi-Fi | ✅ | QCA6490 (`cnss2` + `qcacld-3.0`, `bd_k9gl.elf`) |
| Mobile data | ✅ | Dual SIM, IPA + RMNET (`offload` / `SHS`) |
| Camera & video | ✅ | Spectra camera + CVP/Synx + `msm_vidc` |
| Fingerprint | ✅ | FPC1020 (`fpc1020_tee`) |
| Charging (33W PPS) | ✅ | QBG fuel gauge + BQ2597x, `batterysecret` PD auth verified (`svid=2717`), `battery` thermal zone & `charge_control_limit` fixed |
| Sensors, NFC, IR | ✅ | Sensors, `nxp_nci`, `ir_spi` |

## License

GPL-2.0.
