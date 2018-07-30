[WORK IN PROGRESS]

The RestConnector is the most common connector type. 

A RestConnector has the following anatomy: 

```
<RestConnector Id="MyConnector" Title="My Connector" HelpUrl="" HelpText="" Hidden="false">
  <Parameters>
  ...
  </Parameters>
  <Fetch>
  ...
  </Fetch>
  <Parse>
  ...
  </Parse>
  <Fail>
  ...
  </Fail>
</RestConnector>
``` 
* [Fields](#fields)
* [Inner elements](#parameters)
   * [Parameters](#parameters)
   * [Fetch](#fetch)
   * [Parse](#parse)
   * [Fail](#fail)
   * [Prepare](#prepare) (optional)

## <a id="fields"></a>RestConnector Fields
* `Id` (required) - A unique connector identifier. Can be the same as Title. 
* `Title` - A title that will show up in the connector menu. If title is not included, Id will be used instead.
* `HelpUrl` - URL to a help page for the particular connector. If possible, use a link to a particular endpoint in official API documentation.
* `HelpText` - Short description of the connector. It's displayed at the top of the connector panel in Excel.
* `Hidden` - If set to True, the connector won't appear in the list of connectors in Excel. Used in conjunction with Prepare and Lookup connectors

## <a name="parameters"></a>Parameters

Parameters are sent to APIs via requests and they specify which records we want to retrieve. Use `Parameters` element and its child elements to build user friendly graphical interfaces where users can enter and choose parameter values.



###  <a id="text"></a>Text
A simple textbox.

###  <a id="number"></a>Number
Similar to `Text`, but allows only numbers to be entered.

###  <a id="radio"></a>Radio
A parameter where several values are predefined and user has an option to choose one of them. Useful when there are few possible options (for example "ascending" and "descending" sorting options).

###  <a id="select"></a>Select
Similar to `Radio`, but the values are displayed in a dropdown box. Useful when there are many possible values to choose from.
###  <a id="multiselect"></a>MultiSelect
Similar to select, but multiple values can be selected. Values can be grouped into expandable groups. Currently in development.
###  <a id="date"></a>Date
###  <a id="dateinterval"></a>DateInterval

###  <a id="filter"></a>Filter

## <a name="fetch"></a>Fetch

## <a name="parse"></a>Parse

### <a name="converters"></a>Converters

### Parsers

#### Header

The Header parser can be used to output HTTP response users. With the attribute `name` we specify what response header.

```
<Parse>
   <Header Name="Server" Id="Server" Title="Server"/>
</Parse>
```

## <a name="fail"></a>Fail

Under the `Fail` tag we can list parsers that is used to detect if request failed.

This fail parser will check the HTTP response header `Server` and produce an exception if this value is not equal to `Microsoft-IIS/10.0`.

````
<Fail>
  <Header Name="Server" Fail.If="IsNotEqual" Fail.ComparedTo="Microsoft-IIS/10.0" Fail.Action="Exception" Fail.Message="Failed '{0}'."/>
</Fail>
````  
`Fail.If` can have the following values:

* `IsNotEmpty` (default)
* `IsEmpty`
* `IsEqual` 
* `IsNotEqual`
* `RegexMatches`

Use `Fail.ComparedTo` to compare values. 

`Fail.Action` can have following values:

* `EmptyResult`
  * Produces an empty result. 
* `Retry`
  * Use with `Fail.RetryTimes` and `Fail.RetryAfter` (ms). 
* `Message` (default)
  * Use with `Fail.Message`

## <a name="fail"></a>Prepare

## Miscellaneous



