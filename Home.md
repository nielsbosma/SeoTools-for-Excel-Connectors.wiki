
![](https://www.google.com/chart?chc=sites&cht=d&chdp=sites&chl=%5B%5BTable+of+contents'%3D20'f%5Cv'a%5C%3D0'10'%3D249'0'dim'%5Cbox1'b%5CF6F6F6'fC%5CF6F6F6'eC%5C0'sk'%5C%5B'%5D'a%5CV%5C%3D12'f%5C%5DV%5Cta%5C%3D10'%3D0'%3D250'%3D297'dim'%5C%3D10'%3D10'%3D250'%3D297'vdim'%5Cbox1'b%5Cva%5CF6F6F6'fC%5CC8C8C8'eC%5C'a%5C%5Do%5CLauto'f%5C&sig=TzxATGSyGo59uvdEcnpk0pMmCmI)

  

Introduction

Connectors are sets of rules that, when activated, download data from websites, parse it into rows and columns and insert them into Excel spreadsheets.

Most of the connectors you see in SeoTools are open source and available on our GitHub repository - [https://github.com/nielsbosma/SeoTools-for-Excel-Connectors](https://github.com/nielsbosma/SeoTools-for-Excel-Connectors)

(structure diagram)

(general structure overview)

Settings
--------

  

Id, Title, Required

### Text

  

### Number

Max results

### Radio and Select

These elements allow users to choose values from pre-defined options.  Both elements have **Id** and **Title **attributes. Use these elements when you need to send a precise pre-defined parameter value (e.g. country code, language code, sorting direction etc.).

When the Id is referenced from razor functions, it returns the **Id** of selected option.

  

Example radio element:

<Radio Id="AlbumType" Title="Filter by Album Type" DefaultValue="all" Required="false">

        <DataSource>

          <Item Id="all" Title="All"/>

          <Item Id="album" Title="Album"/>

          <Item Id="single" Title="Single"/>

          <Item Id="appears_on" Title="Appears On"/>

          <Item Id="compilation" Title="Compilation"/>

        </DataSource>

</Radio> 

  

With this element defined, if a user selects "Appears On" value,  **@(Model.AlbumType)** will evaluate to **appears_on** in Razor functions.

  

[![](https://i.imgur.com/P3mfOaE.png)](https://i.imgur.com/P3mfOaE.png)

  

  

#### Attributes

**Id** \- Element Id. When referenced from Razor function, returns the **Id** of selected option.

**Title** \- Title of the element. This is what the users will see in the connector interface.

**DefaultValue** \- The value that is selected by default when user opens a connector. Must match one of Ids of inner Item elements.

**Required** \- Whether a choice is required.

Datasource

Attributes:

**Id**  \- Id of the datasource.

### DateInterval

### DataSource

DataSource is an inner element that provides values (choices) for Radio and Select elements. 

  

  

Restconnector
-------------

Fetch
-----

Parse
-----

Instead of double quotes use &quot;

Instead of & use "&amp;"

  

#### Converters

**String** \- Converts value to a text String. Use this for regular text.

**Bool** \- Converts value to Boolean (true/false).

**Int** \- Converts number into Integer. -2,147,483,648 to -2,147,483,648.

**Double** \- Converts number into [Double](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/double). Use this for large numbers and decimals.

**DateTime** \- Converts date and time into Excel date type.

**Auto** \- Detects data type automatically and converts it. It's preferrable to use type-specific converters, if you know the data type, because they're faster.

### Regex

### XPath

Parses data with [XPath](https://en.wikipedia.org/wiki/XPath) expressions. Use this to capture data from HTML and XML files.

### JsonPath

You can use <Regex> parser inside <JsonPath> parser.  8.0.11

Resources:

[http://jsonpath.com/](http://jsonpath.com/) \- A site where you can easily test jsonpath expressions.

### Try

### Compute

Use compute inside JsonPath - use Model.ElementId 

### Table

### Csv

Parses data in CSV (Comma-separated values) format.

**Attributes:**

*   **HasHeader** (true/false) - Define whether or not source data has a header row with column titles. If set to true, first row will be omitted.
*   **Separator** \- Character (such as a comma or a semicolon) that separates columns in a specific data source. 

**Inner elements:**

**Field** \- Defines a column. Should be written in the same order as the columns in source data.

**Tag** \- Name of the column in source document. Use only if the source document has column headers.

**Id** \- Unique Id.

**Title** \- Title of the generated column.

  

<Csv Separator=";" HasHeader="true">

<Field Id="FirstName" Title="First Name" Tag="Fname" />

<Field Id="LastName" Title="Last Name" Tag="Lname" />

</Csv>

**Sample connectors**: [SEMRush](https://github.com/nielsbosma/SeoTools-for-Excel-Connectors/blob/master/SEMrush.xml#L89), [Youtube Analytics](https://github.com/nielsbosma/SeoTools-for-Excel-Connectors/blob/master/YouTubeAnalytics.xml#L61)

  

Paging
------

Sometimes the data we want to retrieve is divided across multiple paging. This is where the Paging tag comes in. Use this tag define page size, maximum amount of records to retrieve, and to parse pagination data from API response.

  

**Attributes:**

*   **PageSize** \- define how many records there are on a single page.
*   **MaxTake -** the maximum allowed number of records to retrieve. This number sets the upper limit for the "Max Results" number picker in the connector settings panel.
*   **EvenPages** (optional) - 

### Parsing pagination data

You may use a **Parse** tag inside the **Paging** tag to parse pagination related data. SeoTools automatically reads elements with the following IDs:

**AvaliableRows -**  total number of results the API will return. This helps SeoTools determine when to stop retrieving new pages.

**NextToken** \- sometimes APIs define a unique next page token which you need to use instead of a page number. Capture this token in order to use it in the url.

  

### Pagination properties

You may use these properties to construct page-able URLs inside Fetch.Url.

**Model.PageCursor.NextTake -** when **PageSize** is defined, this property returns that value. Use this when APIs allow you to define how many records per page to retrieve.

**Model.PageCursor.NextSkip -** this is a calculated number of total results retrieved in previous pages. Use this when APIs require you to use a "skip" parameter. 

**Model.PageCursor.Page** \- the current page number (automatically incremented). Use it in APIs that require page number in result urls.

**Model.NextToken -** Next page token. It's extracted from the current page, using the NextToken element you define in the Paging tag.

Razor functions
---------------

Seotools supports [Razor](https://en.wikipedia.org/wiki/ASP.NET_Razor) templating syntax. Use it to write custom C#.Net code to perform tasks that couldn't be otherwise performed.  
Custom data parsing and formatting, encoding/decoding.

You may define multiple functions in a single <RazorFunctions> block.

**Example**:

  

 <RazorFunctions>

 <!\[CDATA\[

    String CreateBasicAuth()

    {

      string AuthString = Convert.ToBase64String(ASCIIEncoding.ASCII.GetBytes(Model.ClientId + ":" + Model.ClientSecret));

      return AuthString;

    }

    \]\]>

</RazorFunctions>

With this function defined, we can insert the generated authentication string into our connectors

<Header Name='Authorization'>Basic @(CreateBasicAuth())</Header>

### Utilities

#### Eval  
HtmlDecode  
UrlEncode  
Base64Encode  
Md5  
UrlPropery  
UnixTimeStampUtc  
Capitalize  
FriendlyUrl - generate a friendly url (permalink)  
ValueToSql  
IsNullDate

#### Utils.UnixTimeStampToDateTime(double unixTimestamp)

Converts unix timestamp (aka epoch) to DateTime. If you're working with a string, you have to convert to a double first:

String text = "1525185391";

String double value = Double.parseDouble(text);

DateTime converted = Utils.UnixTimeStampToDateTime(value);

  

#### Utils.ReverseString(string input)

Reverses a string

  

  

System.Net.WebUtility.UrlDecode()

  

Common errors
-------------

**Object reference not set to an instance of an object.**

Stack trace: at SeoTools.Connectors.AbstractConnector..(ResultField) 

**Solution:**

Make sure all the elements inside <Parse> have Id fields.

Recipes
-------

### Retrieving additional data with hidden connectors

### Creating

### Extracting data from multiple layers of nodes

The root xpath element should select all elements that should be represented by a row.

  

<Parse>

  <XPath Expr="//results/*">

    <XPath Expr="name"  Title="Name" Id="Name" Converter="String" />

    <XPath Expr="variation_id"  Title="Variation ID" Id="Variation" Converter="String" />

    <XPath Expr="../../name"  Title="Metric name" Id="MetricName" Converter="String" />

  </XPath>

</Parse>

  

### Require API key for certain connectors only

<Resources>  
 <Resource Id="ApiKeyRequired">  
 <Fail> <Compute> <Compute.Expr>  <!\[CDATA\[  
            @{  
              @if(string.IsNullOrEmpty(Model.ApiKey)){  
              throw new Exception("API key required. Click \\"Settings\\" in the connector and enter your API key");  
              }  
            }  
          \]\]>  
        </Compute.Expr>  
 </Compute> </Fail> </Resource></Resources>