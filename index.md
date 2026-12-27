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
  Python development: 5+ years building data pipelines and open-source scientific software
  Kubernetes, GitOps: deployments with Helm and FluxCD, with observability
---

## Profile

Software developer working across development, quality assurance, and assembly, integration and verification (AIV) in the Science User Support System of the Cherenkov Telescope Array Observatory (CTAO). This system gives scientists access to the observatory’s data: I own its integration tests, requirements verification and staging deployments. Before that I was a postdoctoral researcher at IAA-CSIC, where I was a core developer of Gammapy, and completed a PhD in Astrophysics at UCM, developing the next-day data analysis pipelines for the commissioning of CTAO’s LST-1 telescope.

## Experience

### Software Developer, AIV lead
*Cherenkov Telescope Array Observatory (CTAO), Berlin area · March 2025 – present*

I work on the Science User Support System (SUSS), the software scientists will use to propose observations and to access data and analysis tools.

- **Integration and release:** lead AIV, assessing whether software contributed by different teams is ready to integrate and release. Wrote the SUSS AIV and release procedure.
- **Testing and QA:** own the integration tests and the verification of requirements, including automated browser tests (Playwright) and load tests (k6). Own the SUSS QA plan.
- **Platform and CI/CD:** own CI/CD and staging deployments on Kubernetes following GitOps practices for a multi-service stack, and set up its observability. Wrote the SUSS deployment strategy.
- **Development:** automate AIV and release workflows, and review and integrate software from in-kind contributor teams. Wrote the SUSS development life cycle and software standards.
- **Operations:** prepare the system for operations by writing the operations plan and service requests.

### Postdoctoral Researcher, Scientific Software
*Instituto de Astrofísica de Andalucía (IAA-CSIC), Granada, Spain · 2023 – 2025*

- Maintained and extended the Python analysis software of LST-1, the first Large-Sized Telescope built for CTAO, including CI/CD pipelines.
- Core developer of Gammapy, the open-source Python gamma-ray analysis library which is the basis of CTAO’s science analysis tools. I was responsible for its CI/CD infrastructure.
- Coordinated 10+ people running the fast offline analysis of LST-1 data.
- Maintainer of the analysis pipeline (*iop4*) of monitoring programs with optical telescopes.

### Doctoral Researcher
*Universidad Complutense de Madrid, Spain · 2018 – 2023*

- Lead developer of *lstosa*, the pipeline that orchestrated next-day data reduction for LST-1 during commissioning, on a telescope recording about 3 TB per hour. Automated the processing chain on the on-site computing cluster with a workload management system (SLURM), including data-quality checks and provenance tracking for reproducible results.
- Science performance study of LST-1 telescope during its commissioning phase and analysis of its first astrophysical data.
- Core developer of *lstchain*, the LST-1 telescope’s analysis library.
- Member of the Software Board of the MAGIC telescopes, supervising and maintaining on-site data analysis.

## Skills

- **QA and testing:** test strategy, integration and system testing, requirements verification, Playwright, k6 load testing, QA planning
- **Software development:** Python, shell scripting, Git, code review, CI/CD (GitLab CI, GitHub Actions), open-source collaboration
- **Platform and delivery:** Kubernetes, Helm, FluxCD (GitOps), Docker, observability (Grafana, Prometheus, Loki), PostgreSQL, release management
- **Engineering process:** software development life cycle, use cases, requirements, deployment strategy, operations planning
- **Data and science:** scientific data pipelines, workload management systems, time-series and spectral analysis, Monte Carlo simulation

## Open source and selected publications (corresponding author)

- **[lstosa](https://lstosa.readthedocs.io/en/main/)**, lead developer: on-site data processing pipeline for LST-1.
- **[lstchain](https://github.com/cta-observatory/cta-lstchain)**, core developer: analysis library for LST-1.
- **[Gammapy](https://gammapy.org)**, core developer.
- **[Observations of the Crab Nebula and Pulsar with the Large-sized Telescope Prototype of the Cherenkov Telescope Array](https://doi.org/10.3847/1538-4357/ace89d)**, ApJ 956, 80 (2023).
- **[Long-term multi-wavelength study of 1ES 0647+250](https://doi.org/10.1051/0004-6361/202244477)**, A&A 670, A49 (2023).
- **[Detection of the distant quasar OP 313 with the first Large-Sized Telescope of CTAO](https://doi.org/10.1051/0004-6361/202558646)**, A&A 712, A91 (2026).

## Education

**PhD in Astrophysics**, Universidad Complutense de Madrid, 2023. [Thesis](https://hdl.handle.net/20.500.14352/103160) on LST-1 science performance, the effect of fluorescence in the imaging Cherenkov technique and multi-wavelength study of blazar emission.
