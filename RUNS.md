# Replay record for v1.0.4

Use the commands in README.md and the execution paths in the inner jobs.tsv. The outer replay-status.tsv records coverage of each numbered script, its SHA-256, and table hashes for the priority jobs. The original v1.0.3 release describes 17 earlier individual runs made for v1.0.2. Its record has a separate column. An unlisted job has no individual run claimed in that list. A status of “not replayed in full” neither records a failure nor asserts that no one has run it.

## Current evidence

The runs used 64-bit CPython 3.12.16 with NumPy 2.3.5, assertions enabled and one numerical thread. The additional JavaScript checks used Node 24.24.0. Jobs were evaluated serially, without an optimizer. A clean extraction of v1.0.3 supplied the initial runs of the unchanged programs. The annuli, the initial runs in jobs 26 and 69–71 and unchanged.log were run from the v1.0.3 extraction. A separate clean extraction of the release candidate supplied jobs 8, 11, 51, 52 and 94, the range replays and clean-run.log. The full 1,388-file comparison in extra/inventory.py establishes the identity of the earlier programs, tables, points, job list and inputs. Absolute extraction paths in the transcripts are abbreviated. Neither the old root instructions nor old signatures are part of the release candidate.

| Calculation | Coverage and evidence |
|---|---|
| Three- and five-bit inner balls, jobs 8 and 11 | job8.log has 316 intervals and job11.log has 615 leaves. Both cover [.225,.970]. |
| Three-bit annuli, jobs 9 and 10 | job9.log and job10.log record 189,690 and 264,178 spatial leaves. The two correlation subdivisions have 560 and 584 leaves. Their gap floors in units of 10⁻¹⁸ are 1242316311541 and 1020147403286. |
| Five-bit annulus, job 12 | job12.log records 569,955 spatial leaves, 953 correlation intervals and gap floor 254872137721841 in units of 10⁻²⁰. |
| Proof51, job 26 | All 34 rows including the lower reprice. Prefix [0,27), continuation [27,34). The two parts give 6,183 spatial leaves. |
| Proof49, job 69 | All 58 rows. Prefix [0,34), continuation [34,58), giving 9,281 spatial leaves. The .620 and .563 joint prices are used by 24 endpoint vectors each. |
| Proof49Low, job 70 | Complete driver run, 34 rows, 4,403 leaves, including remapped mode 34 rows. Slot 128 vanishes on these rows. |
| Proof50, job 71 | All 43 rows. Prefix [0,32), continuation [32,43), giving 7,837 spatial leaves. The .083 reduction has 22 eligible endpoint vectors. |

The original drivers of 26, 69 and 71 stopped at a 160-second budget. Their initial logs deliberately retain the stop line. Count only completed rows, matched against the table in sequence. In job 26 match all eight header fields. For the other jobs also check the row digest, allowing the job 70 header remap. Continuations use the same check function on every remaining row with a digest of each full row. The original preludes included the scalar controls, sign tests and coverage. See jobN.log, jobN-rest.log and row-summary.log. These are segmented evaluations of the numerical obligations. A new uninterrupted invocation remains available via outer.py N.

~~~sh
python -B extra/rows.py 26 27 34
python -B extra/rows.py 69 34 58
python -B extra/rows.py 71 32 43
~~~

Job 51 completed all eight spatial and spectral source rows, the .40 anchor and the mass-band transport in job51.log. For the high-mass part of the left calculation job 52 checked all 119 boxes (108 cosine supports, 11 direct), 1,110 closed cells and the .40 anchor. The smallest scalar floor was 2620814 in units of 10⁻¹². Job 94 repeated the extraction, taking spatial and support conditions as inputs. See job52.log and job94.log.

The separate lattice audit imports no price module. It recomputes the head constants, nearest-integer alternatives, amplitude bounds, both joint targets and the job 71 credit. It uses Taylor estimates on a reduced argument followed by six outward squarings. For the two exceptional cases at .563 its ceilings in billionths are 562810779 and 562909828. The lower-band ceilings are 619958493 and 613356375. These are bounds for different subdivisions of the exceptional cases. The article proves why those cases suffice. The independent low-mass calculation gives H(.33) at least 35913863/598838200 conditional on the original job 51 inequalities.

The pilot Mid66 752-6150 has input hash 69aaaa2a0ff1c94ead4bd56da63851b6038453ce296d9d2f4f072d6f06349967. The three bounded spatial branches have 54,822, 26,981 and 26,930 leaves. The tail test uses 21/4 and the spectral cutoff is 97. The verified anchor charge .0199 must be combined with the source bound 36809 over the entire crossing interval. See the pilot, curves and join records. The scalar transfer floor alone does not establish a point inequality.

## Scope

All numerical obligations in 8–12, 26, 51–52, 69–71 and 94 were executed here. The remaining 92 entries comprise 86 main-group jobs without a complete new run and six additional comparisons. They are specified individually in replay-status.tsv. In particular the other central inputs and the scalar-only edge check require the full live spatial and spectral calculations for a new end-to-end replay. The proof still relies on fixed-width range estimates and the correctness of the correspondence between exact inequalities and code. This record is neither a complete independent proof nor a formal verification.
