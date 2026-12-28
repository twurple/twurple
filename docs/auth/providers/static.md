Using a static token is pretty straightforward. Just pass your application's client ID and your user access token to {@link StaticAuthProvider}.

```ts twoslash
import { StaticAuthProvider } from '@twurple/auth';

const clientId = 'YOUR_CLIENT_ID';
const accessToken = 'YOUR_ACCESS_TOKEN';

// Recommended when you don't track the token's exact scopes yourself:
// Twurple discovers the token's authorized scopes lazily via token validation when the token is first used.
const authProvider = new StaticAuthProvider(clientId, accessToken);

// Optional: if you already know the exact OAuth scopes authorized on the token,
// you can pass them directly for Twurple's internal scope checks.
const authProvider2 = new StaticAuthProvider(clientId, accessToken, ['user:read:chat', 'user:write:chat']);
```

## How `scopes` works

The optional third parameter (`scopes`) represents the [OAuth scopes](https://dev.twitch.tv/docs/authentication/scopes/) that were already authorized for your user access token when it was created.

- **If you omit `scopes` (or pass `undefined`)**: Twurple discovers the token's authorized scopes lazily when the token is first used by calling Twitch's [token validation endpoint](https://dev.twitch.tv/docs/authentication/validate-tokens/) (`https://id.twitch.tv/oauth2/validate`), and stores them for scope checks.
- **If you pass `scopes`**: Twurple uses the list you provide for its internal scope checks instead of the scopes returned by Twitch's validation endpoint. Passing scopes here does **not** grant permissions to the token, and does not necessarily avoid token validation (Twurple still validates the token to resolve the user ID when unknown and may validate again on scoped requests). If the list does not match the token's actual authorized scopes, Twurple may either reject valid calls locally (if a scope is missing from your list) or allow requests that Twitch then rejects (if you include a scope the token does not have).

If you are not certain which exact scopes your token has, omit the `scopes` parameter.
