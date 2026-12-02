<!-- SPDX-License-Identifier: MIT -->
# In-Call Voice Audio (q6voice + qcom,voice-mhi-audio) — Samsung Galaxy S20 FE (r8q / SM8250 + SDX55M)

Scope: in-call voice path (earpiece/speakerphone + TX mic) for the external SDX55M modem.

Status (2026-12-03): **Offline implementation & compile-verification COMPLETE (awaiting human-approved live test).**
- **Kernel worktree / branch:** `~/omamobile-kernel/wt-r8q-voice` (`r8q-voice-audio`, based on `r8q-daily-combined`), output `~/omamobile-kernel/out-r8q-voice`.
- **Ported driver:** GPL-2.0 `q6voice` APR suite (`q6voice`, `q6voice-common`, `q6mvm`, `q6cvs`, `q6cvp`, `q6voice-dai`, `include/dt-bindings/sound/qcom,q6voice.h`) from `msm8916-mainline/linux`, extended in `q6voice-dai.c` with `PRIMARY_TDM_RX_0` (dual CS35L41) and `VA_CODEC_DMA_TX_0` (DMIC3) DAI ports and `"CS-Voice"` routing.
- **Offline verification (`omamobile-build:24.04`, `ARCH=arm64 LLVM=1 W=1`):** all 6 modules (`q6voice.ko`, `q6voice-common.ko`, `q6mvm.ko`, `q6cvs.ko`, `q6cvp.ko`, `q6voice-dai.ko`) compiled, linked, and passed `MODPOST` with **0 errors, 0 warnings**; `checkpatch.pl` clean on Kconfig/Makefile.
- **Overlay & UCM2:** `device/r8q/overlays/voice-audio.dtso` passes `dtc -@` (0 warnings) and `fdtoverlay` merge cleanly on top of all 5 daily overlays (`177,301` bytes); `packages/omamobile-device-r8q/ucm2/Samsung/r8q/VoiceCall.conf` wired to exact ALSA mixer names (`PRIMARY_TDM_RX_0 Voice Mixer CS-Voice`, `CS-Voice Capture Mixer VA_CODEC_DMA_TX_0`).
- **Remaining:** Human-approved test build/flash of `[voc-01]`/`[voc-03]` to verify live APR MVM/CVS/CVP probe, then `[voc-04]` UCM2 and `[voc-05]` attended call (plus `qcom,voice-mhi-audio` if SDX55M requires the `mailbox_mem` / GPR `0x06` handoff).


Sources (all read-only): `live.dts` (35733 lines) and `dmesg.txt`, `lineage-kernel.config` in
`~/omamobile-kernel/reference-r8q/`; `wt-r8q-combined` (kernel tree, read-only); `packages/omamobile-device-r8q/ucm2/Samsung/r8q/HiFi.conf`;
`docs/TELEPHONY-APPS-PLAN.md`.

---

## 1. Exact stock hardware & software path

### 1.1 Reserved memory region
`memory-region = <0x271>` resolves to **`mailbox_mem`** (shared-dma-pool):

- compatible: `shared-dma-pool`
- `no-map` (not reusable)
- `alloc-ranges = <0x00 0x00 0x00 0xffffffff>`
- `alignment = <0x00 0x400000>` (4 MiB)
- `size = <0x00 0x20000>` (128 KiB)
- phandle `<0x271>`

It is **not** a static `reserved-memory` node with a fixed physical base; it is a no-map
shared-dma-pool region that the voice-MHI driver allocates from. `sm8250-samsung-r8q.dts`
does **not** declare it (no `mailbox_mem` node in the base DT), so a `voice-audio.dtso`
overlay must either add a `mailbox_mem`-like shared-dma-pool node or, preferably, hold a
small static no-map reserved-memory region (e.g. 128 KiB at a chosen base) for the MHI
voice buffers. Do not reuse the existing `mailbox_mem` name; use a distinct label to avoid
collision with the default/DDR pool.

### 1.2 Voice MHI path (stock)
- `&mdm0` (`qcom,ext-sdx55m`, SM8250/SDX55M): `status = "ok"`, one external-modem instance.
- `&pcie2` (MHI host): `mhi,max-channels = <0x1e>` (30), `mhi,timeout = <0x2710>`,
  `mhi,buffer-len = <0x8000>` (32 KiB). Channels defined: LOOPBACK (0/1), DIAG (4/5),
  IPCR (20/21, auto-start/auto-queue). **No voice/audio MHI channel is defined** in the
  stock live DT. Voice audio is not carried on an MHI channel — it is carried through the
  SM8250 ADSP via APR/glink and, for the external modem, via the APR/MHI handoff below.
- `voice-mhi` node: `qcom,voice_mhi_gpr`, reg `<0x06>`, inside the
  `glink`/`adsp` GPR region (`qcom,gpr`, glink-channels `adsp_apps`, intents `0x200 0x14`).
  This is the GPR/mailbox handoff for voice MHI to the ADSP, not an MHI channel.
- `voice_mhi_audio` and `voice_mhi_audio_ar`: `qcom,voice-mhi-audio` /
  `qcom,voice-mhi-audio-ar` with `memory-region = <0x271>` (mailbox_mem) and
  `voice_mhi_voting`. The `_ar` variant is the "AR" (audio-routing) companion instance
  under `spf_core_platform`.
- `sound` node (`kona_snd`, asoc-platform-names includes `msm-pcm-voice`):
  asoc-platform list includes `msm-pcm-voice` (phandle `0x228`, `qcom,msm-pcm-voice`,
  `qcom,destroy-cvd`) and asoc-cpu list includes `msm-dai-q6-dev.*` / `msm-dai-cdc-dma-dev.*`
  / `msm-dai-q6-tdm.*`. `qcom,model = "kona-mtp-snd-card"`.
- **dmesg**: zero hits for `voice_mhi`, `q6voice`, `cvp`, `cvs`, `mvm`, `mhi` voice,
  `msm-pcm-voice` — the stock boot log has no voice-audio bring-up evidence; voice audio
  on stock r8q is either disabled/not-yet-exercised in the capture or handled by a
  Samsung-proprietary path not in the captured dmesg.
- **lineage-kernel.config**: `# CONFIG_SND_SOC_QCOM is not set` — stock/lineage on r8q
  does **not** use the mainline `sound/soc/qcom/qdsp6/` stack. Samsung's in-tree
  `SND_SOC_SAMSUNG_AUDIO` is used. This is why we must port `q6voice` onto our
  `qdsp6` stack.

### 1.3 ADSP routing (our mainline stack)
- `sm8250-samsung-r8q.dts` wires:
  - `PRIMARY_TDM_RX_0` (q6afedai, reg 24) — `Tertiary TDM RX` playback link:
    cpu = `q6afedai PRIMARY_TDM_RX_0` (tdm slots 4, width 32, rx-mask `1 1 0 0`),
    platform = `q6routing`, codec = dual `cs35l41` (left/right).
  - `VA_CODEC_DMA_TX_0` (q6afedai, reg 110) — `VA Capture` link: cpu = `q6afedai VA_CODEC_DMA_TX_0`,
    platform = `q6routing`, codec = `vamacro`.
- `sm8250.c` defines the same as DAC/DAI links (MultiMedia1/2 via q6asmdai, tertiary-tdm-rx, va).
- Earpiece = Left-only (slot 0 of PRIMARY_TDM_RX_0), Speaker = L+R; the HiFi.conf UCM2 verb
  already encodes this via Left/Right Digital PCM Volume.
- Capture: VA DMIC via `VA_CODEC_DMA_TX_0` → `vamacro` (DMIC3 in stock routing).

### 1.4 Voice MHI vs APR vs MHI channels — conclusion
Voice MHI is **not** an MHI channel; the ADSP owns the MHI handoff via
`qcom,voice_mhi_gpr` (GPR 0x06) and the `voice_mhi_audio` reserved-memory region.
The external SDX55M has no voice MHI channel; the voice path is ADSP APR + voice-mhi
reserved memory + the `msm-pcm-voice` sound platform. **q6voice (APR MVM/CVS/CVP) is
the kernel-side client; qcom,voice-mhi-audio provides DMA/vote + reserved memory.**

---

## 2. Mainline kernel work

### 2.1 Port q6voice (APR client) onto our Linux 7.3 qdsp6 stack
Target tree: `sound/soc/qcom/qdsp6/` (new files, upstream-style).

- [ ] Commit 1 — `q6mvm`: APR service `APR_SVC_ADSP_MVM` (`0x09` in
  `include/dt-bindings/soc/qcom,apr.h`: MVM=0x09, CVS=0x0A, CVP=0x0B). Calls: init/exit, volume/routing
  get/set, DAI setup. Reuse `q6core.c` APR plumbing (`q6core_apr_create_instance`,
  `q6core_apr_send_message`).
- [ ] Commit 2 — `q6cvs`: APR `APR_SVC_ADSP_CVS` (0x0A) audio-routing / voice-capture service.
- [ ] Commit 3 — `q6cvp`: APR `APR_SVC_ADSP_CVP` (0x0B) voice-playback / volume-control service.
- [ ] Commit 4 — `q6voice-common` + `q6voice-dai`: DAI wrapper exposing
  `VoiceMMode1` FE/BE, `VoiceMMode1` mixer switches (earpiece/speaker).
- [ ] Commit 5 — `sm8250.c` + `sm8250-samsung-r8q.dts` + `voice-audio.dtso` overlay:
  add `voice-mhi-audio` node, `voice-audio.dtso` opt-in overlay enabling `voice-mhi`
  GPR, reserved-memory region, `msm-pcm-voice` sound platform, `VoiceMMode1` FE/BE link.

### 2.2 Minimal qcom,voice-mhi-audio driver
What it must do:
- Parse `memory-region` (shared-dma-pool / reserved-memory), `voice_mhi_voting`.
- Allocate DMA buffers from the reserved region.
- Vote for MHI voting resource (power/clock vote for ADSP voice MHI path).
- Hand off to ADSP via GPR/glink `voice-mhi` (GPR 0x06) — minimal handoff, no MHI channels.

**Decision checkpoint**: Before writing the driver, check whether `q6voice` alone works
for CSFB/VoLTE if the ADSP handles MHI autonomously (per stock live.dts: no voice MHI
channel; voice_mhi_audio is only reserved memory + voting). If the ADSP firmware
(`adsp.mbn`) already owns the voice path, the driver can be a stub (reserved-memory + vote).

### 2.3 Wiring
- New `voice-audio.dtso` overlay in `device/r8q/overlays/` (opt-in, not default).
- `sm8250-samsung-r8q.dts`: no base change required; overlay adds `voice-mhi` GPR node,
  `mailbox_mem`-equivalent reserved region, `msm-pcm-voice` sound platform, and the
  `VoiceMMode1` DAI link + mixer switches.

---

## 3. Userspace work

- `VoiceCall.conf` UCM2 verb in `packages/omamobile-device-r8q/ucm2/Samsung/r8q/`:
  - `Earpiece`: `PRIMARY_TDM_RX_0` Left only (slot 0), Left Digital PCM Volume ~657, Right 0.
  - `Speaker`: `PRIMARY_TDM_RX_0` L+R, both Volumes ~657.
  - `Mic`: `VA_CODEC_DMA_TX_0` (note: stock uses VA_CODEC_DMA_TX_0, not VA_CDC_DMA_TX_0 —
    the latter does not exist in the 7.3 bindings; use the existing VA capture DAI).
  - Switch via `VoiceMMode1` mixer switches (Earpiece/Speaker/Mic).
- `callaudiod` integration with `omatel-agent` (TELEPHONY-APPS-PLAN.md T4):
  - callaudiod selects `VoiceCall` verb via PipeWire/PulseAudio API.
  - `omatel-agent` calls callaudiod for route/mute; proximity blanking on answer.
  - Mic mute is controlled through ALSA/PipeWire (`VA_CODEC_DMA_TX_0`) via `callaudiod`.

---

## 4. Gated bring-up runbook

### [voc-01] Read-only checks (no phone state change)
- Expect: ADSP APR services MVM/CVS/CVP respond; `memory-region` region size/alignment
  confirmed; MHI channel list confirmed (no voice channel).
- Pass: APR instance created, service IDs 0x09/0x0A/0x0B acknowledged.
- Risk: none.

### [voc-02] Reserve memory + GPR smoke
- Add `voice-audio.dtso` (reserved memory + `voice-mhi` GPR). Reboot.
- Expect: no boot failure; `dmesg` shows reserved region allocation.
- Risk: low. Rollback: remove overlay.

### [voc-03] q6voice kernel port (read-only APR probe)
- Build kernel with q6voice; boot.
- Expect: APR instances for MVM/CVS/CVP created; no -EBUSY/-ENODEV.
- Risk: low. Rollback: revert overlay.

### [voc-04] UCM2 VoiceCall verb (no call)
- Apply `VoiceCall.conf`; set verb via `wpctl`/`pactl`; check mixer switches.
- Expect: Earpiece/Speaker/Mic routes apply; no crash.
- Risk: low-medium. Rollback: remove verb, revert to HiFi.

### [voc-05] callaudiod end-to-end (attended, human-approved)
- callaudiod + omatel-agent; in-call route switch.
- Expect: earpiece → speakerphone handoff; TX capture on DMIC3.
- Risk: medium (real call). Rollback: remove verb, revert to HiFi.

---

## Summary

- **Reserved region**: `mailbox_mem` (shared-dma-pool, no-map, 4 MiB alignment, 128 KiB
  size, alloc-ranges 0..0xffffffff). Not currently in our base DT; add via overlay.
- **Voice path**: ADSP APR MVM/CVS/CVP + voice-mhi GPR (0x06) + reserved memory; no MHI
  channel. Stock lineage does not use `sound/soc/qcom/qdsp6/` (`# CONFIG_SND_SOC_QCOM is not set`).
- **Mainline work**: port q6voice (MVM/CVS/CVP) onto 7.3 qdsp6, minimal voice-mhi-audio
  driver (reserved memory + vote + GPR handoff), `VoiceMMode1` FE/BE link + `voice-audio.dtso` overlay.
- **Userspace**: `VoiceCall.conf` UCM2 verb (Earpiece/Speaker/Mic via PRIMARY_TDM_RX_0 +
  VA_CODEC_DMA_TX_0 + VoiceMMode1 mixer switches) + callaudiod/omatel-agent integration.
- **Runbook**: read-only checks → reserved-memory smoke → q6voice APR probe → UCM verb →
  attended call. Stop conditions at each gate; rollback = remove overlay/verb.
