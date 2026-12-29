---
layout: default
title: Daniel Morcuende
role: Software Developer & AIV Lead for the Science User Support System of CTAO
tagline: PhD in Astrophysics · Berlin, Germany
links:
  GitHub: https://github.com/morcuended
  CTAO GitLab: https://gitlab.cta-observatory.org/dmorcuende
  LinkedIn: https://www.linkedin.com/in/daniel-morcuende-1160bb2b2/
  ORCID: https://orcid.org/0000-0001-9400-0922
highlights:
  AIV lead and QA: assembly, integration and verification, assessing whether software from several teams is ready to integrate and release
  Python development: 5+ years building data pipelines and open-source scientific software
  Test automation: checking that the system meets its requirements and performs under load
  Kubernetes and GitOps: repeatable, maintainable and production-ready deployments, with observability
---

## Profile

I lead the integration, verification and deployment of the Science User Support System (SUSS) of the Cherenkov Telescope Array Observatory (CTAO), the software scientists will use to propose observations and to access data and analysis tools. I own its integration tests, requirements verification and deployments, and define how software from several teams is tested and released.

I come from the scientific side of the same project. During my PhD in Astrophysics I led development of the next-day data processing pipeline for LST-1, CTAO’s first Large-Sized Telescope, and evaluated the telescope’s performance. As a postdoctoral researcher I was a core developer of Gammapy, the open-source Python library behind CTAO’s science analysis tools.

## Experience

### Software Developer, AIV lead
*Cherenkov Telescope Array Observatory, Berlin area · Mar 2025 – present*

- **Integration and verification:** lead AIV, assessing whether the software of 5 international teams is ready for integration, and integrating and verifying the different components of SUSS.
- **Team coordination:** established a common way of developing, testing and releasing software across those teams, coordinate their onboarding and guide their development.
- **Testing and QA:** set up the QA framework followed by the teams, and own integration testing and requirements verification, with automated browser tests (Playwright) and load tests (k6). Work with project scientists to turn analysis use cases into requirements and verification criteria.
- **Platform and automation:** run CI/CD and Kubernetes deployments following GitOps practices, with observability built in, and automate AIV and release workflows to reduce manual work.
- **Operations:** lead the move from development to production in the data centres hosting the system. Prepared operations plan.

### Postdoctoral Researcher, Scientific Software
*Instituto de Astrofísica de Andalucía (IAA-CSIC), Granada, Spain · 2023 – 2025*

- Core developer of Gammapy, responsible for its CI/CD infrastructure.
- Continued as a core developer of lstchain, work I began during my PhD.
- Coordinated 12+ people running the fast offline analysis of LST-1 data.
- Exploited LST-1 data scientifically, leading the analysis of OP 313, the most distant blazar detected in very-high-energy gamma rays.
- Supervised 2 master’s students and 1 intern.

### Doctoral Researcher
*Universidad Complutense de Madrid, Spain · 2018 – 2023*

- Led development of lstosa for a telescope recording about 3 TB per hour, automating the processing chain on the on-site computing cluster (SLURM) with data-quality checks and provenance tracking for reproducible results.
- Science performance study of the LST-1 telescope during its commissioning phase and analysis of its first astrophysical data.
- Applied Monte Carlo simulation techniques to the reconstruction of gamma-ray data.
- Contributed to several studies of gamma-ray emitting blazars with data from the MAGIC telescopes.
- Member of the Software Board of the MAGIC telescopes, supervising and maintaining on-site data analysis.

## Skills

- **QA and testing:** test strategy, integration and system testing, requirements verification, Playwright, k6 load testing, QA planning
- **Software development:** Python, shell scripting, Git, code review, CI/CD (GitLab CI, GitHub Actions), open-source collaboration
- **Platform and delivery:** Kubernetes, Helm, FluxCD (GitOps), Docker, observability (Grafana, Prometheus, Loki), PostgreSQL, release management
- **Engineering process:** software development life cycle, use cases, requirements, deployment strategy, operations planning
- **Data and science:** scientific data pipelines, workload management systems, time-series and spectral analysis, Monte Carlo simulation

## Open source

- **[lstosa](https://lstosa.readthedocs.io/en/main/)**, lead developer, 2019 – 2023: pipeline for next-day processing of LST-1 data at the telescope site.
- **[lstchain](https://github.com/cta-observatory/cta-lstchain)**, core developer, 2019 – 2025: analysis library for LST-1 data.
- **[Gammapy](https://gammapy.org)**, core developer, 2023 – 2025: Python library for gamma-ray data analysis.

## Education

**PhD in Astrophysics**, Universidad Complutense de Madrid, 2023. [Thesis](https://hdl.handle.net/20.500.14352/103160) on LST-1 science performance, the effect of fluorescence in the imaging Cherenkov technique and multi-wavelength study of blazar emission.

## Selected publications

- **[Observations of the Crab Nebula and Pulsar with the Large-sized Telescope Prototype of the Cherenkov Telescope Array](https://doi.org/10.3847/1538-4357/ace89d)**, ApJ 956, 80 (2023).
- **[Long-term multi-wavelength study of 1ES 0647+250](https://doi.org/10.1051/0004-6361/202244477)**, A&A 670, A49 (2023).
- **[Detection of the distant quasar OP 313 with the first Large-Sized Telescope of CTAO](https://doi.org/10.1051/0004-6361/202558646)**, A&A 712, A91 (2026).
