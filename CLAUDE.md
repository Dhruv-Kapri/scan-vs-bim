# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

Phases 0 (setup) and 0.5 (explore, notebooks `00`-`05`) done. The 0.5 gate failed after the tuning week and
is written up as a negative result (`docs/phase-0.5-negative-result.md`). Phase 1 (package and align) is done: the
stage logic lives in `src/scan_vs_bim` (register, compare, benchmark and the rest) with tests in `tests/`, the
registration benchmark has run on all 137 PC2Model samples, and room B is re-reported after the rule fixes
(`docs/phase-1-results.md`). Phase 2 is being re-planned. The repo also holds the plan
(`README.md`), the phased plan with "done when" criteria (`docs/roadmap.md`), the dataset survey
(`docs/data-sources.md`) and the research framing (`docs/research-outline.md`). Read the roadmap before starting any
work; record new commands here.

## Commands

```sh
uv sync                                   # Python 3.12 venv: Open3D 0.20, IfcOpenShell 0.9, pye57, mapbox-earcut, shapely; dev: pytest,
                                          # jupyter/ipykernel, nbclient, matplotlib, scipy, mypy
uv run pytest                             # tests
uv run mypy                               # type check src/scan_vs_bim + tests (config in pyproject.toml: every def
                                          # annotated; only open3d.pipelines and pye57 lack stubs and are ignored)
uv run python scripts/fetch_data.py       # CRAS IFC + PC2Model real-indoor_modelling_3 (UVigo) into data/ (~5-10 min);
                                          # resumable, idempotent. --with-scan also fetches the CRAS scan zip (4.27 GB,
                                          # never extracted; measured 2026-10-28: 0.1-0.5 MB/s on one connection, ~3.5 h)
uv run python scripts/build_cras_cache.py # stream the CRAS zip into data/cras/cras_voxel_1cm.npz (first point per
                                          # 1 cm voxel; xyz/rgb/cls + meta; idempotent; --zip/--out/--voxel; needs
                                          # fetch_data.py --with-scan first)
uv run python scripts/find_scaled_sample.py # reads only PC2Model's 137 transform files (cached in data/pc2model/
                                          # transforms/), writes outputs/pc2model_scales.csv, fetches the smallest
                                          # scaled sample; --no-fetch to list only
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/02_align.ipynb
                                          # notebook 02 (UVigo + fur_010; ~2 min, <1 GB RSS; needs fetch_data.py and
                                          # find_scaled_sample.py first)
uv run python scripts/pick_gate_samples.py  # the 9 PC2Model samples for notebook 05a (zip directory + transform files
                                          # only, no point clouds) -> outputs/05a/gate_samples.csv
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=7200 notebooks/05a_registration_gate.ipynb
                                          # notebook 05a (registration gate, 9 PC2Model samples; downloads ~1.3 GB of
                                          # them on first run, resumable; ~25 min after, measured on a loaded machine,
                                          # #20 refinement included; peak RSS 0.43 GB; needs find_scaled_sample.py +
                                          # pick_gate_samples.py; writes outputs/05a/)
uv run python scripts/fetch_tuning_samples.py # the 3 held-out PC2Model samples for 05c (house_6, indoor_modelling_5-GM,
                                          # real-indoor_modelling_5-GM; ~700 MB, no gate sample or gate building; resumable,
                                          # idempotent; ~1-2 h at Zenodo speeds, run it detached)
uv run python scripts/fetch_all_samples.py  # all 137 PC2Model samples listed in outputs/pc2model_scales.csv (run
                                          # find_scaled_sample.py --no-fetch first) into data/pc2model/<sample>/: the 37
                                          # building samples first, then the 100 object samples (#36). Resumable (.part files)
                                          # and idempotent (CRC-checked files are skipped; a re-run with all on disk takes 2 s).
                                          # Measured 2026-11-10 with 13 samples already on disk: 5.7 h (20,622 s), 6 retried
                                          # ranges, peak RSS 74 MB; data/pc2model grew 2.2 -> 12.0 GiB (extracted sizes exceed
                                          # the ~8.9 GB compressed). One member failing all its retries stops the job: re-run it.
                                          # Run it detached:
                                          # `mkdir -p outputs/jobs; nohup sh -c 'uv run python scripts/fetch_all_samples.py; echo "exit=$?" > outputs/jobs/fetch-all.status' > outputs/jobs/fetch-all.log 2>&1 &`
                                          # then poll `grep -c '^done' outputs/jobs/fetch-all.log` and the `.status` file.
uv run python scripts/run_benchmark.py    # the Phase 1 registration benchmark (#39): 05a's load + register_sample + score on
                                          # every sample in data/pc2model, building samples first, one row per sample appended
                                          # to outputs/phase1/registration.csv (seen mark from outputs/05a/gate_samples.csv and
                                          # benchmark.TUNING_SAMPLES; commit per row). Resumable: scored samples are skipped. Each
                                          # sample runs in a spawned child, so peak_rss_gb is per sample; a failing sample is
                                          # logged and skipped, exit non-zero at the end. --only FOLDER restricts it. Measured 2026-11-22 on
                                          # a loaded machine (load average 20-40): 137 samples in 2.9 h wall (10,567 s), per-sample
                                          # peak RSS 0.16-2.01 GB (veh_002 the largest; the runner itself stays small);
                                          # docs/phase-1-results.md's 4.0 h sums run_s over the rows, incl. those #53 re-ran.
                                          # 137 rows, all scored since #53 (veh_008's all-quad OBJ loads). A model with no
                                          # triangles at load is a failed row (errors NaN); other errors skip the sample, so a
                                          # re-run retries it.
                                          # Run it detached:
                                          # `mkdir -p outputs/jobs; nohup sh -c 'uv run python scripts/run_benchmark.py; echo "exit=$?" > outputs/jobs/bench.status' >> outputs/jobs/bench.log 2>&1 &`
                                          # then poll `grep -c '^done' outputs/jobs/bench.log` and the `.status` file.
uv run python scripts/check_model_areas.py # #53's check, face by face, on each PC2Model model with non-triangle faces: no face's triangles
                                          # cover less than its outline (self-touching faces by covered area, shapely), the loaded mesh
                                          # holds every face's triangles, flat faces' excess within 1e-6; ~15 min
uv run python scripts/write_phase1_results.py # docs/phase-1-results.md from outputs/phase1/registration.csv and 05a's
                                          # outputs/05a/registration.csv (success tables, error medians/p90, gate agreement); keeps the
                                          # doc's hand-written "Room B after Phase 1" section (#47) at its end
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=7200 notebooks/05c_registration_tuning.ipynb
                                          # notebook 05c (tunes 05a's registration refinement on held-out PC2Model samples:
                                          # fur_010, house_6, indoor_modelling_5-GM, real-indoor_modelling_5-GM and a
                                          # synthetically scaled GM; ~30 min measured on a shared machine, peak RSS 0.37 GB;
                                          # needs find_scaled_sample.py + fetch_data.py (fur_010) + fetch_tuning_samples.py;
                                          # writes outputs/05c/). Run it detached (see the 03b/cras-cache pattern).
uv run python scripts/show_unaligned.py   # scan + IFC in one Open3D window, unaligned; writes
                                          # docs/images/stage0-unaligned{,-scan,-ifc}.png (overview + close-ups;
                                          # --no-interactive: PNGs only)
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3000 notebooks/01_data.ipynb
                                          # re-run notebook 01 in place (needs the CRAS cache + IFC; ~5-6 min, peak
                                          # RSS under 3 GB); writes outputs/01/01_cras_slice.json and checks it against the
                                          # committed notebooks/01_cras_slice.json within slice_parity's tolerances (ICP drift
                                          # is run-to-run noise, #50); WRITE_SLICE=1 rewrites the committed slice (then
                                          # re-run 03a, 03b, 05b and make_tuning_slice.py)
uv run jupyter nbconvert --to notebook --execute --inplace --ClearMetadataPreprocessor.enabled=True \
  notebooks/00_pipeline_overview.ipynb    # notebook 00 (toy room, no downloaded data); the flag drops timing
                                          # metadata so re-runs give no diff
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 notebooks/03a_compare.ipynb
                                          # notebook 03a (CRAS room, per-element verdicts with and without oracle
                                          # labels, on per-element patches and the own-face patch (#20); ~4 min (252 s, 109 s
                                          # of it tessellating the 135 element-class elements; measured 2026-11-03), up to
                                          # ~19 min on a busy machine (1156 s, 2026-11-04), peak RSS 0.9 GB since #31 (the verdict cloud is cut after ICP,
                                          # a second pass over the cache); needs the CRAS cache + IFC and notebooks/01_cras_slice.json;
                                          # writes outputs/03a/, incl. crop_check.csv); after Phase 1 (#47): 4186 s on a heavily loaded machine (2026-11-25), peak RSS 0.93 GB
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 notebooks/03b_perturbed.ipynb
                                          # notebook 03b (03a's verdicts, on per-element patches and the own-face patch, for perturbed copies of the
                                          # CRAS model, 7 runs: one wall moved 1 cm both ways, 3 and 10 cm, one IFC copy
                                          # each; the door, the baseline-OK element and a clutter-hidden wall deleted as
                                          # scan masks; ~11 min measured (679 s, tessellating the 135 elements included,
                                          # 2026-11-03; 2176 s on a busy machine after #31, 2026-11-04), peak RSS 1.54 GB; needs the same inputs as 03a; writes
                                          # outputs/03b/: perturbed IFCs, manifest.json, scores_*.csv,
                                          # occlusion_control.csv, figures); after Phase 1 (#47): 3383 s on a loaded machine (2026-11-25), peak RSS 1.56 GB
uv run python scripts/make_tuning_slice.py
                                          # writes notebooks/03c_tuning_slice.json (south part of the west hall) and
                                          # 03c_tuning_slice_room_a.json (room A): the held-out CRAS rooms for tuning 03a, in
                                          # 01_cras_slice.json's schema plus `scoring_exclusions` (elements that room B's list also
                                          # holds: kept in the room, never scored or tuned on); ~10 min
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 notebooks/03c_tuning_room.ipynb
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 notebooks/03c_tuning_room_a.ipynb
                                          # notebooks 03c (03a's logic, from scan_vs_bim.compare, on a held-out room: baseline, hand-check proxy,
                                          # diagnosis, the own-face patch, known answers, section 8c the side test fix #45, 8d the local plane #46; ~15 and ~10 min,
                                          # ~70 min each on a loaded machine (2026-11-22), peak RSS 1.7 GB; write
                                          # outputs/03c/ and outputs/03c_room_a/). SLICE_JSON=01_cras_slice.json runs one on room B
                                          # instead (tests/test_notebook_03c.py uses that to check it against outputs/03a)
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 notebooks/03d_floor_ramp.ipynb
                                          # notebook 03d (why the scan floor ramps 0.084 degrees against the flat model floor, #26; room
                                          # height = ceiling minus floor per 1 m cell, one plane with block-bootstrap intervals, residual
                                          # correlation, wall lean, a synthetic known-answer room; a diagnosis, no verdict or rule changes;
                                          # ~30-110 s measured on a shared machine (2026-11-09), peak RSS 0.6-1.4 GB; needs the CRAS cache, the CRAS
                                          # IFC and outputs/03a/frame.json (run 03a first); writes outputs/03d/ incl. summary.json)
uv run jupyter nbconvert --to notebook --execute --inplace --ClearMetadataPreprocessor.enabled=True \
  notebooks/04a_report.ipynb              # notebook 04a (03a's no-labels verdicts as a ScanVsBim_Verdict pset in an IFC
                                          # copy, plus a BCF 2.1 file with one issue per non-OK element; ~15 s (13 s), peak RSS 0.6 GB; needs
                                          # the CRAS IFC and outputs/03a/*.csv from 03a; writes outputs/04a/)
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3000 notebooks/05b_hand_check.ipynb
                                          # notebook 05b (20 random CRAS verdicts as close-ups + the overall Phase 0.5
                                          # gate; ~4-6 min measured (340 s, 2026-11-08, on a loaded machine; 262 s on a quieter one; the close-ups rebuild 03a's element patches and categories with compare.assign_patches over all 135 elements, #42; 1482 s on a heavily loaded machine, 2026-11-12), peak RSS 1.0-2.0 GB (0.99 GB in the 1482 s run); needs outputs/03a, outputs/03b (run 03a
                                          # then 03b first; re-run both if either changes) and outputs/05a; writes
                                          # outputs/05b/ (after Phase 1, #47: 408 s on a loaded machine, peak RSS 1.29 GB) and, only if absent, notebooks/05b_hand_check.csv, whose
                                          # `judgement` column the author fills; re-run after filling)
uv run python scripts/fetch_oekobaudat.py # the ÖKOBAUDAT process + flow datasets named in
                                          # notebooks/04b_material_mapping.csv, unmodified, into data/oekobaudat/
                                          # (never committed; idempotent; seconds)
uv run jupyter nbconvert --to notebook --execute --inplace --ClearMetadataPreprocessor.enabled=True \
  notebooks/04b_carbon.ipynb              # notebook 04b (A1-A3 embodied carbon of the 35 room elements, confirmed (OK +
                                          # shifted) vs the rest; ~20 s (18 s), peak RSS 1.6 GB; needs the CRAS IFC, outputs/03a/*.csv and
                                          # data/oekobaudat/; writes outputs/04b/ incl. stand_ins.csv; prints no factor values)
```

- `src/scan_vs_bim/load.py`: E57 loader (seeded subsample, poses applied) and IFC loaders (per-element meshes
  with GlobalId + class in world coordinates, or one merged mesh; `only_guids=` tessellates just those
  elements, 17 s instead of minutes for the 35 room elements (measured 2026-10-28); it cannot be combined with
  `exclude=`). `tests/run_notebook.py`: `run_notebook(path)`
  executes a notebook top to bottom for tests (nbclient; raises on any cell error).
- `src/scan_vs_bim/compare.py`: `mesh_of(e, flip=False)` (an element as an Open3D mesh with triangle normals; `flip` reverses the winding; used by 03a/03b/03c, #41/#42), `over_own_face(points, vertices, faces, margin)` (which scan points lie over an element's
  own face; points past its edges do not) and `aligned_faces`: the geometry of the own-face patch in 03a/03b/03c (#20).
  `Patches` is a `PatchView` (the lean fields `element_rows` reads, declared once) plus the measurement and masks; `view()` drops those (#54).
  The verdict rule, moved from 03a (#40, no rule change): `judge_elements(scope, others, points, use, lo, hi, rules)`
  gives one `VerdictRow` per scope element; `VerdictRules`/`RULES` hold the constants (LOA30 `tol` 15 mm). The two-step
  form `assign_patches` (runs the expensive `measure` once) + `element_rows(scope, view, use)` per use mask is what 03a
  calls, as 03b and 03c do (#41), and 05b too (its close-ups' patches and categories, #42); 03c compares own-face variants on one
  measurement with `recut`. `VerdictRules.side_shown` (#45, on by default since #47 re-ran room B): a wall point takes a side
  from its own free space only if the scan shows the space beyond the wall's face on that side (`shown_along`); it acts in
  `measure`, so it cannot be `recut` (03c section 8c measures once more with it on).
  Local plane (#46; on in `RULES` since #47): with `local_plane_min_extent=LOCAL_PLANE_MIN_EXTENT` (6 m) an
  `IfcSlab`/`IfcCovering` that large is judged with the tilt of `local_plane` (a plane through its own 1 m cell medians)
  removed and its level kept; `VerdictRow` reports `plane_gx_mm_per_m`, `plane_gy_mm_per_m`, `plane_tilt_deg` ("" without a
  plane). Accepted on 03c section 8d (both held-out rooms), which judges with it on (`PLANE`). 03c pins its pre-#47 comparison states
  explicitly (`SIDE_SHOWN` off on the held-out rooms, `NO_PLANE`), so its outputs do not move with the defaults.
- `src/scan_vs_bim/slice_parity.py`: `slice_mismatches` (a re-run of 01's slice against the committed one, with `SLICE_TOLERANCES` per
  path, all else exact) and `max_abs_drift`: the parity check at the end of notebook 01 (#50).
- `src/scan_vs_bim/ramp.py`: `plane_gradient(x, y, values, groups)` (least-squares plane, one intercept per group and one shared
  (gx, gy), with residuals; refuses positions on a line) and `block_resamples` (seeded bootstrap of whole square blocks of cells):
  the seam of notebook 03d (#26).
- `src/scan_vs_bim/oekobaudat.py`: reads one ÖKOBAUDAT process dataset + its reference-flow XML: UUID, version,
  English name, GWP-total A1-A3 per declared unit (A1-A3 combined, or A1+A2+A3 summed; EN 15804+A2 "GWP-total" and
  EF 3.1 "Climate change" method UUIDs), and kg/m3/m2 per declared unit from the flow properties. `Dataset.carbon()`
  returns None when nothing converts: no densities are ever guessed.
- `src/scan_vs_bim/register.py`: registration, once (#37; notebooks 00, 02 and 05a import it). `register_sample` (05a's
  pipeline: the RMS scale estimate on every sample (no scaled flag, #38 / ADR 0001), FPFH + RANSAC + ICP per seed in `SEEDS` via `preprocess`/`coarse_draw`,
  the best coarse ICP fitness (that front half is `coarse_register`, which 05c runs before its own refinements, #33), then `refine_plan`; `metric=True`: rigid only at scale 1, for scans known to be metric, ADR 0001, #52), `score` (rotation, centroid and scale error, success on CONTEXT.md's
  thresholds `ROT_MAX_DEG`/`CENTROID_MAX_M`/`SCALE_MAX_REL`; the rule alone is `succeeded`, 05b's cross-check uses it), `apply(T, pts)`, `seed_all` (defined in `load`,
  so `pc2model` can use it), `rms_radius`, `median_to_model` (02's and 05a's residual / direction check, #33); `refine_icp`
  (scale-fitting point-to-point ICP stages, then rigid point-to-plane stages, coarse to fine, after the coarse RANSAC + ICP),
  `refine_plan` (the stages 05a runs; chosen in 05c, issue #20) and `voxel_schedule`.
  `apply_f32(T, pts)`: the CRAS notebooks' float32 transform (T cast to float32, float32 out; not `apply`, which rounds
  differently: 05b's patch counts must equal 03a's exactly, #42; 03a/03b/03c use it too, and `memory.peak_rss_gb`, since #41/#42 no notebook redefines them).
- `src/scan_vs_bim/room.py`: a CRAS room's frame and verdict cloud, once (#33; 03a, 03b, 03c, 03c_room_a import it): `icp_target` (seeded samples
  on the elements near the box, and the in-crop mask), `refine_from_recorded` (plain then Tukey point-to-plane ICP from the recorded transform),
  `transform_delta`, `area_in_box`, `element_boxes` + `patch_cloud` (the cache streamed after the ICP correction, cut to per-element boxes; with
  `crop=` also 03b's room crop and recorded-frame points). `compare.verdict_counts` tallies verdict rows.
- `src/scan_vs_bim/benchmark.py`: the Phase 1 benchmark (#39). `score_sample` loads a sample with `pc2model.load_sample` (#33; it loads the model via
  `obj_mesh.load_model_mesh`; same constants and call order as 05a, so the nine gate rows reproduce 05a's) and registers + scores it, its row built by `_row`
  over the defaults of a sample never registered (`_UNREGISTERED`; a model without triangles, `EmptyModelError`, is such a row); `run_benchmark` runs each sample in a spawned child and appends its row (resumable).
  `src/scan_vs_bim/phase1_report.py`: the summary of the CSV. `results_markdown` (its prose in `phase1_results.md.tmpl`, a `string.Template`) (optionally with the pre-#53 rows, `write_phase1_results.py --before`, default
  outputs/phase1/registration_before_53.csv: a copy of the CSV taken before #53's re-run of the 19 models with non-triangle faces) +
  `gate_agreement` build docs/phase-1-results.md; `with_kept_section(generated, old)` (with `ROOM_B_HEADING`, #47) appends the old doc's hand-written "Room B after Phase 1" section to the regenerated tables.
- `src/scan_vs_bim/obj_mesh.py` `load_model_mesh(obj)` (#53, split from `pc2model.py` by #54; the only module importing shapely and mapbox-earcut;
  also `non_triangle_share(obj)`, the share of an OBJ's faces that are not triangles): Open3D's OBJ reader drops quads/n-gons silently (19 of 137 models; veh_008 is all quads), so
  face lines with more than 3 vertices are cut into triangles (via a temp OBJ in a temp directory, `mtllib` made absolute, so a read-only `data/` works): a convex face is fanned from its first vertex (unless a fan triangle would flip: a notch below the convexity tolerance),
  a concave one (house_11, house_19 have thousands; a fan adds +36% / +23% to the model's area) is split at repeated vertex positions into rings (outline + holes:
  keyhole bridges and pinches make these faces touch themselves, where a fan or a plain ear clip overlaps) and each outline with its holes goes to
  `mapbox-earcut` in the face's Newell plane (earcut always returns counter-clockwise triangles = the face's winding); a face whose edges cross (bowtie
  quads) is cut into the cells it covers (shapely), the crossings appended as new `v` lines at the end of the temp OBJ; a face earcut gives no triangle for is
  fanned; triangle-only models are read as before, convex-only ones are byte-identical to the old fan (#53).
- `src/scan_vs_bim/pc2model.py`: PC2Model sample fetching and parsing, plus `load_sample(d, ...)` (#33): one sample as 02, 05a, 05c and the benchmark load it
  (model via `obj_mesh.load_model_mesh`, transform, seeded surface sample, seeded scan subsample, in that order; `EmptyModelError` carrying the ground truth for a model without triangles).
- `src/scan_vs_bim/tables.py`: `read_rows(path)`, a CSV as text rows in file order (03a's verdicts, 03b's scores, 05a's
  registration, read back by 04a, 04b and 05b). `src/scan_vs_bim/memory.py`: `peak_rss_gb()` (macOS bytes, Linux KB).
- In a git worktree, uv warns that `VIRTUAL_ENV` (the main checkout's venv, exported by the shell) "does not match the
  project environment". Run `unset VIRTUAL_ENV` in the worktree shell to silence it; each worktree has its own `.venv`.
- `src/scan_vs_bim/fetch.py`: chunked, retried, resumable HTTP range downloads and single-member zip
  extraction (Zenodo is slow and returns 504s; a long `remotezip` stream died).
- `src/scan_vs_bim/cras_cache.py`: streams the 26.8 GB ASCII zip member in 64 MB blocks (never extracted
  or loaded whole), keeps the first point per voxel; xyz float32, rgb/class uint8, intensity dropped.
  Measured 2026-10-28 on the real member (8 GB Apple Silicon): 584,701,977 points read (= declared),
  20,404,814 kept at 1 cm, 5.3 min, max RSS 1.22 GB, cache 326 MB; extent x 0.01..18.32, y -4.18..20.27,
  z -2.07..3.25 m. Memory is ~0.75 GB fixed (64 MB blocks) + ~29 MB per million occupied voxels (synthetic).
  A run whose point count differs from the header's raises and writes no cache. Run it detached:
  `mkdir -p outputs/jobs; nohup sh -c 'uv run python scripts/build_cras_cache.py; echo "exit=$?" > outputs/jobs/cras-cache.status' > outputs/jobs/cras-cache.log 2>&1 &`
  then poll the `.log` and `.status` files.
- E57 reader: `pye57` 0.4.19 works on Apple Silicon. Measured 2026-10-27: `show_unaligned.py` peaks
  under 2 GB RSS; the CRAS IFC tessellation (~1.2M triangles) takes about 90 s.

## What gets built

Pipeline: scan (`.e57`/`.las`) + BIM (`.ifc`) → **align** (FPFH+RANSAC, then point-to-plane ICP) →
**compare** per IFC element (OK / shifted / missing / not visible) → **report** (verdicts as IFC
properties + BCF issues) → **show** (That Open viewer + MapLibre) → **carbon** (embodied carbon of
scan-confirmed elements). Python with Open3D and IfcOpenShell; the viewer is JavaScript.

- Phases are strictly ordered: the next phase does not start until the previous one's "done when" is met.
- Phase 0.5 is notebook-first: notebooks `00`–`05` each work one stage on a small slice, with rendered
  outputs committed as **static PNGs** (not interactive 3D widgets) so they render on GitHub. Clean code
  moves into the package afterwards. The web viewer skips notebooks.
- Tooling: a `uv` Python project, Python 3.12, Open3D 0.20, IfcOpenShell 0.9 (`ifcopenshell.geom`).

## Constraints that shape the code

- **Dev machine: Apple Silicon, 8 GB RAM, ~68 GB free disk, no GPU.** Everything must run on it.
- **Never commit data.** `data/`, `outputs/` and point-cloud/zip extensions are gitignored; datasets
  keep their own licences.
- **PC2Model** (10.2 GB zip): don't download whole. Zenodo serves HTTP range requests, so pull single samples
  (chunked, retried ranges; see `scripts/fetch_data.py`). 71 of 137 samples are scaled (0.69–1.98 measured;
  the record says 0.5–1.5), so registration needs a scale estimate or must report those separately. Report the
  37 house/indoor samples (25 house, 6 simulated indoor, 6 real indoor) separately.
- **INESC CRAS** (4.3 GB zip, ~585M ASCII points, likely 25–30 GB unzipped): stream the zip member and
  subsample on the fly; never extract.
- Open3D cannot read `.e57`; use `pye57` (works on Apple Silicon).
- Tolerances must come from a standard: USIBD LOA30 (≤ 15 mm at 2σ), not invented. PC2Model's `LOA_mean`
  is a registration residual, not a USIBD band (see `CONTEXT.md`).
- Carbon factors: ÖKOBAUDAT, downloaded at runtime into `data/`; commit only the IFC-material → UUID
  mapping, never factor values (its terms allow only unmodified copies). See `docs/data-sources.md`.

## Docs conventions

- In `docs/data-sources.md`, facts are marked **Verified** (with date, read from the source) or
  unverified. Keep that distinction when adding or changing facts.
- `docs/reference/*.pdf` are reading lists with their HTML sources in `docs/reference/src/`; edit the HTML.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for Dhruv-Kapri/scan-vs-bim (via `gh`). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` + `docs/adr/` at the repo root (created lazily). See `docs/agents/domain.md`.
