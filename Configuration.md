# Configuring Sambal

Sambal is configured using environment variables and tries to follow [12-factor](https://12factor.net/) design.

## Redis

Redis is used for user sessions and is configured using a connection string:

```
SAMBAL_REDIS_URL=redis://:password@host/0
```

Make sure you put a password on Redis! don't just leave it open.

## Sessions

Sessions are signed using `SAMBAL_SESSION_SECRET`, the application won't start if this is empty or not set.

A second secret `SAMBAL_AUTH_SECRET` for the authtkt cookie also needs to be set. Please set this to a different secret, [don't re-use the session secret](https://docs.pylonsproject.org/projects/pyramid/en/latest/narr/security.html#admonishment-against-secret-sharing).

Example: 

```
SAMBAL_SESSION_SECRET=session-secret-goes-here
SAMBAL_AUTH_SECRET=authtkt-secret-goes-here
```

Use a unique set of secrets for every installation and don't ever let secrets leak or put them in git.

## HTTPS and HSTS

When `SAMBAL_HTTPS` is set to True it will use this to set cookie_secure on the session and auth-tkt cookies, this setting defaults to False.

When `SAMBAL_HSTS` is set to True it will also set HSTS headers in addition in the security headers tween, this does not make sense if SAMBAL_HTTPS is False.