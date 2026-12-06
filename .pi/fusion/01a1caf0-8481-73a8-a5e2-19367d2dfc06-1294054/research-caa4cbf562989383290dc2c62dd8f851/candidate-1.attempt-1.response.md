## Key finding

There is no `cancro` port in this repository yet — the `device/` tree holds only Pixels plus the OnePlus 13 (`dodge`, sm8750) — so the reusable material here is the **gs201 reference bring-up** (`device/cheetah/`) and the **two Qualcomm bring-ups** it contains (`flame`/`coral` = SM8150; `dodge` = sm8750). The four declared web sources (postmarketOS wiki for cancro, bre, and Snapdragon 8 Gen 1; the GitHub `sm8450-hdk.dts`) all returned **HTTP 404** on every fetch attempt, so the postmarketOS-specific "support level / working subsystems for cancro" claims below are **established general knowledge, not wiki-verified** for this exact phone. Everything else is re-derived from this repository.

---

## 1) Mainline kernel status for cancro / sm8450 (general knowledge — wiki page 404)

`qcom,sm8450` (Snapdragon 8 Gen 1) is a mature mainline platform. The SoC DTSI (`arm64: dts: qcom: sm8450`) and most board DTSes (Xiaomi/Redmi/OnePlus/Sony/Motorola sm8450 phones) have been upstream for many releases, so the *platform* is far more "off-the-shelf" than gs201 was.

Established upstream subsystem status for sm8450 (confirm each against the cancro wiki, which I could not fetch):

- **Fully mainline:** CPU cluster (1× X2 + 3× A710 + 4× A510), GICv3, arch timer, RAM init, UFS (`ufs-qcom`), `clk-qcom`, `pinctrl-qcom`, rpmh PMIC/regulators, MDSS/DPU/DSI display, Adreno 730 (`msm` driver), WCN6800 Wi-Fi (`ath12k`, PCIe) and Bluetooth (`hci_qca` type-3) — Wi-Fi 7 support landed ~v6.9–6.10.
- **Partial / registration-dependent:** modem **MPSS** boots and serves the `rmtfs`/QRTR IPC (proven on the repo's sm8750 `dodge` and SM8150 `flame`/`coral`), but **LTE registration, data, SMS and VoLTE calls** are the long pole and need a real SIM/carrier. Sensors via Hexagon ADSP and fingerprint via Trusty exist upstream in pieces.
- **Big unknown vs. gs201:** there is **no Google AoC/USF** model on sm8450. Audio/sensors run through Qualcomm's ADSP/CDSP Hexagon (LPAI/PAI + MPSS) — a different DSP stack that must be brought up from scratch.

Caveat: the exact **cancro** tier (stable/edge/development) and the phone-specific working list live on the wiki page that 404'd; do not treat the above as confirmed for cancro specifically.

## 2) postmarketOS cancro support + DT/overlay (wiki page 404)

postmarketOS tracks sm8450 heavily and ships device packages for many sm8450 phones; a `cancro` device package/overlay exists in the pmOS ecosystem. But the precise **support level** and the **available DTB/overlay set for cancro** are on the wiki page that returned 404 — I will not assert the tier without it. What the repo confirms structurally: the mainline sm8450 board DTS is named like `sm8450-samsung-cancro.dts` with `compatible = "samsung,cancro","qcom,sm8450"` (the pattern of `sm8150-google-flame.dts` / `sm8750-oneplus-dodge.dts` in this repo), and bring-up overlays (`.dtso`) only flip `disabled` nodes to `okay`.

## 3) gs201 vs sm8450 differences that drive the port

gs201 (Tensor G2) work does **not** carry over; sm8450 uses Qualcomm's own mainline drivers, so many subsystems are easier but the modem/DSP/boot-safety model is harder.

| Area | gs201 (cheetah, reference) | sm8450 (cancro) | Porting impact |
|---|---|---|---|
| GPU | Mali-G710 via **Panthor** + patched Mesa | **Adreno 730** via the in-tree `msm` driver + Mesa freedreno/KFD | New GPU stack; no Panthor |
| Display | Custom **gs-decon** flip-only KMS → DSI | Standard **msm_drm/MDSS + DSI** | More mature, but DPU timing + panel driver are board-specific |
| Wi-Fi/BT | Broadcom BCM4389 (PCIe) `brcmfmac`; BT `hci_bcm` | **WCN6800** `ath12k` (PCIe) + `hci_qca` type-3 | Completely different radios + firmware |
| Clocks | single CAL provider `samsung,gs201-clock` | `clk-qcom` (SMP2P) | Rewrite |
| PMIC/power | ACPM mailbox + S2MPG12/13 | **rpmh**-regulator + pmic (pm8350c/pm6680/…) | Rewrite |
| Modem | Samsung S5300 (C2K) over QDMM/IPA | **Snapdragon X75 / MPSS** over rmtfs/QRTR/IPA | Same rmtfs concept, Qualcomm IPA |
| Audio/sensors | **AoC over GSA + Trusty (USF)** | **Hexagon ADSP/CDSP** (LPAI/MPSS) | No AoC port; new DSP bring-up |
| Bootloader | Google ABL (cloudripper) | **Qualcomm ABL** (xbl/abl/…) | Different anti-rollback + slot flags |
| Boot-success flag | written to **`devinfo`** | written to **GPT attribute bit 54** of `boot_<slot>` (per `dodge`) | New safety step |

## 4) Boot images / partitions for a Qualcomm sm8450 phone (A/B fastboot)

**It depends on the specific board's ABL and whether it is GKI2** — the repo shows three different layouts:

- **GKI2 phones** (like gs201 `cheetah`): `BOOT_IMAGES = boot init_boot vendor_boot vendor_kernel_boot dtbo`; also `vbmeta*`, `pvmfw`. Boot image is **header v4**; the DTB lives in the `dtb` section of a v4 `vendor_kernel_boot` image, `init_boot` carries the generic ramdisk.
- **Newer Qualcomm (sm8750 `dodge`):** effectively **`boot` only** in `BOOT_IMAGES`, because the ABL **refuses header-v2 under `fastboot boot`** and **pairs header-v4 with the *flashed* `vendor_boot` DTB** — so to run *our* DTB without flashing `vendor_boot` you need a two-stage kexec chain (`device/dodge/chainload/`).
- **Older Qualcomm (SM8150 `flame`/`coral`):** **`boot` + `dtbo` only** — **no** `init_boot` / `vendor_boot` / `vendor_kernel_boot`.

So for cancro, capture the real set with `fastboot getvar all` and fill `device.conf` accordingly. Partitions to identify and back up (read-only, outside the repo, with `SHA256SUMS`):
- **Boot:** `boot_a/b`, `init_boot_a/b`, `vendor_boot_a/b`, `vendor_kernel_boot_a/b`, `dtbo_a/b`, `vbmeta_a/b`, `pvmfw`.
- **Radio / NV (never written from Linux):** `modem_a/b`, `persist`, `efs`, `efs_backup`, `modem_userdata`, `modemst1`, `modemst2`, `fsg`, `fsc`, `devinfo`.
- **Safety specifics (from `dodge`):** Qualcomm ABL **anti-rollback** means hashing every `*_a`/`*_b` firmware pair and doing a byte-exact A→B copy **before** activating slot B (27 partitions differed on dodge; a below-fuse-floor slot can hard-brick). `version-bootloader` can be empty, so rely on the hash match, not the string. The slot-success bit is **GPT bit 54** on the `boot_` LUN (4 sectors at 4096-byte geometry), written **once by hand per install**, never from a service.

## 5) Draft bring-up order + info to capture

Adapt CONTRIBUTING §5.4's 16-stage order to the Qualcomm stack; stages 0–2 are the Qualcomm-critical gates.

**Stage 0 — Qualcomm prep (gs201 doesn't need this):** firmware/anti-rollback match; full read-only NV backup; `bin/omamobile capture` / `fastboot getvar all`.
**Stage 1 — First light:** kernel boots from slot B, console on bootloader `simple-framebuffer`, USB gadget NCM + ACM, `qcom-wdt` watchdog, `panic=10`; SSH over NCM. May require the `dodge`-style two-stage kexec chain if the ABL pairs `boot` with the flashed `vendor_boot` DTB.
**Stage 2 — Clocks/pinctrl/storage:** `clk-qcom`, `pinctrl-qcom`, UFS (`ufs-qcom`) under the read-only guard, then Arch root on `userdata`.
**Stage 3 — Touch + buttons:** SPI/I2C touch controller, `gpio-keys`.
**Stage 4 — GPU:** Adreno 730 via `msm` + Mesa patch.
**Stage 5 — Display:** msm_drm KMS → DSI command path → high refresh rate.
**Stage 6 — I2C, fuel gauge, battery model.**
**Stage 7 — Wi-Fi:** WCN6800 `ath12k` over PCIe with DMA confinement (Qualcomm SysMMU).
**Stage 8 — Bluetooth:** `hci_qca`.
**Stage 9 — Haptics + torch.**
**Stage 10 — rpmh PMU / power mgmt; Stage 11 — CPU idle + UFS power.**
**Stage 12 — USB-C/charging** (tcpc + pmic charger, temp guard).
**Stage 13 — Suspend** (s2idle, then deep sleep/SYS_SLEEP).
**Stage 14 — Hexagon DSP** (ADSP audio, MPSS sensors), then speakers/mics.
**Stage 15 — GNSS, NFC, modem (MPSS/rmtfs), cameras (CAMSS).**
**Stage 16 — Fingerprint** (Trusty).

**Info that must be captured from the phone (Stage 0):**
- Live DTB (`/sys/firmware/fdt`), `/proc/iomem`, `/proc/interrupts`, `/proc/modules`, `getprop`, cpuinfo, meminfo, cmdline; decompile with `dtc -I dtb -O dts`.
- `fastboot getvar all`: partition **sizes**, slot state, bootloader/radio versions.
- Qualcomm identity: `/soc_id`, `board_id`, `board_rev`, `ro.boot.dtbo_idx`, `ro.board.platform=msmnile`.
- **Panel:** resolution, DSI link (D-PHY vs C-PHY), panel IC, and the DECON/MDSS `TRIG_CON` register pair (`SIMPLEFB_TRIG_CON`).
- **Boot images:** dump + `unpack_bootimg` on `boot`/`init_boot`/`vendor_boot`/`vendor_kernel_boot` to confirm header version, any dtb section, ramdisk and vendor cmdline.
- **Modem:** MPSS/ADSP/TDSP load addresses and rmtfs node.
- **Storage:** which LUN holds `boot` vs `userdata` and the logical block size (guard allowlist works by GPT name + LUN).
- **Reserved-memory** nodes cross-checked against `/proc/iomem` (firmware-owned RAM).
- All NV partitions listed in §4, backed up read-only outside the repo with checksums; take a fresh backup after any stock boot.

---

### Sources
- **Local repo (fetched, authoritative):** `device/cheetah/device.conf` and `device/cheetah/BRINGUP-M1.md` (gs201 boot chain, `BOOT_IMAGES`, `SOC_IDS`, dtbo/soc_id match, vendor_boot cmdline, AVB); `CONTRIBUTING.md` §3–§5 (safety model, storage guard, capture, 16-stage order, descriptor); `docs/DEVICES.md` + `docs/ROADMAP.md` (Qualcomm device statuses: `flame`/`coral` SM8150, `dodge` sm8750, `enchilada` sdm845); `device/flame/BRINGUP-M1.md` (header-v2 refusal, `boot`+`dtbo` only, NV backup, WCN3990, FD640); `device/dodge/BRINGUP-M1.md` (header-v4 + ABL pairing, GPT bit-54, anti-rollback A→B, two-stage kexec chain, MPSS/rmtfs, `boot` on LUN sde).
- **Declared web sources (404, could not fetch):** postmarketOS wiki `Samsung_Galaxy_S20_FE_(cancro)`, `..._(bre)`, `Qualcomm_Snapdragon_8_Gen_1`; GitHub `pmo-devicetree-google/.../sm8450-hdk.dts`. The sm8450 mainline/pmOS status in §1–§2 is general knowledge and should be confirmed against those pages.