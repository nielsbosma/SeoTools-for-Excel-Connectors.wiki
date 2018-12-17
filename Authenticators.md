Authenticators are used to login to APIs via [OAuth](https://oauth.net/).

When a suite uses an authenticator, all connectors have a Login button that opens an OAuth authentication page in user's browser. Once the user clicks **Accept** link on the page, the site redirects the browser to a localhost URL that contains an access token. SeoTools captures that token and it can later be used in [request headers](https://github.com/nielsbosma/SeoTools-for-Excel-Connectors/wiki/RestConnector#requestheaders) or elsewhere.

APIs with OAuth require you to register OAuth apps. When registering such an app, there's a **Callback** or a **Redirect URL** field. Paste the following URL into this field:

```http://localhost:2108/```

A typical Suite for an API with OAuth looks like this:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Suite Category="..." Title="..." Id="..." RequireVersion="8.0" SourceUrl="..." HelpUrl="..." HelpText="...">

  <DefaultOAuthAuthenticator StayAuthenticated="true" TokenName="access_token" AuthUrl="https://myapi.com/authorize?client_id=...&amp;response_type=token&amp;redirect_uri={0}"/>
  <RestConnector Id="MyConnector" Title="My Connector">
    <Fetch>
      <HttpSettings>
        <RequestHeaders>
          <Header Name='Authorization'>Bearer  @(Model.Authenticator.Token)</Header>
        </RequestHeaders>
      </HttpSettings>
    </Fetch>
  </RestConnector>
</Suite>
```

* [DefaultOAuthAuthenticator](#default-authenticator)
* [GoogleOAuth2Authenticator](#google-authenticator)
* [BrowserAuthenticator](#browser-authenticator)     
* [ConnectorAuthenticator](#connector-authenticator)
  

##  <a id="default-authenticator"></a>DefaultOAuthAuthenticator
The default OAuth authenticator. Used with most APIs protected by OAuth.

**Usage:**

```xml
<DefaultOAuthAuthenticator StayAuthenticated="true" TokenName="access_token" AuthUrl="https://mysite.com/authorize?client_id=...&amp;response_type=token&amp;redirect_uri={0}"/>
```

The extracted token may be accessed as `@Model.Authenticator.Token`. Here is an example of using it in 
```xml
<Header Name='Authorization'>Bearer @(Model.Authenticator.Token)</Header>
```

**Parameters:**
* **StayAuthenticated:** If set to false, SeoTools will require the user to re-authenticate after each restart.
* **TokenName:** Name of the token parameter in redirect URL.
* **AuthUrl:** URL where . Use `{0}` value for the `redirect_url` parameter. SeoTools will automatically substitute with a localhost URL.

##  <a id="google-authenticator"></a>GoogleOAuth2Authenticator

Used for Google APIs. By default, all Google APIs are disabled for Google accounts. They need to be enabled one by one in [Google API library](https://console.developers.google.com/apis/library). In order to active an api, choose it from the list, and click *Enable* in the following page:

![google-api](https://i.imgur.com/52NFyoC.png)

Once the API is enabled, you need to create a Oauth 2.0 client ID which cean be done in the [Credentials page](https://console.developers.google.com/apis/credentials):
![Google credentials page](https://i.imgur.com/brxNuF2.png)

**Usage:**

```xml
<GoogleOAuth2Authenticator ClientId="..." ClientSecret="..." Scope="..." StayAuthenticated="true"/>
```

Token can be accessed via `@(Model.Authenticator.AccessToken)`:

```xml
<Header Name='Authorization'><![CDATA[Bearer @(Model.Authenticator.AccessToken)]]></Header>
```

**Parameters:**
* **StayAuthenticated:** If set to false, SeoTools will require the user to re-authenticate after each restart.
* **Scope:** Authorization scope (a set of permissions given to SeoTools for accessing data). [More info here](https://developers.google.com/identity/protocols/googlescopes).
* **ClientId:** Client ID
* **ClientSecret:** Client secret

##  <a id="browser-authenticator"></a>BrowserAuthenticator
Uses an embedded browser instead of the system's default browser.

Usage:
```xml
<BrowserAuthenticator AuthUrl=".." StayAuthenticated="true" QueryParameter="accesstoken"/>
```

##  <a id="connector-authenticator"></a>ConnectorAuthenticator

ConnectorAuthenticator uses connectors (e.g. RestConnector, BrowserConnector) to log in. This is useful when logging in can't be done with any other authenticators, especially when multiple requests are required to log in.
If the login flow requires multiple requests, you may chain multiple connectors with `<Prepare>`.


**Parameters:**
* **LoginConnector:** The ID of the connector that is used to log in. If you're chaining multiple authenticators, use the one that should be called last.
* **LogoutConnector:** Connector ID to use to log out (for example, to invalidate an OAuth session).
* **StayAuthenticated:** If set to false, SeoTools will require the user to re-authenticate after each restart.

```xml
<ConnectorAuthenticator LoginConnector="AccessToken" StayAuthenticated="true"/>   
```

**Result:**
