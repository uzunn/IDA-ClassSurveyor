<h1 align="center">
  <picture>
    <source media="(max-width: 620px)" srcset="docs/images/classsurveyor-compact.svg">
    <img src="docs/images/classsurveyor.svg" width="100%" alt="IDA ClassSurveyor — C++ inheritance, virtual methods and object layouts">
  </picture>
</h1>

<p align="center">
  <a href="#installation"><strong>Install</strong></a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#graph-view"><strong>Graph View</strong></a> &nbsp;·&nbsp;
  <a href="#supported-platforms-and-formats">Compatibility</a> &nbsp;·&nbsp;
  <a href="#search-filters">Search</a> &nbsp;·&nbsp;
  <a href="#c-header-export">Export</a> &nbsp;·&nbsp;
  <a href="#keyboard-shortcuts">Shortcuts</a>
</p>

**[IDA ClassSurveyor](ClassSurveyor.py)** is a single-file IDAPython plugin for exploring C++ classes in IDA Pro. Trace a virtual method to its base implementation or jump from a field offset to the instruction that writes it.

## Features

- **Class discovery** — Recover classes from MSVC and Itanium C++ RTTI, VTables and DWARF.
- **Inheritance graphs** — Trace multiple and virtual inheritance paths and find common bases.
- **Method analysis** — Inspect virtual slots, possible overrides and constructor or destructor candidates.
- **Object layouts** — Check fields against IDA Local Types and export C++17 headers with offsets and padding.

Right-click a recognized method in IDA’s disassembly or pseudocode and choose **IDA ClassSurveyor → Show class in graph**.

## Requirements

| Component | Requirement |
| --- | --- |
| IDA Pro (GUI) | **7.7+** (including **9.5**) |
| Python and Qt | IDAPython with Python 3 and IDA’s bundled PyQt5 or PySide6 with Shiboken6 |
| Host | Tested on Windows x64. Linux and macOS hosts remain unverified. |

## Installation

1. Open [**ClassSurveyor.py**](ClassSurveyor.py) and click **Download raw file**.
2. Copy the file into the `plugins` folder in your IDA user directory. Create the folder if needed. Replace older copies when upgrading.
3. Restart IDA, open a database and press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>G</kbd> or choose **Edit → Plugins → IDA ClassSurveyor**.

**Table View** opens after auto-analysis. No build step or extra packages are required.

<details>
<summary><strong>Find your plugins folder</strong></summary>

Run this in the IDAPython console.

```python
import os
import ida_diskio

print(os.path.join(ida_diskio.get_user_idadir(), "plugins"))
```

</details>

> [!IMPORTANT]
> **Create VTables** [modifies the database](#database-changes) for **all eligible VTables**, including filtered-out rows. Browsing and export work without it.

## Screenshots

[Table View](#table-view) · [Methods](#methods) · [Class Layout](#class-layout) · [Graph View](#graph-view) · [Type Review](#type-review)

Under **Options → Theme**, choose **Follow IDA**, **Light** or **Dark**.

### Table View

`ui::Button` appears twice because it has two VTables. **Offset** and **Hierarchy Order** distinguish the base subobjects.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/table-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/table-light.png">
  <img src="docs/images/table-dark.png" width="100%" alt="Table View lists two VTables for ui::Button, with offsets 0x0 and 0x18 and the same class size of 0x30.">
</picture>

Double-click a VTable to open it in IDA. Click a heading to sort or **Columns** to hide and restore columns.

### Methods

Right-click a row and choose **View methods**. The selected `draw` slot points to a different address than its base implementation, suggesting an override.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/methods-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/methods-light.png">
  <img src="docs/images/methods-dark.png" width="100%" alt="Methods highlights slot 1, where ui::Button::draw points to a different target from the base method.">
</picture>

Right-click a slot for **Show method hierarchy**. Under **All ctors / dtors**, select a candidate and click **View evidence**.

### Class Layout

The screenshot filters on `DWARF`. Try `@0x24 access:write` to find fields covering byte `0x24` with observed writes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/layout-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/layout-light.png">
  <img src="docs/images/layout-dark.png" width="100%" alt="Class Layout shows the four-byte clicks field at offset 0x24 and four instructions that access it.">
</picture>

Select a field to list its accesses. Double-click a method name to open the function or another cell in that row to jump to the instruction. **Show inherited fields** includes base members with known offsets.

### Graph View

Right-click a class and choose **View in graph**. Click a card to explore descendants or a linked base to move up.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/graph-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/graph-light.png">
  <img src="docs/images/graph-dark.png" width="100%" alt="Graph View highlights ui::Widget in gold. Its three direct subclasses are ui::Button, ui::Image and ui::Panel.">
</picture>

<p align="center">
  <a href="docs/images/graph-dark.png">Full size · Dark</a> &nbsp;·&nbsp;
  <a href="docs/images/graph-light.png">Full size · Light</a>
</p>

- Navigate with **+**, **−**, **Fit**, the depth control and **Graph → Minimap**.
- Choose **Pin class**, select another class, then choose **Graph → Highlight path to pin** or **Find common base**.
- **Graph → Large database mode** starts one level deep and loads virtual slots on demand.
- Right-click a card to add a favorite, edit notes or change its border color.
- **Save PNG** and **Graph → Save SVG** use the selected class name as the default filename.

### Type Review

In Table View, select a C++ class and click **Type Review** to compare sizes, bases and fields with IDA Local Types.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/review-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/images/review-light.png">
  <img src="docs/images/review-dark.png" width="100%" alt="Type Review compares ui::Window with IDA Local Types and shows fields inherited from Panel and Widget.">
</picture>

Double-click a matched base to inspect it or a field with a known scan offset to open Class Layout. **Refresh** reloads Local Types. **Copy report** copies visible rows as tab-separated text.

<details>
<summary><strong>Comparison results</strong></summary>

| Result | Meaning |
| --- | --- |
| Consistent | Comparable direct layout details agree. |
| Differences | Sizes, direct bases or fields differ. Use **Differences only** to narrow the list. |
| Scan only / IDA only | One source supplied the definition. |
| Name only | The name matches but layout evidence is insufficient. |
| Ambiguous | Multiple definitions could match. |

Inherited fields and type spellings provide context only.

</details>

## Evidence and confidence

`≥` marks a lower bound on size. Hover over a **Score** value in Table View to see how the evidence contributes to the 0–100 score. A high score cannot guarantee an inferred field type or method signature.

Under **Options**, inspect **Class evidence**, review **Possible duplicates** or **Compare scans** after a rescan of the same database.

## Supported platforms and formats

Coverage depends on the compiler and available metadata.

| Binary target | Coverage |
| --- | --- |
| Windows | x86 and x64 PE, MSVC RTTI, mapped Itanium symbols from MinGW |
| Linux | ELF32/64, Itanium RTTI, VTables, selected relocations, DWARF 2–5 |
| Android | AArch64 ELF libraries, DEX and Android packages |
| macOS | Intel and Apple Silicon Mach-O, Objective-C metadata and selected Swift records |
| BSD | FreeBSD and OpenBSD x86-64, NetBSD AArch64 ELF libraries in the read-only browser |

### Dalvik (Android)

ClassSurveyor reads DEX metadata directly. **Options → Browse IDA metadata → Hex-Rays classes** requires a compatible decompiler to inspect the live class model. Right-click for **Hex-Rays class outline** or **Hex-Rays method body** where available.

### Read-only metadata browser

**Options → Browse IDA metadata** reads Local Types, including imported PDB types, and selected Delphi, Qt and Rust metadata.

**Options → Open metadata file** reads external files without jumping to addresses or editing the active database.

| Format | Supported inputs |
| --- | --- |
| ELF | Linked executables and shared libraries. Load relocatable objects directly in IDA. |
| Mach-O | Little-endian 64-bit files and matching slices of Universal binaries |
| JVM | CLASS, JAR, WAR, EAR, JMOD |
| Android | Little-endian DEX 035 and 037–040, APK, AAR, AAB, APKS, XAPK and supported DEX embedded in OAT, ODEX or VDEX |
| .NET and Windows | Managed DLL and EXE files, WinMD, `.netmodule` |
| Other | WebAssembly with C++ DWARF, Qt moc JSON and ZIP archives containing supported bytecode |

The browser accepts standalone files up to 128 MiB. Nested archives share a 128 MiB read budget. Compact DEX and encrypted entries are unsupported.

## Search filters

Table View, Methods and Graph View share one query. Class Layout filters fields separately. Combine filters with spaces. **Regex** switches class search to regular expressions.

| Query | Matches |
| --- | --- |
| `namespace:ui base:Widget` | Namespace containing `ui`, direct base containing `Widget` |
| `is:multiple vft:>1` | Multiple direct bases and multiple VTables |
| `size:>=0x30 methods:>5` | Verified size of at least 48 bytes and over five method entries |
| `source:DWARF score:>=75` | DWARF evidence and a score of at least 75 |
| `has:override` | Possible virtual overrides |
| `has:ctor` / `has:dtor` | Known or suspected constructors / destructors |
| `has:unresolved` | Unresolved constructor or destructor candidates |
| `slot:1` | Second virtual slot in Methods, used on its own |
| `is:inherited access:write` | Inherited fields with observed writes in Class Layout |
| `is:gap` / `is:conflict` | Unmapped ranges / conflicting evidence in Class Layout |

**Global search** includes methods, fields, notes and VTable references. `index:term` also checks IDA’s index when available.

## C++ header export

Right-click a C++ class for **Preview C++ header**, **Export C++ Header** or **Copy C++ outline**. To export by namespace, filter the class list and choose **Options → Export filtered headers**.

Headers can include inferred overrides and a separate `RecoveredLayout` for ambiguous base storage. Define `CLASSSURVEYOR_VERIFY_LAYOUT` before including the header to enable generated `static_assert` checks for pointer size, known offsets and object size.

## Database changes

**Go to VTable** opens the selected table. **Create VTables** can define data and functions, apply offsets and add names or comments. Back up the database first.

- **Options → Method analysis → Preview method edits** reports estimated counts of renames, folder moves and library flag changes.
- Check **VTables processed**, **Skipped** and **Additional processing** in the Output window.
- **Options → Undo last VTable operation** requires IDA undo support and the plugin’s checkpoint as the latest entry.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+Alt+G` | Open ClassSurveyor |
| `Alt+1` to `Alt+4` | Table View, Methods, Class Layout, Graph View |
| `Ctrl+F` | Focus search |
| `F3` / `Shift+F3` | Next / previous visible graph match |
| `Alt+Left` / `Alt+Right` | Back / forward in graph history |
| `Alt+B` | Open the base method when available |
| `F2` | Name a field locally for Class Layout and header export |
| `Enter` | Open the selected method or access site |
| `Esc` | Close Type Review |

## Limitations

- On x86/x64 PE files without usable RTTI, ClassSurveyor may show read-only VTable candidates. Treat inferred constructors, destructors and overrides as leads.
- Field analysis follows fixed `this` offsets for up to 40 instructions from each eligible virtual method’s entry. Branches, optimization and dynamic indexing can hide accesses. Supported targets include x86/x64, ARM/Thumb, AArch64, RISC-V, MIPS and PowerPC (except big-endian PPC64).
- Reconstructed headers cannot guarantee ABI compatibility. Review inferred types, offsets and padding before use.

## Troubleshooting

- **Plugin missing** — Check the [plugins folder](#installation), file extension and IDA Output window for Python or Qt errors.
- **No classes** — If prompted, choose **Local Types / imported PDB** or open a metadata file.
- **Incomplete results** — Check **Options → Analysis diagnostics**. **Options → Rescan** bypasses the cache. **Reuse scan results** and **Remember scans on disk** control caching.

## License

[MIT License](LICENSE) · [@uzunn](https://github.com/uzunn)
