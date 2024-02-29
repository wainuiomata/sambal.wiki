# Configuring Sambal

Sambal is configured using environment variables and tries to follow [12-factor](https://12factor.net/) design.

## Redis

Redis is used for user sessions and is configured using a connection string:

```
SAMBAL_REDIS_URL=redis://:password@host/0
```

Make sure you put a password on Redis! don't just leave it open.

## Sessions

Sessions are encrypted using SAMBAL_SESSION_SECRET, the application won't start if this is empty or not set.

```
SAMBAL_SESSION_SECRET=secret-key-goes-here
```

Put a unique secret in there for every installation and don't ever let that secret get leaked.