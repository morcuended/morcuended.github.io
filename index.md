---
layout: default
title: Daniel Morcuende
role: Software Developer & AIV Lead for the Science User Support System of CTAO
tagline: PhD in Astrophysics · Berlin, Germany
links:
  GitHub: https://github.com/morcuended
  LinkedIn: https://www.linkedin.com/in/daniel-morcuende-1160bb2b2/
  ORCID: https://orcid.org/0000-0001-9400-0922
highlights:
  AIV lead: assembly, integration and verification, assessing whether software from several teams is ready to integrate and release
  Test automation: user interface and performance tests for integration and verification
  Kubernetes, GitOps: deployments with Helm and Flux, with observability
---

## Profile

Software developer working across development, quality assurance, and assembly, integration and verification (AIV) in the Science User Support System of the Cherenkov Telescope Array Observatory (CTAO). This system gives scientists access to the observatory’s data: I own its integration tests, requirements verification and staging deployments. Before that I was a postdoctoral researcher at IAA-CSIC, where I was a core developer of Gammapy, and completed a PhD in Astrophysics, developing data pipelines and Python analysis software during the commissioning of CTAO’s LST-1 telescope.

## Experience

### Software Developer, AIV lead
*Cherenkov Telescope Array Observatory (CTAO), Berlin area · March 2025 – present*

I work on the Science User Support System (SUSS), the software scientists will use to propose observations and to access data and analysis tools.

- **Integration and release:** lead AIV, assessing whether software contributed by different teams is ready to integrate and release. Wrote the AIV and release procedure.
- **Testing and QA:** own the integration tests and the verification of requirements, from use cases and test strategy to automated browser tests (Playwright) and load tests (k6). Own the SUSS QA plan.
- **Platform and CI/CD:** own CI/CD and staging deployments on Kubernetes with Helm and Flux (GitOps) for a multi-service stack (FastAPI, Next.js, PostgreSQL, Redis, OIDC login), and set up its observability. Wrote the deployment strategy.
- **Development:** automate AIV and release workflows, and review and integrate software from in-kind contributor teams. Wrote the development life cycle and software standards.
- **Operations:** prepare the system for operations by writing the operations plan and service requests.

### Postdoctoral Researcher, Scientific Software
*Instituto de Astrofísica de Andalucía (IAA-CSIC), Granada, Spain · 2023 – 2025*

- Maintained and extended the Python analysis software of LST-1, the first Large-Sized Telescope built for CTAO, including CI/CD and collaborative code review.
- Core developer of Gammapy, the open-source Python library chosen as the basis of CTAO’s science analysis tools, responsible for CI/CD, packaging (including the conda to uv migration), dependency maintenance and benchmarking.
- Coordinated around 10 people running the fast offline analysis of LST-1 data.

### Doctoral Researcher
*Universidad Complutense de Madrid, Spain · 2018 – 2023*

- Lead developer of LSTOSA, the pipeline that orchestrated next-day data reduction for LST-1 during commissioning, on a telescope recording about 3 TB per hour.
- Automated the processing chain on the on-site computing cluster with SLURM, including data-quality checks and provenance tracking for reproducible results.
- One of the core developers and maintainers of lstchain, the telescope’s analysis library.
- Served on the Software Board of the MAGIC telescopes, supervising and maintaining on-site data analysis.

## Skills

- **QA and testing:** test strategy, integration and system testing, requirements verification, Playwright, k6 load testing, QA planning
- **Software development:** Python, shell scripting, Git, code review, CI/CD (GitLab CI, GitHub Actions), SonarQube, open-source collaboration, data pipelines
- **Platform and delivery:** Kubernetes, Helm, Flux (GitOps), Docker, Harbor, staging environments, observability (Grafana, Prometheus, Loki), PostgreSQL, MySQL, release management
- **Engineering process:** software development life cycle, use cases, deployment strategy, operations planning
- **Data and science:** SLURM batch processing, time-series and spectral analysis, Monte Carlo simulation

## Open source and selected publications

- **[LSTOSA](https://lstosa.readthedocs.io/en/main/)**, lead developer: on-site data processing pipeline for LST-1.
- **[lstchain](https://github.com/cta-observatory/cta-lstchain)**, one of the core developers and maintainers: analysis library for LST-1.
- **[Gammapy](https://gammapy.org)**, core developer and co-author of its two reference papers:
  - [Gammapy v2.0: An upgrade of the Python package for gamma-ray astronomy](https://doi.org/10.1051/0004-6361/202662000), Astronomy & Astrophysics (2026).
  - [Gammapy: A Python package for gamma-ray astronomy](https://doi.org/10.1051/0004-6361/202346488), Astronomy & Astrophysics 678, A157 (2023).
- **[Observations of the Crab Nebula and Pulsar with the Large-sized Telescope Prototype of the Cherenkov Telescope Array](https://doi.org/10.3847/1538-4357/ace89d)**, co-author, The Astrophysical Journal 956, 80 (2023): the LST-1 performance paper.
- **[Long-term multi-wavelength study of 1ES 0647+250](https://doi.org/10.1051/0004-6361/202244477)**, co-author, Astronomy & Astrophysics 670, A49 (2023): gamma-ray data analysis, distance estimate and drafting.
- **[Detection of the distant quasar OP 313 with the first Large-Sized Telescope of CTAO](https://doi.org/10.1051/0004-6361/202558646)**, co-author, Astronomy & Astrophysics 712, A91 (2026): the most distant blazar detected at very high energies at the time of its discovery (z = 0.997).

## Education

**PhD in Astrophysics**, Universidad Complutense de Madrid, 2023. [Thesis](https://hdl.handle.net/20.500.14352/103160) on LST-1 performance, the Cherenkov technique and blazar emission.
