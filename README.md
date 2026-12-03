# ISEF — The Virtual Brain (TVB) instructions

A standalone reproduction guide for the preliminary Jansen–Rit neural mass and regional-network benchmarks. The Python scripts in this repository are copies of the original student-project benchmark scripts, developed with substantial Codex assistance. They use TVB's installed implementation and an independent mathematical reference. No patient records, private lab material, protein design data or original research repository history are included.

**Start here:** reproduce the baseline before changing parameters. Neither benchmark configuration is a validated healthy or Alzheimer's model; these are generic numerical experiments, not an evaluation of a therapeutic protein.

## 1. What you are simulating

The Jansen–Rit model approximates a population of neurons with six state variables representing synaptic potentials and their rates of change. Excitatory and inhibitory populations interact with pyramidal neurons. The observable is y1 minus y2, a regional postsynaptic-potential proxy in model mV, not scalp EEG.

Phase 7B compares one isolated neural mass against TVB. Phase 8A connects 76 neural masses through TVB's public demonstration connectivity, using delays derived from tract lengths. You will generate time series, power spectra, functional connectivity and numerical convergence diagnostics.

## 2. Install the software

Use a Mac or Linux terminal. On Windows, use WSL with Ubuntu because the original regional script imports the Unix-only Python resource module. Install Git and Python. The recorded environment used Python 3.14.6 on macOS arm64; the requirements files preserve its exact dependency pins. Other compatible Python versions may work, but have not been tested for this public copy.

From a terminal:

```sh
git clone https://github.com/advik09-beep/ISEF-TVB-Instructions.git
cd ISEF-TVB-Instructions
python3.14 --version
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r neuroscience/phase_08a/requirements.txt
python -m pip check
```

If your installation calls the Python 3.14 interpreter python3 instead, substitute that command after checking its version. If you encounter unavailable pins or wheels, record the error and platform rather than silently changing the research environment. A different environment should be documented as a separate reproduction attempt. TVB data is installed from its public package; do not obtain the private project's files.

## 3. Run the single-region benchmark (Phase 7B)

From the repository root, with the environment activated:

```sh
cd neuroscience/phase_07b
python -m unittest -v
python benchmark.py results
python figures.py results
cd ../..
```

Open neuroscience/phase_07b/results/spectra.png and summary.json. The compressed CSV contains all six state variables and the output proxy over time. The ordinary tests check the independent equations, analytic filter behavior, known spectral peaks, integration convergence and agreement with TVB. The separate replay test is skipped unless explicitly enabled.

Expected historical reference (not a new run): the 6.0 mV sigmoid midpoint yielded an 11.00 Hz peak and the 5.52 mV midpoint yielded a 6.75 Hz peak. In the matched 1 ms Heun comparison, maximum projected discrepancies were approximately 2.98e-13 and 3.60e-12 mV, respectively. These are implementation-equivalence checks, not biological validation.

## 4. Run the 76-region network benchmark (Phase 8A)

From the repository root:

```sh
cd neuroscience/phase_08a
python analyze.py results full_output
python figures.py results full_output
python -m unittest -v
cd ../..
```

The analysis runs analytic one- and two-node controls before the six regional simulations. Use the paths shown: the artifact test reads the local results directory. Generated files are ignored by Git. The original six full arrays took about 137 MiB, so leave adequate disk space. The prior measured simulation time was roughly 3–13 seconds per case on one Mac, excluding installation and some analysis; other machines may differ.

Open neuroscience/phase_08a/results/:

| File | What to inspect |
| --- | --- |
| input_matrices.png | Structural connection weights and physical delays |
| regional_dynamics.png | Regional traces, spectra and Pearson correlation matrices |
| step_sensitivity.png | How numerical metrics change with the integration step |
| summary.json | Parameters, controls, package/source hashes, region order, metrics and convergence |
| regional_summary.npz | Compact simulated outputs |
| performance.json | Runtime and environment details |

The full_output directory contains six compressed arrays. Each contains time_ms, states (6000 x 6 x 76), output_mV and labels.

## 5. Understand the settings

All network settings are in [CONFIG.json](neuroscience/phase_08a/CONFIG.json).

| Setting | Benchmark value |
| --- | --- |
| Excitatory gain A | 3.25 mV |
| Inhibitory gain B | 22 mV |
| Response rates a, b | 0.1 and 0.05 per ms |
| Constant input mu | 0.22 per ms |
| Sigmoid midpoint | 6.0 or 5.52 mV (local AND long-range) |
| Sigmoid slope | 0.56 per mV |
| Global coupling strength | 1 |
| Conduction speed | 3 m/s |
| Integrator | Deterministic Heun |
| Integration steps | 1, 0.5, 0.25 ms |
| Duration | 24 s |
| Saved interval | 4 ms (250 Hz) |
| Analysis window | 4–24 s, excluding endpoint |
| History | Zero, across full delay horizon |

Weights are divided by the maximum incoming row sum (71 in the original data), not normalized independently by row. Rows receive; columns send. Self-connections are preserved. The raw monitor is decimated to the output grid without explicit antialias filtering. PSD analysis is limited to 1–45 Hz. This is the original benchmark convention, not the simplified tutorial's temporal averaging.

## 6. Compare with the previous numerical benchmark

Historical Phase 8A reference values at 0.25 ms:

| Metric | 6.0 mV | 5.52 mV |
| --- | ---: | ---: |
| Regional peak range (Hz) | 10.875–11.000 | 6.750–7.250 |
| Median regional SD (model mV) | 1.042 | 3.231 |
| Mean off-diagonal functional connectivity | 0.169 | -0.0003 |
| Mean phase order | 0.347 | 0.203 |

The 6.0 mV case met the four predefined aggregate step-size diagnostics comparing 0.5 and 0.25 ms. The 5.52 mV case failed the spectral and functional-connectivity diagnostics (median relative PSD error 0.11393 and median absolute FC difference 0.07319). Do not interpret these as disease effects. Even the passing case did not demonstrate convergence of every individual edge.

PSD shows how power is distributed across frequencies. Functional connectivity measures correlation between simulated regional traces, not necessarily direct anatomical connections. Phase order measures alignment of regional oscillatory phases. Read summary.json to see the actual results on your machine and compare with the reference values, not simply whether the figures look similar.

## 7. Optional: repeat and check reproducibility

From each phase directory, using its previously generated results as the local reference:

```sh
# Phase 7B
python benchmark.py replay
python figures.py replay
PHASE07B_REPLAY="$PWD/replay" python -m unittest -v
```

```sh
# Phase 8A
python analyze.py replay replay_full
python figures.py replay replay_full
PHASE08A_REPLAY="$PWD/replay" PHASE08A_REPLAY_FULL="$PWD/replay_full" python -m unittest -v
```

These compare a second run with your own first run, not with the original private artifacts. Exact byte equality may vary across software, operating systems and plotting libraries. Keep the first results intact.

## 8. Your assignment

- Reproduce both baselines; save the software versions, terminal log, summary files and figures.
- Explain what the six state variables represent and why y1 minus y2 is used.
- Explain how structural weights differ from functional connectivity.
- Compare numerical step sizes and explain why a stable peak frequency alone does not establish convergence.
- After reproducing the baseline, investigate one parameter at a time in a separate working copy. The original scripts and plot labels assume two specific midpoint cases and three step sizes; arbitrary configuration edits may require corresponding analysis/plot changes. Document all changes, hold other conditions fixed, and test convergence again.
- Write a short interpretation distinguishing observed numerical results from hypothetical biological effects.

A future amyloid-to-neural model would need evidence linking molecular changes to neuronal parameters, and a suitable observation model to compare regional simulated potentials with scalp EEG. Neither step has been established here. There is no inhibitor in these simulations.

## 9. Sources and provenance

- [TVB documentation](https://docs.thevirtualbrain.org/)
- [TVB library 2.10.0](https://pypi.org/project/tvb-library/2.10.0/)
- [TVB data 3.0.0](https://pypi.org/project/tvb-data/3.0.0/)
- Jansen and Rit (1995), [Electroencephalogram and visual evoked potential generation in a mathematical model of coupled cortical columns](https://doi.org/10.1007/BF00199471).
- Sanz-Leon et al. (2013), [The Virtual Brain: a simulator of primate brain network dynamics](https://doi.org/10.3389/fninf.2013.00010).

See [SOURCE_PROVENANCE.md](SOURCE_PROVENANCE.md) for the original code snapshot and file hashes. The public copy was inspected for relevant files and their dependencies but has not been executed anew. Historical numbers are from the recorded preliminary reports. The original dataset package is loaded and hash-checked locally rather than redistributed. Keep a record of student contributions and AI assistance, and confirm competition attribution requirements with your sponsor.
