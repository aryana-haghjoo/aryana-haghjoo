# Hi, I'm Aryana 🔭✨
### Astrophysicist | AI for Astronomy | Galaxy Spectra | Open-Source Research Software

[![Website](https://img.shields.io/badge/Website-aryana--haghjoo.github.io-6f42c1?logo=githubpages&logoColor=white)](https://aryana-haghjoo.github.io)
[![CV](https://img.shields.io/badge/CV-PDF-b31b1b?logo=adobeacrobatreader&logoColor=white)](https://aryana-haghjoo.github.io/files/CV_Aryana_Haghjoo.pdf)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Publications-4285f4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=1e0tM_cAAAAJ&hl=en)
[![NASA ADS](https://img.shields.io/badge/NASA%20ADS-Record-0b3d91?logo=nasa&logoColor=white)](https://ui.adsabs.harvard.edu/search/q=aryana%20haghjoo&sort=date%20desc)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--3071--7143-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0009-0006-3071-7143)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-aryana--haghjoo-0a66c2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aryana-haghjoo/)
[![X](https://img.shields.io/badge/X-@AryanaHaghjoo-000000?logo=x&logoColor=white)](https://twitter.com/AryanaHaghjoo)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-aryana--haghjoo-ffcc4d)](https://huggingface.co/aryana-haghjoo)
[![Email](https://img.shields.io/badge/Email-aryana.haghjoo%40email.ucr.edu-ea4335?logo=gmail&logoColor=white)](mailto:aryana.haghjoo@email.ucr.edu)

---

### About me
<img src="https://raw.githubusercontent.com/aryana-haghjoo/aryana-haghjoo.github.io/main/assets/img/photography/qasr-bahram-laser-pointer.jpg" width="26%" align="right" alt="Pointing out the Milky Way at Qasr-e Bahram, Kavir National Park, Iran: my first observing night">

I'm a Ph.D. student in Astronomy at the **University of California, Riverside**, working at the intersection of galaxy evolution and machine learning with **Bahram Mobasher** and **Shoubaneh Hemmati** (Caltech/IPAC). I build physics-informed deep-learning models that sharpen low-resolution galaxy spectra, using survey data from **JWST**, and preparing for **Euclid** and the **Nancy Grace Roman Space Telescope**.

Before UCR, I did my M.Sc. in Physics at **McGill University** with Jonathan Sievers and Oscar Hernandez, building an MCMC + Levenberg–Marquardt pipeline to estimate the astrophysical parameters of the **global 21cm signal** and look for hints of non-standard physics in the early universe. I did my B.Sc. at **Sharif University of Technology** in Tehran. Long before that, public observing nights (that's me at my first one, on the right) made me fall for astronomy.

I care about research software that other people can actually use: every project below has a DOI so it can be cited, and most of them install with `pip` or run right in your browser. I've also been a TA at three universities, most recently for Applied Machine Learning and Data Science at UCR.

Outside research I'm usually planning the next road trip (17 countries, 4 continents, 13 US states so far), stopping for national parks and taking [photos](https://aryana-haghjoo.github.io/#photography) along the way.

<br clear="right">

---

### 🧰 Open-source projects
Everything here is free to use. Try it, open an issue, or send a pull request!

#### Deep learning for galaxy spectra

| Project | What it does | |
|---|---|---|
| [**specsr**](https://github.com/aryana-haghjoo/specsr) | Super-resolves JWST/NIRSpec prism spectra by ~10× in resolving power (R ~ 100 → 1000), deblending lines like the [O III] doublet. Software for [Haghjoo et al. 2026](https://arxiv.org/abs/2603.18357). | [![PyPI](https://img.shields.io/pypi/v/specsr.svg)](https://pypi.org/project/specsr/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21943196.svg)](https://doi.org/10.5281/zenodo.21943196) [![HF](https://img.shields.io/badge/%F0%9F%A4%97-weights-ffcc4d)](https://huggingface.co/aryana-haghjoo/specsr) |
| [**specsr-roman**](https://github.com/aryana-haghjoo/specsr-roman) | Spectral super-resolution for slitless grism spectra from the Roman Space Telescope, built not to invent lines the data can't support. | [![PyPI](https://img.shields.io/pypi/v/specsr-roman.svg)](https://pypi.org/project/specsr-roman/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22119689.svg)](https://doi.org/10.5281/zenodo.22119689) [![HF](https://img.shields.io/badge/%F0%9F%A4%97-weights-ffcc4d)](https://huggingface.co/aryana-haghjoo/roman-spectral-superresolution) |
| [**specsrbench**](https://github.com/aryana-haghjoo/specsr-benchmark) | Benchmarks deep learning against seven classical deconvolution methods on held-out JADES spectra, with guards against metrics that reward smoothing. | [![PyPI](https://img.shields.io/pypi/v/specsrbench.svg)](https://pypi.org/project/specsrbench/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22104971.svg)](https://doi.org/10.5281/zenodo.22104971) [![HF](https://img.shields.io/badge/%F0%9F%A4%97-data-ffcc4d)](https://huggingface.co/datasets/aryana-haghjoo/specsr-benchmark) |
| [**zestimatr**](https://github.com/aryana-haghjoo/zestimatr) | Spectroscopic redshifts with calibrated uncertainties from a residual 1D CNN, plus emission-line detection and evaluation tools. | [![PyPI](https://img.shields.io/pypi/v/zestimatr.svg)](https://pypi.org/project/zestimatr/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20835578.svg)](https://doi.org/10.5281/zenodo.20835578) [![HF](https://img.shields.io/badge/%F0%9F%A4%97-weights-ffcc4d)](https://huggingface.co/aryana-haghjoo/zestimatr) |

#### Interactive physics and math

| Project | What it does | |
|---|---|---|
| [**galaxy-spiral-arms**](https://github.com/aryana-haghjoo/galaxy-spiral-arms) | Gas dynamics of spiral arms with a 2D finite-volume solver: shocks in a quasi-static density wave, and transient arms grown by a self-gravitating disk. Runs live in your browser. | [![Demo](https://img.shields.io/badge/demo-live-ff5d73.svg)](https://aryana-haghjoo.github.io/galaxy-spiral-arms/) [![PyPI](https://img.shields.io/pypi/v/spiralarms.svg)](https://pypi.org/project/spiralarms/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24798735.svg)](https://doi.org/10.5281/zenodo.24798735) |
| [**hessian-explorer**](https://github.com/aryana-haghjoo/hessian-explorer) | Drag a patch over a surface and watch the Hessian, its eigenvalues and the bowl / dome / saddle verdict update live. | [![Demo](https://img.shields.io/badge/demo-live-3b8a55.svg)](https://aryana-haghjoo.github.io/hessian/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24800237.svg)](https://doi.org/10.5281/zenodo.24800237) |

#### Tools

| Project | What it does | |
|---|---|---|
| [**ForestTask**](https://github.com/aryana-haghjoo/ForestTask) | A macOS task manager that shows your work as a tree: projects are branches, tasks grow off them, and anything due soon glows. Natural-language editing with Claude or OpenAI. | [![Electron](https://img.shields.io/badge/Electron-macOS-47848f?logo=electron&logoColor=white)](https://github.com/aryana-haghjoo/ForestTask/releases) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21574295.svg)](https://doi.org/10.5281/zenodo.21574295) |

---

### 🔬 Research highlights
- **Super-resolving galaxy spectra, from JWST to Roman** (2024 – present, UCR). A physics-informed pipeline trained on 2,858 paired JADES prism/grating spectra that infers a redshift, then refines emission lines with attention across line tokens. A benchmark against classical deconvolution showed where the network's gains are real (line widths) and where they are not (shrunken amplitudes, invented lines), which shaped the Roman version: trained on 36,404 simulated OpenUniverse2024 spectra, it recovers 85% of the flux of strong lines and leaves undetectable ones near zero. [Paper](https://arxiv.org/abs/2603.18357)
- **Parameter estimation of the global 21cm signal** (2021 – 2023, McGill M.Sc. thesis). MCMC + Levenberg–Marquardt fits of ARES simulations to EDGES data, testing whether exotic physics can explain the observed trough. [Thesis](https://mcgill.scholaris.ca/items/49365533-a3a4-410e-bd3d-ad8bab3e293f)
- **Co-author on 14 papers** (106 citations, h-index 6), including COSMOS-Web large-scale structure and galaxy evolution, and Little Red Dots in *Nature Astronomy*.

---

### 🛠️ Tech stack
- **Languages:** Python, JavaScript, Bash, C, C++, MATLAB, LaTeX
- **ML & science:** PyTorch, NumPy, SciPy, Matplotlib, Hugging Face (models and datasets)
- **Methods:** physics-informed deep learning (transformers, CNNs), MCMC and Bayesian inference, Levenberg–Marquardt fitting, finite-volume hydrodynamics, uncertainty quantification
- **Software practice:** Git, GitHub Actions (CI, PyPI trusted publishing), Zenodo DOIs, SLURM, Electron, GitHub Pages

---

### 📄 Selected publications
- **Haghjoo, A.**, Hemmati, S., Mobasher, B., et al. *Learning to See Sharper: A Physics-Informed Artificial Intelligence Framework for Super-Resolving Galaxy Spectra.* Under review at ApJ. [arXiv:2603.18357](https://arxiv.org/abs/2603.18357)
- **Haghjoo, A.**, Hemmati, S., & Mobasher, B. *Sharper at What Cost? Benchmarking Deep Learning Against Classical Deconvolution for Galaxy Spectral Super-Resolution.* Under review at ApJ.
- **Haghjoo, A.**, Hemmati, S., Mobasher, B., et al. *Spectral Super-Resolution for Roman Grism Spectroscopy.* In preparation.
- Zhang, Y., Ding, X., Yang, L., **Haghjoo, A.**, et al. *Extended Components of Little Red Dots in the Rest-Frame Optical.* Nature Astronomy (2026).

Full list on [NASA ADS](https://ui.adsabs.harvard.edu/search/q=aryana%20haghjoo&sort=date%20desc) and [Google Scholar](https://scholar.google.com/citations?user=1e0tM_cAAAAJ&hl=en). Recorded talks are on my [website](https://aryana-haghjoo.github.io/#talks).

---

💬 Happy to talk about AI for astronomy, spectroscopy, research software, or a good science meme. Reach me at **aryana.haghjoo@email.ucr.edu**.
