# Writing plugins
## A short introduction to Peach's plugins system
Peach plugins are independent repositories. They are linked to the main (this) repository using git submodules.

## Plugin structure
All plugins have to follow a certain structure to allow for correct execution.
### Manifest
Every plugin is defined by a manifest embedded in the source code of the plugin's main file.

**Example:** Manifest of the GitHub plugin:
```
def manifest():
    """Receive the plugins manifest."""
    manifest = {
            "commands": {
                "github": {
                    "function": "github",
                    "permreqs": [],
                    "invoke": "github"
                    "aliases": ["gh"]
                    }
                },
            "eventhooks": [],
            "chronos": {
                }
            }
    return manifest
```

Plugin functions that are to be executed on an interval are to be listed under the `chronos` key:

```
"chronos": {
    "example_chrono": {
        "function": "example_function", #the name of the function as a string
        "interval": 60                  #interval in seconds
        }
    }
```