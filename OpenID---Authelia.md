## 1. Register a client with your identity provider
 
Example for **Authelia**, in `configuration.yml` under `identity_providers.oidc.clients`:
 
```yaml
identity_providers:
  oidc:
    clients:
      - client_id: 'nzbhydra2'
        client_name: 'nzbhydra2'
        client_secret: '$pbkdf2-sha512$...'   # hashed secret, see below
        public: false
        redirect_uris:
          - 'https://your-nzbhydra-url/login/oauth2/code/nzbhydra2'
        scopes:
          - 'openid'
          - 'profile'
          - 'email'
        grant_types:
          - 'authorization_code'
        response_types:
          - 'code'
        response_modes:
          - 'query'
        token_endpoint_auth_method: 'client_secret_basic'
        authorization_policy: 'two_factor'   # or 'one_factor', per your Authelia policy
        consent_mode: pre-configured
        pre_configured_consent_duration: 1M
```
 
Generate a random secret and its hash:
 
```bash
authelia crypto rand --length 64 --charset alphanumeric
authelia crypto hash generate pbkdf2 --password '<the random secret from above>'
```
 
Use the **hash** as `client_secret` in Authelia's config, and keep the **plaintext** secret for the NZBHydra2 side. Restart Authelia afterwards.
 
Other OIDC providers work the same way conceptually: register a confidential web-app client, set the redirect URI above, request the `openid profile email` scopes, and note the client ID/secret plus the provider's issuer URL.
 
## 2. Configure NZBHydra2
 
In `Config -> Auth`:
 
- **Auth type**: `OpenID Connect`
- **Issuer URI**:  `https://authelia.example.com` 
- **Client ID / Client secret**: as registered with Authelia (plaintext secret, not a hash)
- **Username claim**: `preferred_username` by default — must match an existing local NZBHydra2 username (see above)
- **Scopes**: `openid`, `profile`, `email`
- **Redirect URI**: leave the default template as-is
Save the settings. A restart of NZBHydra2 is required for the auth configuration to take effect.