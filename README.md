# One-sided power moments of Boolean noise through order 49/5

Fangge Cui · 15 December 2026 · Preprint candidate v1.0.3

The paper concerns balanced indicators on every positive finite uniform Boolean cube. OneSided.pdf and its standalone LaTeX source accompany Certificates.zip. The argument is computer-assisted and submitted here for mathematical review. Only parts of it have been formalized in Lean.

## Reproduction

Extract Certificates.zip into an empty directory. Run commands from the directory containing replay.py and jobs.json. Use 64-bit CPython 3.12 with assertions enabled and NumPy installed. The preparation environment used CPython 3.12.14. Do not use -O, -OO or PYTHONOPTIMIZE. No optimizer or network service is needed. Use one job at a time.

```text
python -B replay.py hash
python -B outer.py list
python -B slice_check.py
python -B replay.py joins
python -B replay.py curves
python -B validate.py
python -B extensions.py
python -B replay.py pilot
```

The new short check runs the three first-level calculations in job 7 and audits the domains and signs of the corresponding multiplier entries. It reconstructs all 909 rows of `slice_rows.tsv` and requires only the standard library. Appendix B and `Derivations.md` supply the proof of the estimates and the interpretation of the entries. The matrix, tail, spatial and transfer checks have additional inputs and still require their original commands.

The two join checks read the literal tables and reconstruct 183 central and 51 earlier derivative transfers, plus 19 central ordinary inputs and eight spans. They assume point inequalities and source bounds. The curves command verifies central source, amplitude and curvature bounds. The pilot executes a full point including the bounded spatial tree, both real tails and the infinite spectrum. The expected point result is 199/10000 before transfer and at least 342784137/10^12 after transfer.

For a full replay use the above checks and run the 104 numbered jobs. These include all ten central families. Long jobs can be run individually. Guide.md inside the archive maps the sections to grouped commands and prerequisites. Derivations.md supplies algebra for the endpoint and derivative tests.

```text
python -B outer.py all
```

For example, use `python -B outer.py 87` for the nine left-edge boxes after the head checks. Use `python -B replay.py list` and `python -B replay.py point Mid66 752-6150` to select one central point. Each job must terminate successfully with assertions active. Stop on any exception. The archived inputs include the tables and scripts for live calculation. Historical log matching modes are outside the reproduction procedure.

## Scope of checking

For v1.0.3 the paper was compiled again. In a fresh extraction the file hashes, paths for all 104 jobs, slice bounds, row inventory, joins, scalar edge test and extension checks were verified. The 1,377 original files under Order98Round7 and all pre-existing programs at the archive root agree byte for byte with v1.0.2. No new run of the full batch is claimed.

During preparation of v1.0.2 the joins, central source bounds, example point, five head calculations, conditional cap checks, low and high endpoint estimates, all nine edge boxes including their 9,477 spatial leaves, selected local and earlier source calculations, and the scalar and polynomial checks were run again. The numbered jobs replayed individually in this check were 1–5, 8, 52, 57–62, 77, 79, 87 and 94. Job 52 uses lower bounds for the total fourth-power sum. When one coefficient is removed to obtain a cosine support, only the normalized remainder in that support excludes the largest term. The real-axis tails were separately examined. The complete set of long spatial and spectral jobs has not been rerun as a unit for this edition. Several local and outer tests and the other central points remain dependent on their supplied live checks. These include main-theorem inputs. A scalar-only edge run does not suffice. Section 9 requires the additional mixture jobs. Hash checks detect changes to the supplied files and cannot establish mathematical truth.

The primary tail routines keep the full quadratic subtraction in row 50. An auxiliary calculation that removed that subtraction was found to be invalid and is excluded. The paper gives the corrected accounting.

With a populated TeX cache, compile with `tectonic --only-cached OneSided.tex` or run XeLaTeX until cross-references stabilize. The top-level SHA256SUMS covers the paper, its source, the certificate archive, CHANGES.md and this README. The inner list covers the extracted files.
