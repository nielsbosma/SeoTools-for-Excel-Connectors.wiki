ArchiveConnector is essentially the same as [RestConnector](https://github.com/nielsbosma/SeoTools-for-Excel-Connectors/wiki/RestConnector), but it extracts and opens a file from a zip archive before parsing the result. Use it with arhived server responses (for example Bing Ads Reports).

## <a id="attributes"></a> Atributes
* `Id` **FileNameRegex** - A regular expression to match a file name. If this attribute is not provided, the first file in the archive is opened. If the attribute is included and regex matches multiple files, the first one is extracted.

**Example:**
```xml
<ArchiveConnector Id="GetReport" FileNameRegex=".+\.csv">
...
    <Parse>
        <CsvParser>
        ...
        </CsvParser>
    </Parse>
</ArchiveConnector>
```

**Result:**
The first .csv file is extracted from the archive and csv data is parsed.