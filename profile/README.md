<div align="center">

# ModelDiet

### Measure. Understand. Optimize.

**An open-source ecosystem for computational performance engineering.**

Lightweight, transparent and extensible tools for profiling, understanding and visualizing the resource consumption of Python workloads and machine learning models.

[![Website](https://img.shields.io/badge/Website-ModelDiet-0891b2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://modeldiet.github.io/)
[![Documentation](https://img.shields.io/badge/Documentation-Read%20the%20Docs-2563eb?style=for-the-badge&logo=readthedocs&logoColor=white)](https://modeldiet.github.io/modeldiet/)
[![PyPI](https://img.shields.io/pypi/v/modeldiet?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/modeldiet/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](https://github.com/modeldiet/modeldiet/blob/master/LICENSE)

[Explore our projects](https://modeldiet.github.io/projects/) · [Get started](https://modeldiet.github.io/modeldiet/) · [Contribute](https://modeldiet.github.io/community/) · [Roadmap](https://modeldiet.github.io/roadmap/)

</div>

---

## Why ModelDiet?

Building a working model or application is only part of the engineering process.

Understanding how efficiently it executes is equally important.

- How long does your workload take to execute?
- What happens beyond average latency?
- How much memory does inference consume?
- How can performance measurements be standardized and compared?
- How do different execution environments affect performance?

ModelDiet aims to make these questions easier to answer through a unified ecosystem of lightweight and composable performance engineering tools.

We believe that performance measurement should be accessible, reproducible and transparent — without introducing unnecessary complexity into your workflow.

## Our Ecosystem

| Project | Description | Status |
|---|---|---|
| [**ModelDiet Core**](https://github.com/modeldiet/modeldiet) | Lightweight latency and memory profiling for Python functions and fitted machine learning models. | Released |
| [**ModelDiet Visualization**](https://github.com/modeldiet/modeldiet-visualization) | Interactive visualization, interpretation and comparison of profiling results. | In development |
| [**ModelDiet Hardware**](https://github.com/modeldiet/modeldiet-hw) | Hardware-aware profiling and device-specific performance measurements. | Early development |
| [**ModelDiet Website**](https://modeldiet.github.io/) | The central hub for our projects, documentation, community and roadmap. | Live |

Each project is designed to have a focused responsibility while contributing to a connected performance engineering ecosystem.

```mermaid
flowchart TD
    A[Python Functions] --> C[ModelDiet Core]
    B[Machine Learning Models] --> C
    C --> D[Structured Profiling Results]
    D --> E[ModelDiet Visualization]
    F[ModelDiet Hardware] -. Future integration .-> D
    E --> G[Performance Insights]
```

## Get Started

ModelDiet Core is available on PyPI.

```bash
pip install modeldiet
```

Profile a Python function with minimal changes to your existing code:

```python
from modeldiet import profile_function


@profile_function
def compute(n):
    return sum(i**2 for i in range(n))


compute(10000)
```

For more controlled profiling, use the explicit profiling API:

```python
from modeldiet import profile_callable

result = profile_callable(
    compute,
    args=(10000,),
    metrics=("latency", "memory"),
)
```

Explore the complete API, configuration options and usage examples in our [documentation](https://modeldiet.github.io/modeldiet/).

## What Can You Measure?

| Category | Measurements |
|---|---|
| Execution latency | Mean latency and percentile measurements |
| Python memory | Traced Python memory allocations |
| Process memory | Resident Set Size and sampled peak memory |
| Model inference | Execution performance of fitted estimators |
| Reporting | Structured JSON and Markdown exports |

ModelDiet focuses on workload-oriented measurements, providing structured results that can be inspected, exported and consumed by other tools.

## Who Is ModelDiet For?

- **Machine learning engineers** measuring inference performance.
- **Python developers** investigating execution latency and memory consumption.
- **Data scientists** evaluating computational resource requirements.
- **Systems engineers** exploring workload efficiency.
- **Researchers** designing reproducible performance experiments.
- **Open-source contributors** interested in profiling, visualization and performance engineering.

## Our Engineering Principles

**Simplicity** — Performance measurement should not require complicated infrastructure.

**Correctness** — Reliable measurements matter more than impressive-looking numbers.

**Reproducibility** — Profiling experiments should be transparent and repeatable.

**Modularity** — Independent components should have focused responsibilities.

**Extensibility** — New workloads, measurements and execution environments should be supported without unnecessary architectural complexity.

**Openness** — Knowledge, development and technical decisions should remain accessible to the community.

## Where We Are Going

ModelDiet is evolving beyond a standalone profiling package into a broader open-source performance engineering ecosystem.

Our planned development areas include:

- Interactive performance visualization.
- Workload comparison and analysis.
- Standalone performance reports.
- Hardware-aware profiling.
- GPU and accelerator measurements.
- Deep learning workload support.
- Measurement validation and reproducibility.
- Performance regression detection.

Explore our [development roadmap](https://modeldiet.github.io/roadmap/) to learn more.

## Build With Us

ModelDiet is an open-source initiative, and we welcome contributors from different technical backgrounds.

Whether you are an experienced systems engineer, a machine learning researcher or someone making your first open-source contribution, there are meaningful ways to participate.

### Areas of contribution

| Area | Opportunities |
|---|---|
| Python engineering | Profiling APIs, workload abstractions and core functionality |
| Machine learning | Model adapters and inference experiments |
| Visualization | Interactive charts, dashboards and performance reports |
| Systems engineering | Memory measurement, hardware profiling and device instrumentation |
| Research | Measurement methodology, accuracy and reproducibility |
| Frontend | Website development and visualization interfaces |
| Documentation | Tutorials, examples and developer guides |
| Testing | Regression tests, integration tests and measurement validation |

Start by exploring our repositories, discussing an idea or opening an issue.

[Join our community](https://modeldiet.github.io/community/) · [Explore repositories](https://github.com/orgs/modeldiet/repositories) · [Report an issue](https://github.com/modeldiet/modeldiet/issues)

## Explore ModelDiet

<div align="center">

[![Official Website](https://img.shields.io/badge/Official%20Website-Explore%20ModelDiet-0891b2?style=for-the-badge)](https://modeldiet.github.io/)

[![GitHub](https://img.shields.io/badge/GitHub-Explore%20Projects-181717?style=for-the-badge&logo=github)](https://github.com/modeldiet)
[![PyPI](https://img.shields.io/badge/PyPI-Install%20ModelDiet-3775A9?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/project/modeldiet/)
[![Community](https://img.shields.io/badge/Community-Contribute-059669?style=for-the-badge)](https://modeldiet.github.io/community/)

---

**Performance is not an afterthought. It is an engineering discipline.**

Built openly. Designed for developers. Driven by curiosity.

If ModelDiet aligns with your interests, consider starring our repositories and helping us build the next generation of open-source profiling tools.

</div>
