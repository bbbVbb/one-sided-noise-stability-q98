# One-sided power moments of Boolean noise through order 49/5

Fangge Cui · v1.0.4 · 16 December 2026 · Revised preprint

[Paper](OneSided.pdf) · [LaTeX source](OneSided.tex) · [Certificates](Certificates.zip) · [Changes](CHANGES.md) · [Replay record](RUNS.md) · [Checksums](SHA256SUMS)

Read OneSided.pdf with the proof archive Certificates.zip. OneSided.tex is standalone. Compile it with tectonic --only-cached OneSided.tex in a populated TeX installation, or run XeLaTeX until references stabilize. The article concerns balanced indicators on each finite Boolean cube. The real-order interval and equality cases use the analytic reduction in the paper.

## Reproduction

Check SHA256SUMS in this directory, for example with sha256sum -c SHA256SUMS. Extract Certificates.zip into a new directory with a short path. In that directory, use 64-bit Python 3.12 and NumPy with assertions enabled. Unset PYTHONOPTIMIZE and limit OPENBLAS_NUM_THREADS, OMP_NUM_THREADS and MKL_NUM_THREADS to one. No optimizer or network access is required. Run one command at a time.

~~~sh
python -B replay.py hash
python -B extra/inventory.py
python -B outer.py list
python -B slice_check.py
python -B extra/left.py
python -B extra/lattice.py
python -B replay.py curves
python -B replay.py joins
python -B validate.py
python -B extensions.py
python -B replay.py pilot
~~~

The curves command is required outside the numbered batch. The pilot uses Mid66 752-6150, whose pre-transfer lower bound is 199/10000 and whose transferred lower bound is .000342784137. The join tests assume the point and source inequalities. Run the complete indexed computation separately.

~~~sh
python -B outer.py all
~~~

Use python -B outer.py N to run just job N. See the extracted Dependencies.md for the main comparison, additional conclusions and independent checks, Guide.md for domains and jobs.tsv for every file and argument. Derivations.md supplies further endpoint and derivative algebra. Optional independent checks in extra use Node.js. The additional scripts use no online resources.

## Evidence

See RUNS.md and replay-status.tsv beside this README for the coverage of this revision. No complete replay of every numbered calculation is claimed. Earlier individual replays are marked separately. The complete spatial and spectral kernels, their range controls and the mathematical translations remain subject to review. The main proof uses the full quadratic subtraction in row 50. An earlier auxiliary calculation omitting that subtraction is excluded. Keep logs outside the extracted certificates.
