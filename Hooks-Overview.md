## Hooks Overview

Hooks are a staple in both BedrockAPI and computing as a whole. It is used to allow you to place in points to allow other programs or even other points of your own code to run under the conditions you specify. Additionally you can also gather the returned values of your attached to make decisions on how you want to continue, or ignore them, and never run them. That seems wasteful, but it *is* an option.
  
### Creating a Hook

Creating a hook requires an [instance of Core](Modules%2FCore#corebuilder) in order to create hooks. This just means you need a coreBuilder that you have run `coreBuilder:new()` on. To use the hook creator you must supply the object you want to attach it to, the hooks name, and optionally the types you expect. You can create a hook on any table. Some common setup steps therefore would be the following:

Create the core instance, and then create a hook:

```lua
    local core = bedrockCore.coreBuilder:new()

    core:createHook(object, "HOOKNAME")
```

Or you can compact it like this:

```lua
    local core = bedrockCore.coreBuilder:new():createHook()
```

### Type checking

Type checking is an optional, but heavily recomended feature for hooks, as it allows you to pre check for types before your hook runs. It is primarily a protection against things like exploits where running one type as if it were another leads to unexpected or potentially dangerous behavior.

#### Supplying a type

There are two ways to supply a type, however one is less flexible, and generally discouraged. It's still left in as it does hold some extra convenience over the other method. The more flexible method is defining types by their names. (eg. "string", "number", "any", etc.) Although you can also input objects, and it'll take their type as the one to check. Please be aware that this won't work with strings, as their contents are checked in the previously described method, which would lead to massive logical conflicts.

### Post creation

After a hook is created it'll create or place itself in the supplied object's `hooks` table. Please be aware that hook creation does not take into account name conflicts, so it'll overwrite any existing hooks with the same name.

### Using a hook (Internal)

Using a hook internally is more of an art than a science, and I can't guide you much on *how* you choose to use a hook, but I can give you tips, tricks, and the basics of *what* you can do. A hook can be ran by simply calling the hook as if it were a function. (eg. `object.hooks.hookName(args)`) and it'll return a table of all the returns given by any hooked in functions. You can use these to make further decisions, and modify how you react to any given situation.


### Using a hook (External)

As a module developer you likely won't be using a hook externally, but it's a vital skill to know in API usage. Luckily external usage is very simple. If you access a hook, (eg. `object.hooks.hookName`) you can run their `addHook` and `removeHook` functions in order to 'hook in' to a hook, to have your function called when the hook is run, and depending on the hook's implementation you can use your return values to influence the programs execution. For example returning anything other than `false` or `nil` in a `coreBuilder`'s `onModuleError` hook will 'catch' the error and prevent a crash.
