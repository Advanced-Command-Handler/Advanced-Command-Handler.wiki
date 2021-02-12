There are many utils functions that can be used in many places to avoid duplicating code, you can see a list here:
# Errors
- [ArgError](https://advanced-command-handler.github.io/docs/modules.html#argerror) : Send an argument error.
- [CodeError](https://advanced-command-handler.github.io/docs/modules.html#codeerror) : Send an internal error.
- [PermissionsError](https://advanced-command-handler.github.io/docs/modules.html#permissionserror) : Send a permission error.

# Arguments
- [GetThing](https://advanced-command-handler.github.io/docs/modules.html#getthing) : Get easily arguments of a given type.

# JSONUtils
- [saveJSON](https://advanced-command-handler.github.io/docs/modules.html#save) : Saves a JSON safely, returning a boolean meaning if it worked.
- [readJSON](https://advanced-command-handler.github.io/docs/modules.html#readjson) : Reads a JSON, prefer using `import` or `require`.

# Other
- [CutIfTooLong](https://advanced-command-handler.github.io/docs/modules.html#cutiftoolong) : Cut a text at a given length (if too long).
- [GetKeyByValue](https://advanced-command-handler.github.io/Advanced-Command-Handler/modules/utils_utils.html#getkeybyvalue) : Get a key from a value in an object.
- [IsOwner](https://advanced-command-handler.github.io/docs/modules.html#isowner) : Returns `true` if the given ID is included in the owners set in [`CommandHandler.create`](https://advanced-command-handler.github.io/docs/modules/commandhandler.html#create-1).
- [Random](https://advanced-command-handler.github.io/docs/modules.html#random) : Returns a random value from an array.