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
        "command": "*",
        "accessType": "EXECUTE",
        "role": "$everyone"
        "permission": "ALLOW"
      },
      {
        "command": "mute",
        "accessType": "EXECUTE",
        "role": "$everyone"
        "permission": "DENY"
      }
    ]

#### Default ACL for plugins

Plugins can define default its own ACL rules (scoped to the plugin only), which can be overwritten from the top level ACL configuration.