# One-sided power moments of Boolean noise through order 49/5

**Fangge Cui · revision v1.0.3 · 15 December 2026**

## Changes from v1.0.2

The assertion, equality cases, numerical parameters and original 104 jobs are unchanged. The revision supplies a proof needed in the first-influence reduction in Section 3. A bound through density .16 was insufficient to explain the different charges at densities from .15 to .25. Appendix B now gives the missing argument and its application to the two slices.

* The .412 support is checked by `level()` in R5 `near/near10.py`. The support in R5 `near/ends/level.py` belongs to the .4285 calculation. The frequencies are 2.8 and 3.6 respectively.
* Lemma 14 proves the .4285 bound, the two auxiliary bounds and the nine additional bounds. Its proof separates the two largest singleton coefficients, identifies the density of the complemented slice, proves the Gaussian replacement for the positive-part cubic and explains the corner tests.
* The last part of Appendix B identifies the two first-level multiplier slots, their sign, how the density is chosen and the separate norm bound. The two lower-density bands of `aextra.py` suffice for .441 on the whole interval [.20,.21]. The remainder of the additional bounds is stated to make the full procedure and its range checkable.
* The supplement adds `slice_check.py` and `slice_rows.tsv` and updates the explanatory files and manifest. Every pre-existing program, data table, job list and calculation input agrees byte for byte with v1.0.2. The proof uses no change to a price, threshold or acceptance test.

## Reproducibility

The original v1.0.2 files are identified by these SHA-256 digests.

| File | SHA-256 |
|---|---|
| OneSided.tex | `d6b93385eee6dbfa02592f4d5066e6b14ea1c89b6ff1d25b223a3622978a4f2d` |
| Certificates.zip | `df05ea959107489a2cc61c3821c757a6d42651b933235e28ff207898650208b1` |

The new source is self-contained except for standard TeX packages. Compile `OneSided.tex` with a provisioned Tectonic cache. For the arithmetic extract the new `Certificates.zip` into an empty directory. Follow `README.md` there. In particular run `python -B slice_check.py` from the extracted root. It uses only the standard library, checks the three scalar calculations and reconstructs the inventory of 909 rows. `Derivations.md` explains the 799 conventional rows and 110 special tenth-moment intervals, including units and the treatment of coefficients vanishing at one endpoint.

In this revision the earlier archive hashes and program identities were checked, the paper was compiled and the updated archive was checked after fresh extraction. The checks comprised `replay.py hash`, `outer.py list`, `slice_check.py`, `replay.py joins`, `validate.py` and `extensions.py`. The two angular labels in the 3.6 support used 15 and 27 translated subintervals. The first-level estimates used 8 auxiliary, 128 main and 180 additional corner checks. A separate calculation with rational Bernstein subdivision and different series truncations confirmed the slice inequalities.

The new short checks verify the supporting inequalities and the stated domain accounting. Full spatial, spectral, tail and transfer calculations have their own hypotheses. No complete new run of all 104 jobs, end-to-end proof assistant theorem or external review is claimed.

