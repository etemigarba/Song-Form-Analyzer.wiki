# Song Form Analyzer Wiki

Welcome to the **Song Form Analyzer** wiki! This legacy Java Swing application helps music producers analyze song structure, calculate bar lengths, and plan arrangements.

---

## 📖 Quick Links

| Topic | Description |
|-------|-------------|
| [Installation](Installation) | System requirements, download, and setup |
| [Usage](Usage) | Step-by-step guide to analyzing song forms |
| [File Format](File-Format) | Technical specification of `.sfa` files |
| [FAQ](FAQ) | Common questions and troubleshooting |
| [Developer Guide](../docs/developer-guide.md) | Architecture, algorithms, extension points |

---

## 🎵 What is Song Form Analyzer?

Song Form Analyzer v1.0 (2007) calculates:
- **Bar length** from time signature + tempo
- **Section durations** from bar counts
- **Total song length** in minutes:seconds
- **Industry-standard** arrangement planning

Built for music producers, composers, and arrangers working in Hip-Hop, Reggae, R&B, Afrobeat, and more.

---

## 🚀 Quick Start

```bash
# Clone and run (requires Java 6+, Gradle)
git clone https://github.com/etemigarba/Song-Form-Analyzer.git
cd Song-Form-Analyzer
./gradlew run
```

Or download the JAR from [Releases](https://github.com/etemigarba/Song-Form-Analyzer/releases).

---

## ⚠️ Important Notice

**This is proprietary software** copyrighted by **E. J. Garba / Audiophilia Records (2005–2007)**.

| Action | Permission Required? |
|--------|:-------------------:|
| Use for evaluation | No |
| Modify source code | **Yes** |
| Create derivatives | **Yes** |
| Commercial use | **Yes** |
| Distribute | **Yes** |

See [LICENSE](../LICENSE) and [Contributing](../CONTRIBUTING.md) for details.

---

## 📁 Repository Structure

```
Song-Form-Analyzer/
├── src/main/java/com/audiophilia/sfa/   # Source code
├── examples/                            # 7 genre presets (.sfa)
├── assets/                              # Logos, icons
├── docs/                                # User & developer guides
├── scripts/                             # Build scripts (sh/bat)
├── build.gradle                         # Gradle build
└── .github/                             # CI, templates
```

---

## 🎼 Included Presets

| File | Genre | Bars | Structure |
|------|-------|------|-----------|
| `HIP-HOP 1.sfa` | Hip-Hop | ~32 | Intro-Verse-Chorus |
| `HIP-HOP 2.sfa` | Hip-Hop | ~48 | Extended w/ Bridge |
| `HIP-HOP 3.sfa` | Hip-Hop | ~24 | Minimal loop |
| `REGGAE 1.sfa` | Reggae | ~40 | One-drop |
| `REGGAE 2.sfa` | Reggae | ~56 | Roots + Dub |
| `RnB 1.sfa` | R&B | ~44 | Contemporary |
| `AFRO RHYTHMS.sfa` | Afrobeat | ~64 | Polyrhythmic |

---

## 🔧 Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Java 6+ |
| UI | Swing + Liquid Look & Feel |
| Persistence | GZIP + Java Serialization |
| Build | Gradle (modern) / Manual (legacy) |
| License | Proprietary |

---

## 📚 Documentation

- [User Guide](../docs/user-guide.md) — Complete usage instructions
- [Developer Guide](../docs/developer-guide.md) — Architecture, algorithms, APIs
- [License Summary](../docs/license.md) — Key terms and permissions
- [Changelog](../CHANGELOG.md) — Version history

---

## 🤝 Community

- **Issues**: [GitHub Issues](https://github.com/etemigarba/Song-Form-Analyzer/issues) (permission required for fixes)
- **Discussions**: [GitHub Discussions](https://github.com/etemigarba/Song-Form-Analyzer/discussions)
- **Contact**: Etemi Joshua Garba / Audiophilia Records

---

## 📄 License

Proprietary — © 2005–2007 E. J. Garba / Audiophilia Records. All rights reserved.

See [LICENSE](../LICENSE) for full terms.

---

*Last updated: 2026-08-19*