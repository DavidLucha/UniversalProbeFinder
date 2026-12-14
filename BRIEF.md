# Brief: UniversalProbeFinder fork (DavidLucha, branch APv2_loader)

Last updated 14 Dec 2026. Keep under ~8 KB. How the probe-reconstruction workflow fits together
is in NP-Analysis `probe_recon/BRIEF.md`; this brief covers only what this fork changes.

## What this fork is

A fork of `JorritMontijn/UniversalProbeFinder` (UPF), used to align Neuropixels tracks traced in
AP_histology v2 to the Allen CCF using ephys features, so units in NP-Analysis get CCF positions
and regions. Upstream `main` (March 2024) is unchanged here; all changes are on `APv2_loader`.

## Where things live

| What | Where |
|---|---|
| Branches | `main` == upstream; `APv2_loader` = the fork (7 commits, May-Nov 2026) |
| One-call launcher | `UPF_OpenSession.m` (`UPF_OpenSession 810830 rec1`, or `UniversalProbeFinder 810830 rec1`); `subfunctions/UPF_ListSessions.m`, `UPF_SessionRoot.m` |
| AP_histology v2 loader | `subfunctions/PH_OpenCoordsFile.m`: reads `AP_histology_processing.mat`, takes `Probe N` annotations' `vertices_ccf` into `probe_ccf.points` [AP, DV, ML] |
| Region labels on the area bars | `subfunctions/PH_DrawAreaLabels.m`, called from `PH_UpdateProbeCoordinates.m` |
| Console prompts before file dialogs | `subfunctions/PH_ConsolePrompt.m` (macOS hides dialog titles) |
| TSV loading | `common/loadClusterTsvs.m`, `subfunctions/PH_LoadTsvFcn.m` |
| Settings | `configPF.ini` (git-ignored): `strAllenCCFPath`, `SessionRoot` |
| ZETA | `zetatest` submodule (init it after cloning) |
| Mac clone | `~/Code/UniversalProbeFinder` on `APv2_loader` |

Data layout read by `UPF_OpenSession` (under `SessionRoot`, normally `~/Data/probe_recon`):
`<mouse>/histology/**/AP_histology_processing.mat`, `<mouse>/<rec>/kilosort/` (every `cluster*.tsv`
is loaded), `<mouse>/<rec>/upf/` (probe files, `upf_autofit.py` output).

## Current state (14 Dec 2026)

- Everything on `APv2_loader` is committed (last: 17 Nov, `d420d3d`): v2 loader, console prompts,
  area labels, `UPF_OpenSession` with atlas cache, resume / autofit / histology start positions,
  faster TSV loading, offset check, MUA layout, one-track histology shared with a warning.
- Probe files for all 16 recordings are final (David, 14 Dec). Pushes from cloud Claude sessions to this fork are refused
  (the Claude GitHub App is not installed on it); commit from the Mac.

## Decisions in force

- `Probe N` in AP_histology = recN; the loader matches on the label `Probe N`. (David)
- With one histology track in a mouse, that track is used for every recording, with a console and title warning. (David)
- Start position: resume the newest saved probe file, else `upf_autofit.py`'s suggestion, else the histology track.
- Save the probe file to `<rec>/upf/<mouse>_<rec>_probe.mat`; no ZETA or event file is asked for (ZETA columns come in through the TSVs).
- Keep changes additive and small so upstream merges stay easy.

## Gotchas

- UPF's default tip is brain entry + 3840 um along the fitted line, not the end of the annotated track; set the depth by hand or from autofit.
- `ProbeLengthMicrons` is 3840 when histology is loaded first and 3820 when ephys is loaded first; NP-Analysis `upf_io.py` should use the value saved in the file, which is the final length after alignment.
- Kilosort contacts are tip-referenced (y = 170 to 3990 um); UPF's depth is `range(y) - y`, so placement from the tip is y + 20 um.
- UPF only re-prompts for the atlas if the folder in `configPF.ini` does not exist: edit the line if a wrong but existing folder was picked.
- TSV file names and headers need `_` instead of `-` (MATLAB field names); `probe_recon_sync.sh` in NP-Analysis does this.
- Clear `global gUPF_AtlasCache` to reload the atlas within one MATLAB session.

## Open / next

- Consider offering the v2 loader and console prompts upstream.

## Deeper docs

NP-Analysis `probe_recon/BRIEF.md`; upstream `UserGuide_UniversalProbeFinder_v1.1.pdf`.
