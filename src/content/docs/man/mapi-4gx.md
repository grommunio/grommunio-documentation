---
title: "mapi(4gx)"
description: "mapi.so — PHP module providing MAPI functions"
sidebar:
  order: 50
---

## Name

mapi.so — PHP module providing MAPI functions

## Description

mapi.so is a PHP module that makes available a number of functions to PHP for connecting to Gromox services. In particular, the PHP module will regularly invoke RPCs to [zcore(8gx)](/man/zcore-8gx/).

## Configuration

The PHP ini fragment, mapi.ini, may look like this:

    extension=mapi.so
    [mapi]
    zcore_socket=/run/gromox/zcore.sock

## ActiveSync OpenID Connect login

    mapi_logon_oidc(string $token, string $username,
        ?string &$authenticated_user = null): resource|false

Authenticate an ActiveSync request using an OpenID Connect (OIDC) issuer-signed access token. This function requires <strong>zcore_auth_oidc</strong> in [zcore(8gx)](/man/zcore-8gx/). It always checks the account's ActiveSync permission. A nonempty username must match the canonical authenticated mailbox address, ignoring case. An empty username derives that address from the verified token and account lookup. On success, authenticated_user receives the canonical mailbox address. On authentication failure it is cleared. The return value is a MAPI session resource, or false with mapi_last_hresult() set. Configured MAPI exceptions apply as usual.

The caller must invoke this function on every authenticated ActiveSync request, including when a previous session exists, so token expiration and account permissions are checked again. Impersonation is not accepted as a username hint. Tokens are limited to 64 KiB. Embedded NUL characters are rejected. The token argument is marked sensitive for PHP versions supporting sensitive parameters. Applications must also avoid logging tokens in their own call stacks or request logs. This API is independent of <strong>mapi_logon_token</strong>, which retains its static token web single sign-on (SSO) behavior.

## See also

<strong>gromox</strong>(7), <strong>zcore</strong>(8gx)
