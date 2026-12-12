Title: Feature spotlight: Token authentication for API requests
Headline: for XML-RPC and JSON-RPC protocols, support in tcms-api client
date: 2026-12-14 12:00
comments: true
og_image: images/features/api-token-auth/banner.png
twitter_image: images/features/api-token-auth/banner.png
tags: features

![Token authentication for API requests banner](/images/features/api-token-auth/banner.png "Token authentication for API requests banner")

Kiwi TCMS has been exposing its rich API over XML-RPC and JSON-RPC protocols
for a long time, however authentication was limited to a username/password
combination. There are either personal or at the very best a shared
service account used for API integrations, like our own *kiwitcms-bot*.
This works great for a small team but is not optimal for a large organization
using OAuth login and/or disabling password reset!

*Kiwi TCMS Enterprise* 17.4-mt adds token authentication for API requests!
A single user could define multiple tokens, with different validity periods,
to be used for various services and integrations. Tokens are a separate entity of
the user account and can be revoked at any time!


## Creating a token

API tokens are managed from the **MORE → API Help** menu:

![MORE -> API Help menu](/images/features/api-token-auth/step_00_api_help_menu.png "MORE -> API Help menu")

Select **Create Token**, give the token a name which describes its purpose and
choose how long it should be valid. The default is 7 days; 30, 60, 90 and 180
days are also available.

![Create API token](/images/features/api-token-auth/step_01_create_token.png "Create API token")

The token is displayed exactly once. Copy it now - only a hash is stored in the
database, so it cannot be shown again later.

![API token created](/images/features/api-token-auth/step_02_token_created.png "API token created")

Existing tokens are listed under **MORE → API Help → Authorized Tokens**:

![Authorized tokens](/images/features/api-token-auth/step_03_authorized_tokens.png "Authorized tokens")
**Note** that the *Authorized Tokens* page will display both API tokens and
MCP tokens! API tokens follow a more rigid naming structure and are easy to spot.

A token can be revoked from the same **Authorized Tokens** page. Revocation is
immediate: the next request which presents the token is rejected.

![Revoke an API token](/images/features/api-token-auth/step_06_revoke_confirm.png "Revoke an API token")

![No authorized tokens left](/images/features/api-token-auth/step_07_tokens_after_revoke.png "No authorized tokens left")


## Using the token with the tcms-api library

The
[tcms-api](https://tcms-api.readthedocs.io/en/latest/modules/tcms_api.html#module-tcms_api)
library understands a `token` key inside its `~/.tcms.conf` since
version 17.3. Replace the username and password with the token value:

```ini
[tcms]
url = https://<kiwitcms-host>/xml-rpc/
token = <your-token>
```

When a token is configured the library doesn't make an `Auth.login` call
and does not keep a session cookie in memory. Instead it sends an
`Authorization: Bearer <token>` header with every request.

**IMPORTANT:** token authentication requires HTTPS; `tcms-api` refuses to send a
token over plain text HTTP.

When both `token` and `username`/`password` are present the token takes
precedence. This makes it possible to keep a single config file and switch
between a personal account and a token without editing code.

The token can also be passed programmatically, which is useful for custom
programs or scripts which integrate with the Kiwi TCMS API:

```python
import os
from tcms_api import TCMS

token = os.environ["TCMS_TOKEN"]
rpc = TCMS(
    "https://<kiwitcms-host>/xml-rpc/",
    extra_headers={"Authorization": f"Bearer {token}"},
).exec

for plan in rpc.TestPlan.filter({}):
    print(f"TP-{plan['id']}: {plan['name']}")
```

An explicit `Authorization` header passed via `extra_headers` takes precedence
over a configured token, so a single process can talk to several tenants.

Many thanks to **Josh Lubawy** for contributing the `extra_headers` capability
to `tcms-api`!


## JSON-RPC clients

XML-RPC is convenient for Python, but browser code and many modern HTTP clients
prefer [JSON-RPC](https://www.jsonrpc.org/specification).
In *Kiwi TCMS Enterprise* 17.5-mt API tokens will be issued
with **two** resource indicators:

- `https://<kiwitcms-host>/xml-rpc/`
- `https://<kiwitcms-host>/json-rpc/`

That means the same token will be accepted by both endpoints. For example:

```javascript
$.ajax({
    url: 'https://<kiwitcms-host>/json-rpc/',
    type: 'POST',
    contentType: 'application/json',
    dataType: 'json',
    headers: {
        'Authorization': `Bearer ${token}`
    },
    data: JSON.stringify({
        jsonrpc: '2.0',
        method: 'TestCase.filter',
        params: [{summary__icontains: 'login'}],
        id: 'jsonrpc'
    }),
    success: function (result) {
        if (result.error) {
            console.error(result.error.message)
        } else {
            console.log(result.result)
        }
    }
})
```

The equivalent `curl` request is:

```bash
curl -s https://<kiwitcms-host>/json-rpc/ \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc": "2.0", "method": "TestCase.filter",
         "params": [{"summary__icontains": "login"}], "id": "jsonrpc"}'
```

## Per-tenant and per-user by design

Two properties are worth spelling out:

**Per-tenant.** OAuth 2 applications and access tokens are stored in the
tenant's own PostgreSQL schema, next to the test data they protect. The token's
resource indicators contain the tenant's hostname, and RFC 8707 audience
validation compares them against the URL being called. A token created on
`acme.kiwitcms.example.com` cannot be replayed against
`globex.kiwitcms.example.com`, even if both tenants live on the same Kiwi TCMS
deployment.

**Per-user.** Every token belongs to the user who created it and acts as that
user. Permissions, group membership, tenant access and audit trails are the
same as for a password login. Deleting or deactivating the user invalidates
their tokens as well. A token is *not* a tenant-wide API key.

This is a better fit for integrations than a shared bot account:

- each CI job or script gets its own token, named after its purpose;
- revoking one token does not break the others;
- no password has to be copied into a CI variable;
- the token can expire automatically.



## How it is implemented

The token UI creates a confidential OAuth 2 application with the
`client_credentials` grant and an access token on top of it. The token value is
generated with `secrets.token_urlsafe(48)` and stored using
django-oauth-toolkit's hashed token support, so the database never contains the
raw value.

Authentication itself is handled by
`oauth2_provider.middleware.OAuth2TokenMiddleware`. It inspects the
`Authorization` header on every request and, when the token is valid, sets
`request.user` before the RPC view runs. This is why both XML-RPC and JSON-RPC
work without protocol-specific code, and why the normal Kiwi TCMS permission
checks apply unchanged.

Validity is enforced by the token's `expires` timestamp. Expired tokens are
rejected by the same middleware, and deactivating a user sets all of their
tokens to an already-expired date.

Because this is built on django-oauth-toolkit, the OAuth 2.1 authorization
server used by the [Model Context Protocol server]({filename}2026-11-05-feature-model-context-protocol.markdown)
is the same component. API tokens are simply a pre-authorized, long-lived
credential for the RPC endpoints, while MCP clients go through the interactive
authorization flow.


## Upgrading

- Upgrade to Kiwi TCMS Enterprise 17.4-mt (or later) to get token management.
- Upgrade `tcms-api` to 17.3 or later to use the `token` config key.
- JSON-RPC audience support ships with Kiwi TCMS 17.5; older tokens are valid
  for XML-RPC only and must be re-created after the upgrade.
- Always use HTTPS. Tokens are bearer credentials: anyone who obtains one can
  act as the user until it expires or is revoked.

Happy Testing!


---

If you like what we're doing and how Kiwi TCMS supports various communities
please help us!

- [Give ⭐ on GitHub](https://github.com/kiwitcms/kiwitcms/stargazers);
- [Join our newsletter](https://kiwitcms.us17.list-manage.com/subscribe?u=9b57a21155a3b7c655ae8f922&id=c970a37581)
  and follow all project news;
- [Become a subscriber](/#subscriptions) and help us sustain development
- [Become a reseller]({filename}pages/partners.html) and help us serve your community
