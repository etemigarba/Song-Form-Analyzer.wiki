# FAQ — Song Form Analyzer

## General Questions

### What is Song Form Analyzer?
A Java Swing desktop application (v1.0, 2007) that helps music producers calculate song structure timing based on time signature, tempo, and section bar counts.

### Who created it?
**Etemi Joshua Garba (E. J. Garba)** of **Audiophilia Records** — copyright 2005–2007.

### Is it open source?
**No.** It's **proprietary software**. The GitHub repository exists for historical preservation and educational reference. Modification, distribution, or commercial use requires **explicit written permission** from the copyright holder.

### What platforms does it run on?
Any OS with **Java 6+**: Windows, Linux, macOS. A Windows `.exe` is also available (launch4j).

---

## Installation & Setup

### Do I need to install Java?
**Yes** for the JAR version. Java 6 or higher (tested through Java 21). The Windows `.exe` bundles a JRE.

### Where do I get Liquid Look & Feel?
Download `liquidlnf.jar` from https://github.com/kirillcool/liquidlnf and place in `lib/` folder. The app works without it (falls back to system theme).

### How do I run it?
```bash
# JAR (cross-platform)
java -cp "lib/liquidlnf.jar:SongFormAnalyzer-1.0.jar" com.audiophilia.sfa.SongFormAnalyzer

# Windows EXE
SongFormAnalyzer.exe

# Gradle (from source)
./gradlew run
```

### Why does the UI look different on my system?
The app uses **Liquid Look & Feel** for a consistent dark theme. Without `liquidlnf.jar`, it uses your system default (Metal, GTK, Aqua, Windows).

---

## Usage

### What time signatures are supported?
2/2, 2/4, 3/4, 4/2, **4/4**, 6/8, 9/8, 12/8 — selected via dropdown.

### How is bar length calculated?
```
Bar Length (seconds) = (Beats per Measure) × (60 / Tempo BPM)
```
Example: 4/4 at 120 BPM → 4 × (60/120) = **2.0 seconds per bar**

### Why "Input WHOLE numbers only!" error?
The **Number of Bars** column only accepts **integers** (4, 8, 16, 32). Decimals or text trigger this error and reset to 0.

### Can I reorder sections after adding them?
Yes — select a row and use **Move Up** / **Move Down** buttons.

### How do I delete a section?
Select the row → click **Delete** → confirm in dialog.

### What do the summary fields mean?
| Field | Meaning |
|-------|---------|
| **Total Bars** | Sum of all section bar counts |
| **Bar Length** | Duration of one measure (seconds) |
| **Total Time** | Full song duration (min:sec) |

### Can I edit the calculated fields?
No — **Total Bars**, **Bar Length**, and **Total Time** are read-only and auto-update.

---

## File Management

### What is the `.sfa` format?
GZIP-compressed Java Object Serialization containing all project data.

### Where are files saved by default?
The `library/` folder in the application directory.

### Can I open `.sfa` files from older versions?
Yes — format hasn't changed since v1.0 (2007).

### Can I export to other formats (MIDI, XML, CSV)?
**Not in v1.0.** This is a documented [limitation](../docs/developer-guide.md#known-limitations). Future versions (with permission) may add export.

### Is it safe to load `.sfa` files from others?
⚠️ **Only load from trusted sources.** Java deserialization can execute arbitrary code. See [File Format](File-Format#security-considerations).

---

## Troubleshooting

### Application won't start — "ClassNotFoundException: LiquidLookAndFeel"
Place `liquidlnf.jar` in `lib/` folder or add to classpath.

### "UnsupportedClassVersionError"
Your Java version is older than the class file target (1.6). Use Java 6+.

### Help button doesn't work
Ensure `help.htm` and `help_files/` folder are in the working directory (same folder as JAR/EXE).

### Calculations seem wrong
1. Verify **Meter** matches your time signature (numerator = beats per measure)
2. Verify **Tempo** (BPM) is correct
3. Check bar counts are integers > 0

### UI freezes or is unresponsive
- Large tables? The app is single-threaded Swing
- Try smaller projects or wait for calculation
- No background threading in v1.0

### Can't save / "Error - 241" dialog
- Check disk space and write permissions
- Ensure filename ends with `.sfa`
- Try saving to `library/` folder

---

## Development

### Can I contribute code?
**Only with explicit written permission** from E. J. Garba. See [CONTRIBUTING.md](../CONTRIBUTING.md).

### What's the architecture?
Single-class monolith (~750 lines): `SongFormAnalyzer.java` extends `JFrame`, implements `ActionListener`, `ChangeListener`. Inner classes for file filter, table listener, help viewer.

### How do I build from source?
```bash
./gradlew build    # Creates JAR in build/libs/
./gradlew run      # Runs application
```

### Are there unit tests?
**Not in v1.0.** Adding tests is a planned [modernization step](../docs/developer-guide.md#modernization-roadmap) (requires permission).

### Can I add new time signatures?
Yes — edit `meterComboBox.addItem()` calls in constructor. `getMeter()` parses dynamically.

### What's the license for the Liquid Look & Feel?
BSD-style (separate from Song Form Analyzer's proprietary license).

---

## License & Legal

### Can I use this in my commercial product?
**No — not without explicit permission.** Contact Etemi Joshua Garba / Audiophilia Records.

### Can I fork and modify for personal use?
The license restricts **derivative works**. Personal study is OK; modification requires permission.

### What does "Explicit permission required" mean?
You must contact the copyright holder and receive **written authorization** before:
- Modifying source code
- Creating derivative works
- Distributing modified versions
- Commercial use
- Removing copyright notices

### Where is the full license?
- [LICENSE](../LICENSE) — Markdown version
- `LICENSE.rtf` — Original document
- [License Summary](../docs/license.md) — Key terms

---

## Future & Roadmap

### Will there be updates?
Only with copyright holder permission. See [Modernization Roadmap](../docs/developer-guide.md#modernization-roadmap).

### Planned improvements (with permission)
- Java 17+ migration
- JSON file format (replace serialization)
- Unit tests
- MIDI/MusicXML export
- JavaFX or web UI
- Plugin architecture

### How can I stay updated?
Watch the [GitHub repository](https://github.com/etemigarba/Song-Form-Analyzer) for any future releases.

---

## Still Have Questions?

- **Technical issues**: [GitHub Issues](https://github.com/etemigarba/Song-Form-Analyzer/issues) (permission required for fixes)
- **General discussion**: [GitHub Discussions](https://github.com/etemigarba/Song-Form-Analyzer/discussions)
- **Permission requests**: Contact Etemi Joshua Garba / Audiophilia Records
- **Documentation**: [User Guide](../docs/user-guide.md), [Developer Guide](../docs/developer-guide.md)

---

*FAQ for Song Form Analyzer v1.0 — © 2005–2007 E. J. Garba / Audiophilia Records*