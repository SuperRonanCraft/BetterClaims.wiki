Here's the full list of permissions with their descriptions!

---
### Tip ###
The "children" node means what other permissions are also included in the parent permission
Just add "pueblos.*" get give a player ALL permission to the plugin :)


```yaml
    pueblos.use:
        description: Use the plugin
        default: true
    pueblos.reload:
        description: Reload the plugin
        default: op
    pueblos.request:
        description: Request to join a claim
        default: true
    pueblos.item:
        description: Grab a copy of the claim creation item
        default: op
    pueblos.admin.claim:
        description: Create & Edit admin claims, toggled with "/pueblos adminclaim"
        default: op
    pueblos.admin.override:
        description: Override all claims when executing "/peublos override"
        default: op
```