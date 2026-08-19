# File Format — Song Form Analyzer (`.sfa`)

## Overview

The `.sfa` (Song Form Analyzer) file format stores complete song form projects including metadata, structure, and calculated values.

**Format**: GZIP-compressed Java Object Serialization  
**Extension**: `.sfa`  
**MIME Type**: `application/x-sfa` (unofficial)

---

## Serialization Pipeline

```
Java Object (Vector)
    │
    ▼
ObjectOutputStream
    │
    ▼
GZIPOutputStream (BEST_COMPRESSION)
    │
    ▼
BufferedOutputStream (256 KB buffer)
    │
    ▼
FileOutputStream → .sfa file
```

**Deserialization** reverses this pipeline.

---

## Object Structure

The root object is a `java.util.Vector` with exactly 7 elements:

| Index | Type | Description | Example |
|-------|------|-------------|---------|
| 0 | `String` | Song title | `"My Track"` |
| 1 | `String` | Meter (time signature) | `"4:4"` |
| 2 | `Double` | Tempo (BPM) | `120.0` |
| 3 | `Vector<Vector>` | Table data (song parts) | See [Table Data](#table-data) |
| 4 | `String` | Total bars (calculated) | `"72"` |
| 5 | `String` | Bar length (formatted) | `"2.00 sec(s)"` |
| 6 | `String` | Total time (formatted) | `"2: 24 min(s)"` |

---

## Table Data (Index 3)

A `Vector` of rows, each row is a `Vector` of 3 elements:

| Column | Type | Editable | Description |
|--------|------|:--------:|-------------|
| 0 | `String` | ✅ | Section name (e.g., `"VERSE"`) |
| 1 | `String` | ✅ | Number of bars (e.g., `"16"`) |
| 2 | `String` | ❌ | Part length formatted (e.g., `"32.00 sec(s)"`) |

### Example Table Data
```java
Vector<Vector> tableData = [
    ["INTRO",  "4",  "8.00 sec(s)"],
    ["VERSE",  "16", "32.00 sec(s)"],
    ["CHORUS", "8",  "16.00 sec(s)"],
    ["VERSE",  "16", "32.00 sec(s)"],
    ["CHORUS", "8",  "16.00 sec(s)"],
    ["BRIDGE", "8",  "16.00 sec(s)"],
    ["CHORUS", "8",  "16.00 sec(s)"],
    ["OUTRO",  "4",  "8.00 sec(s)"]
]
```

---

## Complete Example

### Java Representation
```java
Vector root = new Vector();
root.add("Summer Vibes");           // [0] title
root.add("4:4");                    // [1] meter
root.add(95.0);                     // [2] tempo

Vector table = new Vector();
table.add(new Vector(Arrays.asList("INTRO", "4", "10.11 sec(s)")));
table.add(new Vector(Arrays.asList("VERSE", "16", "40.42 sec(s)")));
// ... more rows
root.add(table);                    // [3] table data

root.add("72");                     // [4] total bars
root.add("2.53 sec(s)");            // [5] bar length
root.add("3: 02 min(s)");           // [6] total time
```

### Serialized Bytes (Conceptual)
```
.sfa file = GZIP(ObjectOutputStream(Vector))
```

---

## Calculations (for Reference)

### Bar Length
```java
double beatsPerMeasure = parseMeterNumerator(meter);  // "4:4" → 4
double tempoBPM = tempo;                              // 95.0
double barLengthSec = beatsPerMeasure * (60.0 / tempoBPM);
// 4 * (60/95) = 2.5263... sec
```

### Part Length
```java
double bars = Integer.parseInt(numBarsStr);  // "16" → 16
double partLength = barLengthSec * bars;     // 2.5263 * 16 = 40.42 sec
```

### Formatting
```java
DecimalFormat df = new DecimalFormat("#.00");
String formatted = df.format(value);  // "40.42"

String timeFormatter(double sec) {
    if (sec < 60) return sec + " sec(s)";
    int min = (int)sec / 60;
    int s = (int)sec % 60;
    return min + ": " + s + " min(s)";  // Note: space after colon
}
```

---

## Reading `.sfa` Files (External Tools)

### Python (with `javaobj-py3`)
```python
import gzip
import javaobj

with gzip.open('song.sfa', 'rb') as f:
    data = javaobj.loads(f.read())

title = data[0]
meter = data[1]
tempo = data[2]
table = data[3]  # list of lists
total_bars = data[4]
bar_length = data[5]
total_time = data[6]

print(f"{title} | {meter} | {tempo} BPM")
for row in table:
    print(f"  {row[0]}: {row[1]} bars = {row[2]}")
```

### Java (Direct)
```java
try (GZIPInputStream gis = new GZIPInputStream(new FileInputStream("song.sfa"));
     ObjectInputStream ois = new ObjectInputStream(gis)) {
    Vector data = (Vector) ois.readObject();
    // Access data[0] through data[6]
}
```

---

## Version Compatibility

| App Version | Format Version | Notes |
|-------------|:--------------:|-------|
| 1.0 (2007) | 1.0 | Original format |
| 1.0.1 (2010) | 1.0 | No format change |
| Current | 1.0 | Backward compatible |

**No version field** in format — compatibility by convention.

---

## Security Considerations

⚠️ **Critical**: Java deserialization can execute arbitrary code.

### Risks
- Malicious `.sfa` files can run system commands
- `ObjectInputStream` has no built-in validation
- GZIP compression doesn't prevent exploitation

### Mitigations
1. **Only load `.sfa` from trusted sources**
2. **Never load user-uploaded `.sfa` files in server contexts**
3. Consider migration to JSON for new implementations

### Safe Loading Pattern (Java 9+)
```java
// Use ObjectInputFilter to restrict classes
ObjectInputFilter filter = info -> {
    Class<?> clazz = info.serialClass();
    if (clazz == null) return ObjectInputFilter.Status.UNDECIDED;
    String name = clazz.getName();
    // Allow only expected classes
    if (name.startsWith("java.util.") || name.startsWith("java.lang.")) {
        return ObjectInputFilter.Status.ALLOWED;
    }
    return ObjectInputFilter.Status.REJECTED;
};

ObjectInputStream ois = new ObjectInputStream(gis);
ois.setObjectInputFilter(filter);
Vector data = (Vector) ois.readObject();
```

---

## Migration Path (Future)

### Recommended: JSON Format
```json
{
  "version": "2.0",
  "title": "Summer Vibes",
  "meter": "4:4",
  "tempo": 95.0,
  "parts": [
    {"name": "INTRO", "bars": 4},
    {"name": "VERSE", "bars": 16}
  ],
  "calculated": {
    "totalBars": 72,
    "barLengthSec": 2.5263,
    "totalTimeSec": 181.89
  }
}
```

### Benefits
- Human-readable
- Language-agnostic
- No deserialization vulnerabilities
- Versionable
- Diff-friendly

---

## File Validation Checklist

When implementing a parser:
- [ ] Root is `Vector` with 7 elements
- [ ] Index 0: `String` (title)
- [ ] Index 1: `String` matching meter pattern `\d+:\d+`
- [ ] Index 2: `Double` or `Number` (tempo > 0)
- [ ] Index 3: `Vector` of `Vector` (each 3 elements)
- [ ] Index 4: `String` (total bars, numeric)
- [ ] Index 5: `String` (bar length, formatted)
- [ ] Index 6: `String` (total time, formatted)
- [ ] All table rows: `[String, String(numeric), String]`

---

*See also: [Usage](Usage), [Developer Guide](../docs/developer-guide.md#file-format-specification)*