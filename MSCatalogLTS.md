---

# MSCatalogLTS

**MSCatalogLTS** is a long-term support PowerShell module for searching and downloading updates from [[Microsoft Update Catalog](https://www.catalog.update.microsoft.com/)](https://www.catalog.update.microsoft.com).  
It is cross-platform and runs on both Desktop and Core versions of PowerShell.

[![psgallery](https://img.shields.io/powershellgallery/v/mscataloglts?style=flat-square&logo=powershell)](https://www.powershellgallery.com/packages/MSCatalogLTS)

---

## Installation

Install the module from PowerShell Gallery:

```
Install-Module -Name MSCatalogLTS
```

Update to the latest version:

```
Update-Module -Name MSCatalogLTS
```

---

## Get-MSCatalogUpdate

Use `Get-MSCatalogUpdate` to retrieve updates from the Microsoft Update Catalog.  
By default, it returns the first 25 items sorted by `LastUpdated`. Use `-AllPages` to retrieve up to 1000 results.

### Example: Retrieve cumulative updates for Windows 11 Version 24H2

```
Get-MSCatalogUpdate -AllPages -Search "Cumulative Update for Windows 11 Version 24H2 for x64" -Strict
```

Sample output:

```
Title                                                                                               Products   Classification   LastUpdated Size    
-----                                                                                               --------   --------------   ----------- ----    
2024-07 Cumulative Update for Windows 11 Version 24H2 for x64-based Systems (KB5040435)             Windows 11 Security Updates 2024/07/09  302.0 MB
2024-06 Cumulative Update for Windows 11 Version 24H2 for x64-based Systems (KB5039239)             Windows 11 Security Updates 2024/06/15  248.8 MB
```

### Example: Retrieve only .NET Framework updates

```
Get-MSCatalogUpdate -Search "Cumulative Update for Windows 11 Version 24H2" -GetFramework
```

Sample output:

```
Title                                                                                                       Products   Classification   LastUpdated Size    
-----                                                                                                       --------   --------------   ----------- ---- 
2024-07 Cumulative Update for .NET Framework 3.5 and 4.8.1 for Windows 11, version 24H2 for x64 (KB5039894) Windows 11 Security Updates 2024/07/09  70.9 MB
```

---

## Save-MSCatalogUpdate

Use `Save-MSCatalogUpdate` to download update files.

```
$update = Get-MSCatalogUpdate -Search "Cumulative Update for Windows 11 Version 24H2 for x64" -Strict -LastDays 60 -Descending | Select-Object -First 1
Save-[MSCatalog](https://github.com/ryan-jan/MSCatalog)Update -Update $update -Destination ".\" -DownloadAll
```

Or use a one-liner:

```
Get-MSCatalogUpdate -Search "Cumulative Update for Windows 11 Version 24H2 for x64" -Strict | Save-MSCatalogUpdate -DownloadAll
```

---

## Save-MSCatalogOutput

Use `Save-MSCatalogOutput` to export results to Excel. Requires the `ImportExcel` module:

```
Install-Module -Name ImportExcel
```

Export example:

```
Save-MSCatalogOutput -Update $update -WorksheetName "08_2024_Updates" -Destination "C:\Temp\2024_Updates.xlsx"
```

---

## HtmlAgilityPack

MSCatalogLTS uses the HtmlAgilityPack library for HTML parsing, ensuring cross-platform compatibility without relying on Windows-only features like `ParsedHtml`.

---

## Credits

MSCatalogLTS is inspired by [MSCatalog](https://github.com/ryan-jan/MSCatalog).  
Big thanks to the original authors for laying the groundwork!

---

## Parameter Reference

```
Get-MSCatalogUpdate
-Search                 Search query for Microsoft Update Catalog
-AllPages               Retrieve results across all catalog pages (up to 1000 hits)
-Architecture           Filter updates by architecture (All, x64, x86, arm64)
-IncludePreview         Include preview updates
-IncludeDynamic         Include dynamic updates
-Strict                 Use exact phrase matching for search
-ExcludeFramework       Hide .NET Framework updates from cumulative update results
-GetFramework           Only show .NET Framework updates
-OperatingSystem        OS to search updates for (required in 'OS' set)
-Version                OS version or release (e.g., 22H2, 1803)
-FromDate               Filter updates from this date
-ToDate                 Filter updates until this date
-LastDays               Filter updates from the last N days
-MinSize                Filter updates with minimum size
-MaxSize                Filter updates with maximum size
-SizeUnit               Unit for size filtering (MB, GB)
-UpdateType             Filter by update type (e.g., Security Updates, Cumulative Updates)
-SortBy                 Sort results by Date, Size, Title, Classification, or Product
-Descending             Sort results in descending order
-Format                 Output format (Default, CSV, JSON, XML)
-Properties             Select specific properties to display
-IncludeFileNames       Include file names in the results

Save-MSCatalogUpdate
-Update                 Accepts a single MSCatalogUpdate object
-Guid                   Accepts one or more update GUIDs directly
-Destination            Directory path to save downloaded update files
-DownloadAll            Download all files associated with a single update
```

---

Paste this directly into your GitHub Wiki Home page and you're good to go. Let me know if you want help building subpages or navigation links next!
