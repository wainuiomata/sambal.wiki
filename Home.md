# What is Sambal?

Sambal is an experimental web interface using the new Samba models. Note that these models are really new, so running this now won't be very easy.

It requires compiling Samba from source, and some things at the time of writing are still to be merged into master, but they will.

# Samba Models

Just a taste...

```python
>>> from samba.netcmd.domain.models import (User, Computer, Group, GroupManagedServiceAccount,
                                            Site, Subnet, Person, OrganizationalPerson,
                                            ClaimType, ValueType, AttributeSchema, ClassSchema,
                                            AuthenticationSilo, AuthenticationPolicy)
>>> users = User.query(samdb)
>>> for user in users:
>>>     print(f"{user.dn}: {user.account_name}")
>>> users = User.query(samdb, polymorphic=True)
>>> gmsa = GroupManagedServiceAccount.get(samdb, account_name="foo$")
```

In time, hopefully we can get the import `samba.netcmd.domain.models` changed to `samba.domain.models`.



