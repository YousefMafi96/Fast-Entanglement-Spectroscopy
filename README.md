# Fast entanglement spectroscopy on quantum computers

Simulation code for the paper

> **Fast Entanglement Spectroscopy Algorithm for Quantum Computers**
> Yousef Mafi, Ali G. Moghaddam, and Teemu Ojanen (2026)

The algorithm measures Rényi entanglement entropies of a state $|\psi\rangle = U|0\rangle$ prepared by a **known**
circuit $U$. Two copies are prepared, the $B$ half of one copy and the $A$ half of the other are rotated back with
$U^\dagger$, and the register is measured. The moments ${\rm Tr}\,\rho_A^n$ then become **probabilities of a single bit
string**:

$$P_{\rm node} = \Pr(\text{node} = 0\cdots0) = {\rm Tr}\,\rho_A^3 = e^{-2S_3},\qquad
  P_{\rm all} = \Pr(\text{all} = 0\cdots0) = ({\rm Tr}\,\rho_A^2)^2 = e^{-2S_2}.$$

So $S_2$, $S_3$ and the Rényi non-flatness $S_2-S_3$ (a witness of non-local magic) come from **one circuit**, by
counting one outcome. For odd orders the number of shots scales as $e^{(n-1)S_n}$, quadratically fewer than swap-test
protocols ($e^{2(n-1)S_n}$), and independent of the number of qubits.

This repository contains self-contained Jupyter notebooks that reproduce every figure of the paper **in simulation**:
noiseless sampling and the **FakeAachen** noise model (a snapshot of the `ibm_aachen` processor used in the paper).
No IBM Quantum account is needed, and no hardware jobs are submitted.

---

## Repository layout

```
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_GHZ_states.ipynb                       Fig. 2, Fig. 7(a), Fig. 8(b)
│   ├── 02_magic_witness.ipynb                    Fig. 3
│   ├── 03_dual_unitary_brickwork.ipynb           Fig. 4(a)-(c), Fig. 7(b), Fig. 8(c)
│   ├── 04_XXZ_brickwork.ipynb                    Fig. 4(d)-(f), Fig. 7(c), Fig. 8(d)
│   ├── 05_shot_complexity.ipynb                  Fig. 5 (Appendix A)
│   ├── 06_noise_random_stabilizer_states.ipynb   Fig. 6 (Appendix B)
│   └── *.py                                      the same notebooks as plain Python (Jupytext percent format)
├── results/                                      CSV files written by the notebooks
└── figures/                                      PDF figures written by the notebooks
```

Every notebook is independent and follows the same order: parameters → target circuit → algorithm and
Bell-sampling circuits → exact values → compilation → simulation → post-processing and error mitigation →
figures. The notebooks are stored **with their outputs**, so they can be read on GitHub without running anything.

| Notebook | What it shows | Paper | Runtime* |
|---|---|---|---|
| `01_GHZ_states` | $S_2$, $S_3$ of GHZ states on 4–60 qubits; closed-loop layout; parity-check postselection | Fig. 2, 7(a), 8(b) | ~4 min |
| `02_magic_witness` | Four-qubit Clifford circuit with one $R_Z(\phi)$: non-flatness vanishes at Clifford angles | Fig. 3 | <1 min |
| `03_dual_unitary_brickwork` | iSWAP + $R_Y(\pi/4)$ brickwork on 6 qubits, $L=1$–6 layers; CDR | Fig. 4(a)–(c), 7(b), 8(c) | ~15 min |
| `04_XXZ_brickwork` | Trotterized XXZ chain ($J=1$, $\Delta=0.5$, $\delta t=0.125$), $L=1$–12; particle-number postselection | Fig. 4(d)–(f), 7(c), 8(d) | ~30 min |
| `05_shot_complexity` | Shots needed for $\sigma_S=0.05$ vs. entanglement: algorithm, Bell sampling, three-copy test | Fig. 5 | <1 min |
| `06_noise_random_stabilizer_states` | Raw estimates of noisy random stabilizer states ($r=3$) | Fig. 6 | ~40 min |

\*On a 2-core laptop.

## Installation

```bash
git clone https://github.com/<user>/Fast-entanglement-spectroscopy.git
cd Fast-entanglement-spectroscopy
python -m venv .venv && source .venv/bin/activate      # optional
pip install -r requirements.txt
jupyter lab notebooks/
```

Tested with Python 3.13, Qiskit 2.6.2, Qiskit Aer 0.18.2 and qiskit-ibm-runtime 0.52.1 (used only for
`FakeAachen`). The notebooks write to `../results` and `../figures`, so run them from the `notebooks/` folder.

## Simulation modes

| Mode | Description |
|---|---|
| exact | Exact entropies from the statevector (Schmidt values) or, for stabilizer states, from the stabilizer tableau |
| `ideal` | Noiseless sampling of the **compiled** circuits, with the same number of shots as on hardware |
| `fake` | The same compiled circuits with the noise model of `FakeAachen` (gate errors with $T_1$/$T_2$ relaxation, readout errors), **Pauli-twirled** |

* **Pauli twirling.** On hardware, gate and measurement twirling turned every error into stochastic Pauli noise. In the
  simulations each FakeAachen gate error is therefore replaced by its Pauli twirl,
  $p_P=\sum_k|{\rm Tr}(PK_k)|^2/4^m$, and readout errors are kept as they are. Without the twirl, amplitude damping
  is non-unital and pulls erroneous outcomes toward $0\cdots0$, which biases the estimators (Appendix B).
* **GHZ (Clifford circuits, up to 60 qubits).** The twirled noise keeps the circuits Clifford, so they are sampled
  with an exact, vectorized **Pauli-frame sampler** (noiseless outcomes of the stabilizer state XOR the propagated
  Pauli error frame). Inside the notebook it is checked against Aer's stabilizer simulator with the same noise model,
  and it is about 100× faster.
* **Magic witness, dual-unitary and XXZ circuits (8–12 qubits).** Aer density-matrix simulator.
* **Figs. 5 and 6.** Random stabilizer states with $r$ ebits across the cut. The ideal outcome distributions are
  resampled (Fig. 5), and local depolarizing noise is applied to the prepared copies (Fig. 6). The three-copy test
  uses an exact formula for ${\rm Tr}\,\rho_A^3$ of the noisy state. Both are checked against exact density-matrix
  calculations.

## Error mitigation (Appendix C, Table I)

Applied in this order, with error bars from 100 bootstrap resamples of the counts (the full pipeline is repeated for
each resample):

1. **Readout correction.** Inverse of the per-qubit assignment matrices from the backend calibration.
2. **Symmetry-based postselection.**
   * Algorithm: all parity checks satisfied by the ideal output, found by Gaussian elimination over GF(2). They come
     from the union of the ideal supports of the target circuit and its Clifford calibration circuits, so the same
     checks apply to both. For GHZ they are the Z-type stabilizers of the compiled circuit, with their signs.
   * XXZ: conservation of the excitation number after undoing the Néel preparation.
   * Bell sampling: an even total number of singlets.
3. **Clifford calibration.** The non-Clifford angles are set to multiples of $\pi/2$, which gives circuits with the
   same compiled structure.
   * Magic witness and dual-unitary circuits: Clifford data regression (CDR), a line through the Clifford points.
   * XXZ: rescaling with a single Clifford circuit ($\theta=\varphi=\pi/2$).
   * GHZ: none. The circuits are Clifford, and results are reported after postselection without readout correction,
     which would over-correct.

| Experiment | Readout corr. | Parity checks | Particle number | Singlet parity | Calibration |
|---|:-:|:-:|:-:|:-:|:-:|
| GHZ | – | ✓ | – | ✓ | – |
| Magic witness | ✓ | ✓ | – | ✓ | CDR |
| Dual-unitary | ✓ | ✓ | – | ✓ | CDR |
| XXZ | ✓ | ✓ | ✓ | ✓ | single Clifford circuit |

## Simulation versus hardware

The simulations reproduce the trends of the hardware experiments, but the FakeAachen noise model is milder than the
real device. It has no idle decoherence during the long waits of sequential circuits, no crosstalk or leakage, and no
drift. As a result, more shots survive postselection in simulation than on hardware, for example about 44% versus
1.2% for the 60-qubit GHZ algorithm circuit. The hardware data in the paper were taken on `ibm_aachen` with dynamical
decoupling (XY4) and gate and measurement twirling (32 randomizations); those settings have no effect in these
simulations and are not used.

## Key simulated results (FakeAachen)

| Experiment | Result (FakeAachen, after mitigation) | Paper (hardware) |
|---|---|---|
| GHZ, 60 qubits | $S_2=S_3=0.696\pm0.004$, Bell $S_2=0.706\pm0.013$ (exact $\ln2=0.693$); all sizes within 0.01 of $\ln2$ | $0.76\pm0.03$; within 3.5% up to 56 qubits |
| GHZ, compiled 60-qubit circuit | algorithm 116 CZ (closed loop, no SWAPs), Bell sampling 343 CZ | about 3× fewer |
| GHZ, parity checks / kept shots at 60 qubits | 58 vs 31 checks; kept 0.44 vs 0.26 | ~2× more checks; kept 0.012 vs 0.0008 |
| Magic witness | mean error of $S_2-S_3$: 0.049 raw → 0.002 after CDR | non-flatness follows exact curve |
| Dual-unitary | non-flatness matches exact up to $L=4$, overestimated at $L=5,6$; checks 12, 4, 0, … | same trend |
| XXZ | checks 9 ($L=1$), 1 ($L\ge2$); kept 0.46 vs 0.72 at $L=12$; non-flatness overestimated from $L\approx4$ | kept 0.37 vs 0.67; good up to $L\approx7$ |
| Shot complexity, $r=3$ | $S_3$: 6.4×10³ (algorithm) vs 4.2×10⁵ (three-copy); $S_2$: 6.4×10³ vs 2.5×10⁴ (Bell) | 6×10³ vs 4×10⁵ |
| Noise, $p_{\rm dep}=0.1$, $N=32$ | raw $S_3=3.33$, $S_2=4.60$, Bell $S_2=4.57$ (exact 2.08): $S_3$ is the most robust | same ordering |

The simulated noise is milder than the device, so mitigated values are closer to the exact ones than on hardware,
except for the XXZ non-flatness at depth, where the noise bias $\tfrac12\ln(f_1/f_{\rm all})$ (Eq. (B2)) appears earlier.

## Citation

If you use this code, please cite the paper:

```bibtex
@article{Mafi2026FastEntanglementSpectroscopy,
  title   = {Fast Entanglement Spectroscopy Algorithm for Quantum Computers},
  author  = {Mafi, Yousef and Moghaddam, Ali G. and Ojanen, Teemu},
  year    = {2026},
  note    = {arXiv:2612.36851}
}
```

The algorithm builds on the many-body entanglement swapping protocol of S. Huhtanen, Y. Mafi, A. G. Moghaddam and
T. Ojanen, Phys. Rev. Research **8**, 013152 (2026).

## Acknowledgments

Supported by the Research Council of Finland (project 362573), the Finnish quantum flagship program and the Finnish
Center of Excellence in Quantum Materials (QMAT). We acknowledge the use of IBM Quantum Credits.
