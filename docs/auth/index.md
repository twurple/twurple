To use any part of the Twitch developer ecosystem, you first need to authenticate.

Twurple uses a concept named **Authentication Providers** to provide different kinds of tokens to the other parts of the application.

## Providers

You can choose between different ways to authenticate:

- To only ever use a single token determined at instantiation time, check out [Using a static token](/docs/auth/providers/static).  
  (This is mostly useful for quick prototyping and **not suitable for production apps**.)
- If you want to run something more long-term, you may be interested in [auto-refreshing tokens](/docs/auth/providers/refreshing).
- If you run an application that doesn't have any for of user login to access user-specific data, you can exclusively use [app tokens](/docs/auth/providers/app-tokens).
- If you are building a Twitch Extension frontend, there's an [Extension auth provider](/docs/auth/providers/extensions) too.
- If you have special requirements, you can write your own provider by implementing the {@link AuthProvider} interface.

## Scopes

OAuth scopes are a general authorization concept used by Twitch to control what an application is allowed to do on a user's behalf.
When a user authorizes your application through a Twitch OAuth flow, you request the specific scopes your app needs,
and Twitch issues a **user access token** with those authorized scopes.
See Twitch's [Access Token Scopes](https://dev.twitch.tv/docs/authentication/scopes/) documentation for the full list of available scopes and the endpoints or EventSub subscriptions that require them.

- **User access tokens** carry the scopes granted by the user during OAuth authorization.
  Twurple providers check those scopes locally before sending requests; passing a scope list to a provider never grants new permissions on Twitch.
  To add scopes to a user token, the user must authorize your application again with the additional scopes.
- **App access tokens** (obtained via the client credentials flow) authenticate your application itself and have no OAuth scopes attached.
  Twitch's endpoint and EventSub subscription requirements determine what an app access token can access
  (for example, EventSub webhook and conduit subscriptions use an app access token while Twitch separately checks whether the user previously authorized the required scope).
  In special cases where Twitch grants an app token implicit access to a scope (such as a Twitch Extension configured in the Twitch Developer Console),
  you can inform Twurple's local scope checks via `appImpliedScopes` in {@link RefreshingAuthProviderConfig} or `impliedScopes` in {@link AppTokenAuthProvider};
  this is not for representing separate EventSub user grants.
