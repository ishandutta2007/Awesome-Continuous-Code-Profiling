# Awesome-Continuous-Code-Profiling

# Awesome Continuous Code Profiling 🌟

> **Top Continuous Code Profiling (Opensource)**  
> A curated list of the best continuous / always-on code profilers for production environments — with a strong focus on **open-source** and self-hostable solutions.  
> 🌟 **Star if you like it!** 🌟

Continuous profiling collects CPU, memory, and other profiles from running applications with very low overhead, stores them over time, and lets you query flame graphs and compare periods. Commercial platforms such as Datadog Continuous Profiler, New Relic, Dynatrace, and Polar Signals Cloud offer polished hosted experiences, while mature open-source projects (Grafana Pyroscope, Parca, Intel Continuous Profiler / gProfiler, and others) enable full self-hosting and deep customization.

This list prioritizes **open-source GitHub projects and self-hostable tools** while keeping SaaS/hosted platforms clearly separated.

## Table of Contents

- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS / Hosted Platforms

These are popular commercial continuous profiling and APM platforms:

- **[Datadog Continuous Profiler](https://www.datadoghq.com/product/code-profiling/)** — Always-on production profiler tightly integrated with Datadog APM, metrics, and traces.
- **[Polar Signals Cloud](https://www.polarsignals.com/)** — Hosted continuous profiling service (eBPF-based) built by the creators of Parca.
- **[Grafana Cloud (Pyroscope)](https://grafana.com/products/cloud/)** — Managed offering of Grafana Pyroscope with seamless Grafana integration.
- **[New Relic](https://newrelic.com/)** — Full-stack observability platform with continuous code-level profiling.
- **[Dynatrace](https://www.dynatrace.com/)** — AI-powered observability with automatic continuous profiling and code-level insights.
- **[AppDynamics](https://www.appdynamics.com/)** — Enterprise APM with code-level diagnostics and profiling capabilities.
- **[Elastic Observability / Profiling](https://www.elastic.co/observability)** — Elastic’s continuous profiling offering integrated with Elasticsearch and Kibana.
- **[JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html)** — Popular commercial Java profiler (more traditional/session-based, also used in production scenarios).
- **Amazon CodeGuru Profiler**, **Google Cloud Profiler**, and similar cloud-native managed profilers.

## Open-Source GitHub Projects

Open-source continuous profilers and related tools that can be self-hosted. These form the core of modern always-on profiling stacks.

### Leading Continuous Profilers

- **[grafana/pyroscope](https://github.com/grafana/pyroscope)** (Grafana Pyroscope)  
  Leading open-source continuous profiling database. Stores CPU, memory, and other profiles over time, supports many languages, and integrates tightly with Grafana. (Formerly Pyroscope + Phlare). AGPL-3.0. The most widely adopted open-source continuous profiler.

- **[parca-dev/parca](https://github.com/parca-dev/parca)** + **[parca-dev/parca-agent](https://github.com/parca-dev/parca-agent)**  
  Open-source continuous profiling system using eBPF. Agent collects stack traces with near-zero overhead (no code changes), server stores and queries profiles with Prometheus-style labels. Apache-2.0. Created and maintained by Polar Signals.

- **Intel Continuous Profiler / gProfiler** (originating from Granulate)  
  Open-source continuous profiler (Apache-2.0) that combines multiple sampling profilers into unified flame graphs. Supports Kubernetes-native filtering and multi-language profiling with low overhead. Evolved from gProfiler after Intel’s acquisition of Granulate.

### eBPF & System-Wide Profiling

- **OpenTelemetry eBPF Profiler**  
  Emerging open-source whole-system, cross-language profiler under the OpenTelemetry umbrella. Focuses on broad, low-overhead collection.

- **[coroot/coroot](https://github.com/coroot/coroot)**  
  Open-source observability platform that uses eBPF to collect metrics, logs, traces, *and* profiling data with automatic discovery.

- **Pixie** (and related eBPF observability projects)  
  Open-source Kubernetes-native observability that includes dynamic eBPF-based insights useful for performance analysis.

### Language-Specific & Sampling Profilers (often used continuously)

- **[benfred/py-spy](https://github.com/benfred/py-spy)**  
  Sampling profiler for Python. Extremely low overhead, safe for production, can attach to running processes without restart.

- **async-profiler** (Java)  
  Popular low-overhead sampling profiler for Java/JVM applications, frequently used in continuous or on-demand production profiling.

- **pyinstrument**, **scalene**, **memray**, **line_profiler**  
  High-quality open-source Python profilers (CPU, memory, line-level) that complement continuous system profilers.

### Supporting Ecosystem

- pprof (Go’s profiling format and tools) — widely used as the interchange format by many continuous profilers.
- Flame graph visualization libraries and Grafana panels that work with Pyroscope, Parca, and others.
- eBPF tooling (bpftrace, bcc, etc.) used as building blocks for custom continuous profilers.

> **Tip**:  
> - For a full open-source continuous profiling stack → **Grafana Pyroscope** (storage + UI) or **Parca** (eBPF-first, Prometheus-like).  
> - For Kubernetes / node-wide zero-instrumentation → **Parca Agent** or Intel Continuous Profiler.  
> - Combine with OpenTelemetry for unified traces + profiles.

## How to Contribute

Contributions are welcome and encouraged!

1. Fork the repository
2. Add a new tool under the appropriate section (keep SaaS and Open-Source strictly separate)
3. Use the same format: **Name** — short description + key features + license/link
4. Prefer actively maintained projects with clear documentation, low overhead, and production readiness
5. Submit a Pull Request

Please keep descriptions neutral and factual. Open-source and self-hostable projects are the primary focus of this list.

## Disclaimer

This is a community-curated list for informational and educational purposes only.  
Inclusion does not constitute an endorsement.  

Continuous profilers collect detailed runtime data. Always review privacy, security, sampling rates, storage costs, and operational overhead before enabling them in production. Open-source solutions give maximum control but require you to operate the storage, retention, and querying layers yourself.

Commercial platforms offer integrated support, longer retention, and advanced analytics; open-source stacks offer transparency, portability, and cost efficiency.

---

**Made with ❤️ for the open-source observability community**  
If this list helped you, please ⭐ the repo!
