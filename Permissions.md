Here's the full list of permissions with their descriptions!

---
### Tip ###
The "children" node means what other permissions are also included in the parent permission
Just add "betterclaims.*" get give a player ALL permission to the plugin :)


```yaml
    betterclaims.use:
        description: Use the plugin
        default: true
    betterclaims.reload:
        description: Reload the plugin
        default: op
    betterclaims.request:
        description: Request to join a claim
        default: true
    betterclaims.item:
        description: Grab a copy of the claim creation item
        default: op
    betterclaims.admin.claim:
        description: Create & Edit admin claims, toggled with "/pueblos adminclaim"
        default: op
    betterclaims.admin.override:
        description: Override all claims when executing "/peublos override"
        default: op
    betterclaims.world.<world_name>:
        description: Ability to create a claim in the world <world_name>
        default: op
    betterclaims.teleport:
        description: Ability for players to teleport to a claim they are a member of
        default: op
```