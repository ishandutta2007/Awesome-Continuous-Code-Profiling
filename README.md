<p align="center">
  <img src="assets/banner.svg" alt="Awesome Continuous Code Profiling Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Focus-Continuous%20Profiling-orange?style=flat-square" alt="Focus: Continuous Profiling" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome Continuous Code Profiling 🌟

> **Top Continuous Code Profiling Tools (Open-Source & Enterprise SaaS)**  
> A curated, SEO-friendly directory of the best **continuous, always-on code profilers** for production environments — with a strong focus on **open-source, eBPF-powered, and self-hostable observability solutions**.  
> 🌟 **Star if you like it!** 🌟

Continuous code profiling (often called the **fourth pillar of observability** alongside logs, metrics, and traces) collects CPU, memory, heap, and I/O profiles from live production applications with near-zero overhead. It stores historical profiling data over time and lets engineering teams query interactive **flame graphs**, compare deployments, and pinpoint expensive lines of code.

This list prioritizes **open-source GitHub projects and self-hostable tools** while keeping **SaaS / hosted observability platforms** clearly separated.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The broader Application Performance Monitoring (APM) and observability market—within which continuous profiling is rapidly emerging as the "fourth pillar"—is a multi-billion-dollar global sector, with leading pure-play observability vendors generating $1.8B–$4.5B+ in annual revenue each.
- **Market Concentration:** The **broader APM/observability market is moderately concentrated and actively consolidating** around major full-stack platform giants (e.g., Datadog, Dynatrace, Cisco/AppDynamics/Splunk, New Relic, and Elastic). By contrast, **standalone continuous profiling remains moderately fragmented** across specialized open-source projects, eBPF agents, and language-specific profilers, though emerging standards like **OpenTelemetry Profiles** are driving interoperability and convergence.

---

## ☁️ SaaS / Hosted Platforms

These are popular commercial continuous profiling and APM platforms, sorted by company size (valuation / revenue, descending):

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon CodeGuru Profiler](https://aws.amazon.com/codeguru/)** | Cloud-native continuous profiler for JVM and Python applications on AWS. | ~$0.005 per sampling hour (beyond free tier) | Free for the first 36,000 sampling hours/month | Amazon / AWS (~$3T market cap; AWS ~$169B annualized revenue) |
| **[Google Cloud Profiler](https://cloud.google.com/profiler)** | Low-overhead continuous CPU and heap profiler for Go, Java, Node.js, and Python on GCP. | $0 (included with Google Cloud) | Free forever; subject to API quotas (deployments/day & update requests/min) | Google / Alphabet (~$2T+ market cap) |
| **[AppDynamics](https://www.appdynamics.com/)** | Enterprise APM with code-level diagnostics and profiling capabilities (Cisco / Splunk Observability). | $6/month per CPU core (Infrastructure); $33/month (Premium); $50/month (Enterprise) | 30-day free trial with restricted deep code-level diagnostics and retention | Cisco (acquired AppDynamics for $3.7B; Cisco ~$200B+ market cap) |
| **[Datadog Continuous Profiler](https://www.datadoghq.com/product/code-profiling/)** | Always-on production profiler tightly integrated with Datadog APM, metrics, and traces. | $19–$23/host/month (standalone); $40/host/month (APM Enterprise, billed annually) | 14-day full-platform free trial; permanent free tier covers up to 5 hosts (1-day metric retention, no APM/Profiler) | Datadog (~$59B EV / ~$4.5B FY26E revenue) |
| **[Dynatrace](https://www.dynatrace.com/)** | AI-powered observability with automatic continuous profiling and code-level insights. | $0.01 per memory-GiB-hour (~$58/month for an 8 GiB host) | 15-day full-platform free trial (no permanent free tier) | Dynatrace (~$14B market cap / ~$2.18B TTM revenue) |
| **[Grafana Cloud (Pyroscope)](https://grafana.com/products/cloud/)** | Managed offering of Grafana Pyroscope with seamless Grafana integration. | $19/month (Pro base) + ~$0.05/GB process, ~$0.40/GB write, ~$0.10/GB/mo retain | Free forever: 50 GB profile ingestion/month, 14-day retention | Grafana Labs (~$9B valuation / $600M+ ARR) |
| **[New Relic](https://newrelic.com/)** | Full-stack observability platform with continuous code-level profiling. | $10 for 1st Full Platform user ($99/user/mo additional, Standard) + $0.40/GB ingest | Free forever: 100 GB/month ingest (hard stop), 1 Full Platform user, unlimited Basic users, 8-day retention | New Relic (acquired for ~$6.5B) |
| **[Elastic Observability / Profiling](https://www.elastic.co/observability)** | Elastic’s eBPF-based Universal Profiling integrated with Elasticsearch and Kibana. | $99/month (Elastic Cloud Standard tier) | 14-day free trial with full Universal Profiling access | Elastic N.V. (~$1.87B TTM revenue) |
| **[Polar Signals Cloud](https://www.polarsignals.com/)** | Hosted eBPF-based continuous profiling service built by the creators of Parca. | $50 per 100 million samples/month | 14-day free trial of Pro tier with rate limits (no permanent free tier) | Dash0 (acquired Polar Signals; Dash0 valued at $1B) |
| **[JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html)** | Commercial Java profiler for production and development environments. | $549 one-time (Single Developer perpetual license); $2,199 (Floating license) | 10-day fully functional free trial (no feature restrictions) | ej-technologies GmbH (privately held, undisclosed revenue; 30,000+ customers) |

---

## 🛠️ Open-Source GitHub Projects

Open-source continuous profilers, eBPF agents, and flame graph tools that can be self-hosted—sorted by GitHub_Stars (descending):

- **[brendangregg/FlameGraph](https://github.com/brendangregg/FlameGraph)** [![GitHub Repo stars](https://img.shields.io/github/stars/brendangregg/FlameGraph?style=social&color=white)](https://github.com/brendangregg/FlameGraph/stargazers)  
  The canonical stack trace visualizer that converts profiled stack samples into interactive SVG flame graphs for CPU and memory analysis.

- **[benfred/py-spy](https://github.com/benfred/py-spy)** [![GitHub Repo stars](https://img.shields.io/github/stars/benfred/py-spy?style=social&color=white)](https://github.com/benfred/py-spy/stargazers)  
  Sampling profiler for Python written in Rust. Extremely low overhead, safe for production, and can attach to running processes without restarting.

- **[grafana/pyroscope](https://github.com/grafana/pyroscope)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers)  
  Leading open-source continuous profiling database (AGPL-3.0). Stores CPU, memory, and other profiles over time, supports many languages, and integrates tightly with Grafana.

- **[google/pprof](https://github.com/google/pprof)** [![GitHub Repo stars](https://img.shields.io/github/stars/google/pprof?style=social&color=white)](https://github.com/google/pprof/stargazers)  
  Go’s profiling format, visualization, and analysis toolset—widely adopted as the standard interchange format across continuous profilers.

- **[async-profiler/async-profiler](https://github.com/async-profiler/async-profiler)** [![GitHub Repo stars](https://img.shields.io/github/stars/async-profiler/async-profiler?style=social&color=white)](https://github.com/async-profiler/async-profiler/stargazers)  
  Low-overhead sampling CPU and heap profiler for Java/JVM applications that avoids the safepoint bias problem in production.

- **[parca-dev/parca](https://github.com/parca-dev/parca)** [![GitHub Repo stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers)  
  Open-source continuous profiling system using eBPF (Apache-2.0). Collects stack traces with near-zero overhead (no code changes) and stores/queries profiles with Prometheus-style labels.

- **[open-telemetry/opentelemetry-ebpf-profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-ebpf-profiler?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/stargazers)  
  OpenTelemetry’s whole-system, eBPF-based continuous profiler supporting native, JVM, Python, Go, and more without instrumentation.

- **[rbspy/rbspy](https://github.com/rbspy/rbspy)** [![GitHub Repo stars](https://img.shields.io/github/stars/rbspy/rbspy?style=social&color=white)](https://github.com/rbspy/rbspy/stargazers)  
  Low-overhead sampling profiler for Ruby written in Rust, designed to safely profile live Ruby processes in production.

- **[intel/gprofiler](https://github.com/intel/gprofiler)** [![GitHub Repo stars](https://img.shields.io/github/stars/intel/gprofiler?style=social&color=white)](https://github.com/intel/gprofiler/stargazers)  
  Intel Continuous Profiler / gProfiler (Apache-2.0): combines multiple sampling profilers into unified flame graphs with Kubernetes-native filtering.

> 💡 **Tip**:  
> - For a full open-source continuous profiling stack → **Grafana Pyroscope** (storage + UI) or **Parca** (eBPF-first, Prometheus-like).  
> - For Kubernetes / node-wide zero-instrumentation → **Parca**, **OpenTelemetry eBPF Profiler**, or **Intel gProfiler**.  
> - Combine with OpenTelemetry for unified traces + profiles.

---

## 🤝 How to Contribute

Contributions are welcome and encouraged!

1. Fork the repository
2. Add a new tool under the appropriate section (keep SaaS and Open-Source strictly separate)
3. Use the same format: **Name** — short description + key features + license/link
4. Prefer actively maintained projects with clear documentation, low overhead, and production readiness
5. Submit a Pull Request

Please keep descriptions neutral and factual. Open-source and self-hostable projects are the primary focus of this list.

---

## ⚠️ Disclaimer

This is a community-curated list for informational and educational purposes only.  
Inclusion does not constitute an endorsement.

Continuous profilers collect detailed runtime data. Always review privacy, security, sampling rates, storage costs, and operational overhead before enabling them in production. Open-source solutions give maximum control but require you to operate the storage, retention, and querying layers yourself.

Commercial platforms offer integrated support, longer retention, and advanced analytics; open-source stacks offer transparency, portability, and cost efficiency.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Continuous-Code-Profiling&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Continuous-Code-Profiling&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Continuous Code Profiling**! 🙌  
If you found this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new profilers or updates
- 📢 **Sharing** it with your engineering and observability community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

**Made with ❤️ for the open-source observability community**
