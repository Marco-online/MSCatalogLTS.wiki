---
**MSCatalogLTS** is a long-term support PowerShell module for searching and downloading updates from the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/).

It is **cross-platform** and runs on both **Desktop** and **Core** versions of PowerShell.

[![psgallery](https://img.shields.io/powershellgallery/v/mscataloglts?style=flat-square&logo=powershell)](https://www.powershellgallery.com/packages/MSCatalogLTS)

---

## 📦 Installation

Install the module from PowerShell Gallery:

```powershell
Install-Module -Name MSCatalogLTS
```

Update to the latest version:

```powershell
Update-Module -Name MSCatalogLTS
```

---

## 🔍 Get-MSCatalogUpdate

Retrieve updates from the Microsoft Update Catalog with powerful filtering and search capabilities.

### 🚀 Quick Start

```powershell
# Simple search (returns 25 most recent updates)
Get-MSCatalogUpdate -Search "Windows 11 24H2"

# Get all available results (up to 1000)
Get-MSCatalogUpdate -Search "Windows 11 24H2" -AllPages

# Smart search - automatically uses strict matching for Windows searches
Get-MSCatalogUpdate -Search "Windows Server 2022"

# Filter by architecture for the best results
Get-MSCatalogUpdate -Search "Windows 11 24H2 x64"

# Alternative: specify the architecture using the `-Architecture` parameter:
Get-MSCatalogUpdate -Search "Windows 11 24H2" -Architecture x64

```

---

## 📋 Common Usage Examples

### Windows Updates

```powershell
# Windows 11 cumulative updates
Get-MSCatalogUpdate -Search "Windows 11 24H2"

# Windows 10 specific version with architecture
Get-MSCatalogUpdate -Search "Windows 10 1809 x64"

# Windows Server updates
Get-MSCatalogUpdate -Search "Windows Server 2022 x64"

# Windows Server 2012 R2 (R2 filtering)
Get-MSCatalogUpdate -Search "Windows Server 2012 R2"

# Servicing Stack Updates only
Get-MSCatalogUpdate -Search "Servicing Stack Windows Server 2016 x64"
```

### .NET Updates

```powershell
# .NET 8.0 updates (all architectures)
Get-MSCatalogUpdate -Search ".NET 8.0"

# .NET Framework for specific Windows version
Get-MSCatalogUpdate -Search ".NET Framework windows 11 24h2"

# Only .NET Framework updates
Get-MSCatalogUpdate -Search "Windows 11 24H2" -GetFramework

# Exclude .NET Framework updates
Get-MSCatalogUpdate -Search "Windows 11 24H2" -ExcludeFramework
```

### Microsoft Edge Updates

```powershell
# All Edge updates
Get-MSCatalogUpdate -Search "Edge x64"

# Only Stable channel
Get-MSCatalogUpdate -Search "Edge x64" -IsStable

# Only Extended Stable channel
Get-MSCatalogUpdate -Search "Edge x64" -IsExtendedStable

# Only Dev channel
Get-MSCatalogUpdate -Search "Edge x64" -IsDev

# Multiple channels
Get-MSCatalogUpdate -Search "Edge x64" -IsStable -IsExtendedStable
```

---

## 🎯 Filtering & Sorting

### Date Filters

```powershell
# Updates from last 30 days
Get-MSCatalogUpdate -Search "Windows Server 2022" -LastDays 30

# Updates within date range
Get-MSCatalogUpdate -Search "Windows 11 24H2" -FromDate "2024-01-01" -ToDate "2024-12-31"
```

### Size Filters

```powershell
# Updates larger than 500MB
Get-MSCatalogUpdate -Search "Windows 11 24H2" -MinSize 500 -SizeUnit MB

# Updates smaller than 1GB
Get-MSCatalogUpdate -Search "Windows 11 24H2" -MaxSize 1 -SizeUnit GB

# Updates between 100MB and 500MB
Get-MSCatalogUpdate -Search "Windows 11 24H2" -MinSize 100 -MaxSize 500
```

### Update Type Filters

```powershell
# Security updates only
Get-MSCatalogUpdate -Search "Windows 11 24H2" -UpdateType "Security Updates"

# Cumulative updates only
Get-MSCatalogUpdate -Search "Windows Server 2022" -UpdateType "Cumulative Updates"

# Multiple types
Get-MSCatalogUpdate -Search "Windows 10" -UpdateType "Security Updates","Critical Updates"
```

### Sorting

```powershell
# Sort by date (default, descending)
Get-MSCatalogUpdate -Search "Windows 11 24H2" -SortBy Date -Descending

# Sort by size (largest first)
Get-MSCatalogUpdate -Search "Windows 11 24H2" -SortBy Size -Descending

# Sort by title (alphabetically)
Get-MSCatalogUpdate -Search "Windows 11 24H2" -SortBy Title
```

---

## 💾 Export Options

### New Export Parameters (Recommended)

```powershell
# Export to JSON
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportJson "updates.json"

# Export to CSV
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportCsv "updates.csv"

# Export to XML
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportXml "updates.xml"

# Export with specific properties
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportJson "updates.json" -Properties Title,LastUpdated,Size

# Append mode (with duplicate detection)
Get-MSCatalogUpdate -Search "Windows Server 2022" -LastDays 30 -ExportJson "updates.json" -Append

# Export to multiple formats at once
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportJson "updates.json" -ExportCsv "updates.csv"
```

**Note:** Append mode automatically detects and skips duplicates based on GUID.

### Legacy Export (Still Supported)

```powershell
# Format output and pipe to file
Get-MSCatalogUpdate -Search "Windows Server 2022" -Format JSON | Out-File "updates.json"
Get-MSCatalogUpdate -Search "Windows Server 2022" -Format CSV | Out-File "updates.csv"
Get-MSCatalogUpdate -Search "Windows Server 2022" -Format XML | Out-File "updates.xml"
```

---

## 📊 Output Formatting

### Select Specific Properties

```powershell
# Show only specific columns
Get-MSCatalogUpdate -Search "Windows 11 24H2" -Properties Title,LastUpdated,Size

# Combine with Format-Table
Get-MSCatalogUpdate -Search "Windows 11 24H2" | Format-Table Title,Size,LastUpdated
```

### Include File Names

```powershell
# Show downloadable file names
Get-MSCatalogUpdate -Search "Windows 11 24H2" -IncludeFileNames
```

---

## 💡 Advanced Usage

### Pipeline Operations

```powershell
# Get latest update and download
Get-MSCatalogUpdate -Search "Windows 11 24H2" | Select-Object -First 1 | Save-MSCatalogUpdate -DownloadAll

# Filter and export
Get-MSCatalogUpdate -Search "Windows Server 2022" -LastDays 30 | Where-Object { $_.Size -match "MB" } | Export-Csv "recent_updates.csv"

# Store in variable for reuse
$updates = Get-MSCatalogUpdate -Search "Windows 11 24H2" -AllPages
$updates | Where-Object Classification -eq "Security Updates" | Format-Table
```

### Combining Filters

```powershell
# Complex filtering
Get-MSCatalogUpdate -Search "Windows 11 24H2" `
    -LastDays 60 `
    -Architecture x64 `
    -UpdateType "Security Updates" `
    -MinSize 100 `
    -ExcludeFramework `
    -SortBy Date `
    -Descending
```

---

## 📥 Save-MSCatalogUpdate

Download update files from the Microsoft Update Catalog.

### Basic Usage

```powershell
# Get update and download
$update = Get-MSCatalogUpdate -Search "Windows 11 24H2" | Select-Object -First 1
Save-MSCatalogUpdate -Update $update -Destination "C:\Updates" -DownloadAll

# One-liner
Get-MSCatalogUpdate -Search "Windows 11 24H2" | Select-Object -First 1 | Save-MSCatalogUpdate -Destination "C:\Updates" -DownloadAll

# Download by GUID
Save-MSCatalogUpdate -Guid "f0bc13c2-2bf2-42d0-a7a8-80fbd2ffe9ea" -Destination "C:\Updates" -DownloadAll
```
---
## 📥 Understanding `-DownloadAll`

### What is `-DownloadAll`?

A single Windows update in the Microsoft Update Catalog can contain **multiple files**. For example:

```powershell
Get-MSCatalogUpdate -Search "Windows 11 24H2" -IncludeFileNames | Select-Object -First 1

Title      : 2026-01 Cumulative Update for Windows 11 Version 24H2 for x64-based Systems (KB5078127)
FileNames  : windows11.0-kb5078127-x64_1234abcd.msu
             windows11.0-kb5078127-x64_1234abcd.cab
             SSU-26100.7628-x64.msu
```
---

## 📑 Save-MSCatalogOutput

Export results to Excel (requires the `ImportExcel` module).

### Setup

```powershell
Install-Module -Name ImportExcel
```

### Usage

```powershell
$updates = Get-MSCatalogUpdate -Search "Windows 11 24H2" -LastDays 30
Save-MSCatalogOutput -Update $updates -WorksheetName "January_2025_Updates" -Destination "C:\Reports\Updates.xlsx"
```

---

## 🔧 Smart Features

### Automatic Strict Search

Searches containing "Windows" automatically use strict (exact phrase) matching for better precision:

```powershell
# These automatically use strict search:
Get-MSCatalogUpdate -Search "Windows 11 24H2"
Get-MSCatalogUpdate -Search "Windows Server 2022"
Get-MSCatalogUpdate -Search ".NET Framework Windows 11 24h2"

# These don't (unless -Strict is specified):
Get-MSCatalogUpdate -Search "Edge x64"
Get-MSCatalogUpdate -Search ".NET 8.0"
```

### Update Type Prefix Detection

Automatically detects and filters by update type in search:

```powershell
# Automatically filters for Servicing Stack updates only
Get-MSCatalogUpdate -Search "Servicing Stack Windows Server 2016 x64"

# Automatically filters for Dynamic updates only
Get-MSCatalogUpdate -Search "Dynamic Update Windows 10 21H2"
```

### Duplicate Detection

Append mode automatically detects and skips duplicates based on GUID:

```powershell
# First run - exports 25 updates
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportJson "updates.json"

# Second run - only adds new updates, skips duplicates
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportJson "updates.json" -Append
# Output: "Appended 2 updates to JSON file (skipped 23 duplicates)"
```

---

## 📖 Parameter Reference

### Get-MSCatalogUpdate Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `-Search` | String | Search query for Microsoft Update Catalog (Position 0) |
| `-AllPages` | Switch | Retrieve results across all catalog pages (up to 1000) |
| `-Architecture` | String | Filter by architecture: All, x64, x86, arm64 (Default: All) |
| `-Descending` | Switch | Sort results in descending order |
| `-ExcludeFramework` | Switch | Exclude .NET Framework updates |
| `-GetFramework` | Switch | Only show .NET Framework updates |
| `-IncludeDynamic` | Switch | Include dynamic updates |
| `-IncludeFileNames` | Switch | Include file names in results |
| `-IncludePreview` | Switch | Include preview updates |
| `-IsStable` | Switch | Include Microsoft Edge Stable channel |
| `-IsExtendedStable` | Switch | Include Microsoft Edge Extended Stable channel |
| `-IsDev` | Switch | Include Microsoft Edge Dev channel |
| `-LastDays` | Int | Filter updates from the last N days |
| `-Date` | DateTime | Filter updates of this date |
| `-FromDate` | DateTime | Filter updates from this date |
| `-ToDate` | DateTime | Filter updates until this date |
| `-MinSize` | Double | Filter updates with minimum size |
| `-MaxSize` | Double | Filter updates with maximum size |
| `-SizeUnit` | String | Unit for size filtering: MB, GB (Default: MB) |
| `-OperatingSystem` | String | OS to search for: Windows 11, Windows 10, Windows Server |
| `-Version` | String | OS version/release (e.g., 22H2, 1809, 2019) |
| `-UpdateType` | String | Filter by type: Security Updates, Cumulative Updates, etc. |
| `-SortBy` | String | Sort by: Date, Size, Title, Classification, Product |
| `-Strict` | Switch | Use exact phrase matching for search |
| `-Format` | String | Output format: Default, CSV, JSON, XML |
| `-Properties` | String | Select specific properties to display |
| `-ExportJson` | String | Export results to JSON file |
| `-ExportCsv` | String | Export results to CSV file |
| `-ExportXml` | String | Export results to XML file |
| `-Append` | Switch | Append to existing export file (with duplicate detection) |

### Save-MSCatalogUpdate Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `-Update` | MSCatalogUpdate | Single update object from Get-MSCatalogUpdate |
| `-Guid` | String[] | One or more update GUIDs |
| `-Destination` | String | Directory path to save downloaded files |
| `-DownloadAll` | Switch | Download all files associated with the update |

### Save-MSCatalogOutput Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `-Update` | MSCatalogUpdate[] | Update objects to export |
| `-WorksheetName` | String | Name of the Excel worksheet |
| `-Destination` | String | Path to save the Excel file |

---

## 🛠️ Technical Details

### HtmlAgilityPack

MSCatalogLTS uses the **HtmlAgilityPack** library for HTML parsing, ensuring cross-platform compatibility without relying on Windows-only features like `ParsedHtml`.

### Performance

- Default: Returns first 25 results
- `-AllPages`: Returns up to 1000 results (Microsoft Catalog limit)
- Duplicate detection uses hashtable lookup (O(1) performance)

---

## 📝 Examples Cheat Sheet

```powershell
# Windows Updates
Get-MSCatalogUpdate -Search "Windows 11 24H2"
Get-MSCatalogUpdate -Search "Windows Server 2022 x64"
Get-MSCatalogUpdate -Search "Servicing Stack Windows Server 2016 x64"

# .NET Updates
Get-MSCatalogUpdate -Search ".NET 8.0"
Get-MSCatalogUpdate -Search ".NET Framework windows 11 24h2"

# Edge Updates
Get-MSCatalogUpdate -Search "Edge x64" -IsStable
Get-MSCatalogUpdate -Search "Edge x64" -IsDev

# Filtering
Get-MSCatalogUpdate -Search "Windows 11 24H2" -LastDays 30
Get-MSCatalogUpdate -Search "Windows 11 24H2" -UpdateType "Security Updates"
Get-MSCatalogUpdate -Search "Windows 11 24H2" -MinSize 500

# Export
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportJson "updates.json"
Get-MSCatalogUpdate -Search "Windows Server 2022" -ExportJson "updates.json" -Append

# Download
Get-MSCatalogUpdate -Search "Windows 11 24H2" | Select-Object -First 1 | Save-MSCatalogUpdate -DownloadAll
```

---

**Need help?** Open an issue on GitHub or check the [PowerShell Gallery](https://www.powershellgallery.com/packages/MSCatalogLTS) for more information.
```