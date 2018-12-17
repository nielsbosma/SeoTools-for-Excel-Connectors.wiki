[WORK IN PROGRESS]

BrowserConnector is used to retrieve data via the browser. It's used along with ConnectorAuthenticator for login flows where user is required to manually log in to a site before redirecting to callback url (e.g. Oauth).

**Parameters:**
* **Type:**
  * *Default* opens system's default browser (e.g. Chrome). Use it when the api doesn't force https callback urls. Use `http://localhost:2108/` as a callback url and SeoTools will capture the callback parameters via its own local server.
  * *Popup* uses an Internet Explorer popup. Use it when only https callbacks are allowed. You may use your own site or `https://seotools.com/` as callback url. The URL doesn't matter because SeoTools automatically captures tokens parameters defined in TokenParam. However, we don't recommend using third party sites for callbacks, because that reveals your private tokens.
* **TokenParam** Comma separated list of URL parameters to be extracted from callback url.
* **TokenName** Comma separated list of variable names that extracted TokenParams will be saved to. 

Once the tokens are saved, they can be used in Connectors and Razor code. For example, if we extract a token with TokenParam `access_token` and save it with TokenName `AccessToken`, we can access it as `@(Model.AccessToken)` in another chained connector and `@(Model.Authenticator.AccessToken)` from any other connector if the connector that extracted it is the last in chain. `@(Model.Authenticator.AccessToken)` persits when excel is restarted, keeping SeoTools logged in.  

**Example:**
```xml
 <BrowserConnector Id="Authenticate" Hidden="true" Type="Popup" TokenParam="oauth_token,oauth_verifier" TokenName="OauthToken,OauthVerifier">
    <Prepare>
      <Connector Id="RequestToken"/>
    </Prepare>
    <Url>
      <![CDATA[
        https://api.twitter.com/oauth/authenticate?oauth_token=@(Model.RequestToken)&force_login=true&oauth_token_secret=@(Model.RequestTokenSecret)&oauth_callback_confirmed=true
      ]]>
    </Url>
  </BrowserConnector>
```

**Result:**

A browser popup opens with twitter's login screen that asks the user to give OAuth permissions to SeoTools. Once the user clicks "allow", twitter redirects to `https://seotools.com/#oauth_token=xxx#oauth_verifier=xxxx`. SeoTools automatically captures `#oauth_token` and `#oauth_verifier` (because they're defined in `TokenParam` attribute). Since this is not the last connector in the chain, we can use `@(Model.OAuthToken)` and `@(Model.OauthVerifier)` in the next connector.

If this was the last connector in the chain, we could access these variables in other connectors as `@(Model.Authenticator.OauthToken)` and `@(Model.Authenticator.OauthVerifier)`. 