[GoogleOAuth2Authenticator](#google-authenticator)
[DefaultOAuthAuthenticator](#default-authenticator)
[BrowserAuthenticator](#browser-authenticator)

##  <a id="google-authenticator"></a>GoogleOAuth2Authenticator

```xml
<GoogleOAuth2Authenticator ClientId="..." ClientSecret="..." Scope="..." StayAuthenticated="true"/>
```

##  <a id="default-authenticator"></a>DefaultOAuthAuthenticator

```xml
<DefaultOAuthAuthenticator StayAuthenticated="false" TokenName="access_token" AuthUrl="https://mysite.com/authorize?client_id=...&amp;response_type=token&amp;redirect_uri={0}"/>
```

##  <a id="browser-authenticator"></a>BrowserAuthenticator

```xml
<BrowserAuthenticator AuthUrl=".." StayAuthenticated="true" QueryParameter="accesstoken"/>
```