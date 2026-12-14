# Invesdwin GmbH — Open Source (`invesdwin-oss`)

**Invesdwin GmbH** develops and operates proprietary quantitative trading systems, high-throughput backtesting engines, and low-latency Java infrastructure. Alongside our closed-source trading platform, we maintain a modular suite of **LGPL-3.0** open-source Java libraries and frameworks.

- **Development Hub:** [invesdwin.de](https://invesdwin.de/)
- **Framework Docs (`invesdwin-NoWicket`):** [invesdwin.de/nowicket](https://invesdwin.de/nowicket/)
- **Public Maven Repository (`kkRepo`):** [kkrepo.invesdwin.de](https://kkrepo.invesdwin.de/browse/#browse/browse:invesdwin-oss?path=de%2Finvesdwin)
- **Founder & Profile:** [edwinstang.de](https://edwinstang.de/)

---

## Key Entry-Point Repositories

- [`invesdwin-oss`](https://github.com/invesdwin/invesdwin-oss) — Umbrella aggregator repository to build the entire open-source suite
- [`invesdwin-bom`](https://github.com/invesdwin/invesdwin-bom) — Central Maven Bill of Materials (BOM) for aligned dependency versions
- [`invesdwin-instrument`](https://github.com/invesdwin/invesdwin-instrument) — Dynamic JVM instrumentation & Java agent utilities
- [`invesdwin-context-persistence`](https://github.com/invesdwin/invesdwin-context-persistence) — Modular JPA/Hibernate persistence & database tooling
- [`invesdwin-nowicket`](https://github.com/invesdwin/invesdwin-nowicket) — Wicket Naked Objects web framework
- [`invesdwin-util`](https://github.com/invesdwin/invesdwin-util) — Foundational high-performance Java utilities ([good first issues](https://github.com/invesdwin/invesdwin-util/contribute))

---

## Maven / Gradle Quick Start

### Maven (`pom.xml`)

```xml
<repositories>
  <repository>
    <id>invesdwin-oss-remote</id>
    <url>https://kkrepo.invesdwin.de/repository/invesdwin-oss-remote/</url>
  </repository>
</repositories>
```

### Gradle (`build.gradle.kts`)

```kotlin
repositories {
    mavenCentral()
    maven {
        url = uri("https://kkrepo.invesdwin.de/repository/invesdwin-oss-remote/")
    }
}
```
