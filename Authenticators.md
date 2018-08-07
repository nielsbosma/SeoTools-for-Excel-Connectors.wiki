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
* **ClientId** Client ID
* **ClientSecret** Client secret

##  <a id="browser-authenticator"></a>BrowserAuthenticator

Usage:
```xml
<BrowserAuthenticator AuthUrl=".." StayAuthenticated="true" QueryParameter="accesstoken"/>
```