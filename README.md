# Hadj Abdelkader Benzater

PhD, Lecturer & Research Team Leader at **École Militaire Polytechnique (EMP), Algiers**.

I study cooperative compressed spectrum sensing, joint sparse recovery and
sub-Nyquist acquisition, connecting algorithms with SDR and RF receiver design.
My research tools include MATLAB, Python, GNU Radio and USRP platforms.

[Research website](https://lhadjbenzater.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=EIegGugAAAAJ) · [ORCID](https://orcid.org/0009-0006-2533-0315) · [Web of Science](https://www.webofscience.com/wos/author/record/KBB-2975-2024) · [ResearchGate](https://www.researchgate.net/profile/Hadj-Benzater) · [LinkedIn](https://www.linkedin.com/in/hadj-abdelkader-benzater/)

## [Telecommunications Lab](https://lhadjbenzater.github.io/lab.html)

Try these experiments in your browser. Each uses simulated signals or an analytical model.

| Question | Explore |
| --- | --- |
| How many measurements are enough to recover a sparse spectrum? | [Compressed Sensing Playground](https://lhadjbenzater.github.io/playground.html) · [MRMP Simulator](https://lhadjbenzater.github.io/mrmp.html) |
| When does combining receivers help, and when do their signals cancel? | [VDS Demonstrator](https://lhadjbenzater.github.io/vds.html) · [Receiver Phase Study](https://lhadjbenzater.github.io/ccss.html) |
| How do gain and noise figure affect detection? | [LNA Design Tool](https://lhadjbenzater.github.io/lna.html) · [RF Front-End & Sensing Explorer](https://lhadjbenzater.github.io/rf-sensing.html) |

### Reproduce a cooperative sensing experiment

- **Software** · [CCSS-Toolbox v0.1.0](https://github.com/LhadjBENZATER/CCSS-Toolbox/releases/tag/v0.1.0) for MATLAB · [File Exchange](https://www.mathworks.com/matlabcentral/fileexchange/185686-ccss-toolbox-cooperative-compressive-spectrum-sensing) · [Cite the software](https://doi.org/10.5281/zenodo.25845846)
- **Synthetic dataset** · [CCSS-Benchmark Explorer](https://lhadjbenzater.github.io/benchmark.html) · [Download and cite the pilot dataset](https://doi.org/10.5281/zenodo.25846617)

## Start with a runnable example

Download a repository release, open its directory in MATLAB, and run the command
below. Each new example generates its inputs and writes figures and numerical
outputs. The repository README documents assumptions, MATLAB requirements and
the scope of the associated paper experiments.

| Research project | MATLAB quick start |
|---|---|
| [MRMP: joint sparse recovery](https://github.com/LhadjBENZATER/Multivector-Redused-set-Matching-Pursuit) | `demo_mrmp` |
| [Cooperative spectrum sensing](https://github.com/LhadjBENZATER/Cooperative-Compressed-Spectrum-Sensing) | `demo_ccss` |
| [Sparse support tracking](https://github.com/LhadjBENZATER/Support-Tracking-in-CS) | `demo_support_tracking` |
| [Overlapping-subband fusion](https://github.com/LhadjBENZATER/Overlap-and-Correlation-based-fusion-rule) | `demo_fusion` |
| [LNA gain and noise figure](https://github.com/LhadjBENZATER/LNA-Design) | `demo_lna` |

**Suggested starting point:** the MRMP example compares the reference solver
with SOMP on paired physical and virtual measurements. It reports bin-level
Pd, Pf, F1 and measured elapsed time.

These demonstrations use synthetic or analytic inputs. They are distinct from
the papers' full numerical campaigns and hardware recordings. Numerical checks
and example generation run automatically in MATLAB R2024a on GitHub Actions.

## Research interests

- Cooperative spectrum sensing, virtual data synthesis and decision fusion.
- Greedy sparse recovery and multiple-measurement-vector models.
- Practical compressed acquisition, SDR validation and RF gain–noise trade-offs.

## Awards

**Best Paper Award — Computer Networks Track**  
Co-recipient at the International Symposium on iNnovative Informatics of Biskra (ISNIB 2026), December 2026.

## Publications and collaboration

Browse [my publication archive](https://lhadjbenzater.github.io/papers/)
or [all five MATLAB examples](#start-with-a-runnable-example).
For research collaboration, reproducibility questions or R&D opportunities,
use the [contact information on my website](https://lhadjbenzater.github.io/#contact).
For a code issue, include your MATLAB release, command and full error in the
relevant repository's issue tracker.
