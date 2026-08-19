# Installation — Song Form Analyzer

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Processor** | Pentium II 400 MHz | 500 MHz+ |
| **Memory (RAM)** | 32 MB | 64 MB+ |
| **Operating System** | Windows 98/2000/ME/NT/XP/Vista | Windows 7/10/11, Linux, macOS |
| **Disk Space** | 100 MB | 200 MB+ |
| **Java Runtime** | Java 6 (JRE 1.6) | Java 8+ |

> **Cross-platform**: Runs on any OS with Java 6+. The `.exe` is Windows-only.

---

## Installation Methods

### Method 1: Pre-built JAR (Recommended, Cross-Platform)

1. **Install Java 6+**
   ```bash
   # Verify installation
   java -version
   # Should show 1.6.x or higher (e.g., 1.8.0, 11.0.x, 17.0.x)
   ```

2. **Download from Releases**
   - Go to [Releases](https://github.com/etemigarba/Song-Form-Analyzer/releases)
   - Download `SongFormAnalyzer-1.0.jar` and `liquidlnf.jar`

3. **Run**
   ```bash
   # Linux/macOS
   java -cp "liquidlnf.jar:SongFormAnalyzer-1.0.jar" com.audiophilia.sfa.SongFormAnalyzer
   
   # Windows CMD
   java -cp "liquidlnf.jar;SongFormAnalyzer-1.0.jar" com.audiophilia.sfa.SongFormAnalyzer
   
   # Windows PowerShell
   java -cp "liquidlnf.jar;SongFormAnalyzer-1.0.jar" com.audiophilia.sfa.SongFormAnalyzer
   ```

### Method 2: Windows Executable (Windows Only)

1. Download `SongFormAnalyzer.exe` from Releases
2. Double-click to run
3. No Java installation required (bundled via launch4j)

### Method 3: Build from Source

#### Prerequisites
- Git
- Java 8+ (for Gradle)
- Gradle 7+ (or use included wrapper)

#### Steps
```bash
# Clone repository
git clone https://github.com/etemigarba/Song-Form-Analyzer.git
cd Song-Form-Analyzer

# Option A: Gradle (recommended)
./gradlew run          # Build and run
./gradlew build        # Build JAR only

# Option B: Build scripts
./scripts/build.sh run    # Linux/macOS
scripts\build.bat run     # Windows

# Option C: Manual compilation
javac -cp lib/liquidlnf.jar -d build/classes src/main/java/com/audiophilia/sfa/SongFormAnalyzer.java
java -cp lib/liquidlnf.jar:build/classes com.audiophilia.sfa.SongFormAnalyzer
```

### Method 4: IDE Development

#### IntelliJ IDEA
1. File → Open → Select project folder
2. Import as Gradle project
3. Ensure `lib/liquidlnf.jar` is in module dependencies
4. Run `com.audiophilia.sfa.SongFormAnalyzer` main class

#### Eclipse
1. File → Import → Existing Gradle Project
2. Add `lib/liquidlnf.jar` to Java Build Path
3. Run `SongFormAnalyzer.java` as Java Application

#### VS Code
1. Install "Extension Pack for Java"
2. Open folder
3. Run `./gradlew run` from terminal

---

## Acquiring Liquid Look & Feel

The application uses **Liquid Look & Feel** for its distinctive UI. The JAR (`liquidlnf.jar`) must be present.

### Option A: From Repository (if included)
```bash
# Check if present
ls lib/liquidlnf.jar
```

### Option B: Download from Source
1. Visit: https://github.com/kirillcool/liquidlnf
2. Download latest `liquidlnf.jar`
3. Place in `lib/` folder

### Option C: Build from Source
```bash
git clone https://github.com/kirillcool/liquidlnf.git
cd liquidlnf
# Follow their build instructions
cp liquidlnf.jar /path/to/Song-Form-Analyzer/lib/
```

### Fallback: System Look & Feel
If Liquid L&F is missing, the app falls back to system default (with console warning). Functionality remains intact.

---

## Verification

After installation, verify:
1. Application window opens titled "Song Form Analyzer 1.0"
2. Meter dropdown shows: 2:2, 2:4, 3:4, 4:2, 4:4, 6:8, 9:8, 12:8
3. Tempo spinner defaults to 100
4. "Add" button creates new table row
5. Help button opens help viewer

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `ClassNotFoundException: com.birosoft.liquid.LiquidLookAndFeel` | Place `liquidlnf.jar` in `lib/` or add to classpath |
| `UnsupportedClassVersionError` | Use Java 6+ (class files target 1.6) |
| UI looks wrong / missing theme | Install Liquid L&F or accept system default |
| Help doesn't open | Ensure `help.htm` and `help_files/` are in working directory |
| Can't save `.sfa` | Check write permissions in target folder |

---

## Uninstallation

Simply delete the application folder/JAR/executable. No system-wide installation occurs.

---

*See also: [Usage](Usage), [FAQ](FAQ)*