Setup permissions for groups of users for accessibility of commands.

##### Example groups

- Everyone
- Turbo
- Subscriber
- Moderator
- Broadcaster

##### Example ACL rules

    [
      {
        "command": "duel",
        "accessType": "EXECUTE",
        "role": "$everyone"
        "permission": "ALLOW"
      }
    ]

#### Default ACL for plugins

Plugins can define default rules for its commands, which can be overwritten from the top level ACL configuration.