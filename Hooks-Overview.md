## Hooks Overview

Hooks are a staple in both BedrockAPI and computing as a whole. It is used to let you to place in points to allow other programs or even other points of your own code to run under the conditions you specify. Additionally you can also gather the returned values of your attached hooks to make decisions on how you want to continue, you could never run the hook at all, or ignore the results. That seems wasteful, but it *is* an option.
  
### Creating a Hook

Creating a hook requires an [instance of Core](Modules%2FCore#corebuilder) in order to create hooks. This just means you need a coreBuilder created with `coreBuilder:new()`. To use the hook creator you must supply the object you want to attach it to, the hook's name, and optionally the types you expect. You can create a hook on any table. Some common setup steps therefore would be the following:

Create the core instance, and then create a hook:

```lua
    local core = bedrockCore.coreBuilder:new()

    core:createHook(object, "hookName")
```

Or you can compact it like this:

```lua
    local core = bedrockCore.coreBuilder:new():createHook(object, "hookName")
```

### Type checking

Type checking is an optional, but heavily recommended feature for hooks, as it allows you to pre check for types before your hook runs. It is primarily a protection against things like exploits where running one type as if it were another leads to unexpected or potentially dangerous behavior.

#### Supplying a type

There are two ways to supply a type, however one is less flexible, and generally discouraged. It's still left in as it does hold some extra convenience over the other method.  
The more flexible method is defining types by their names. (eg. "string", "number", "any", etc.)  
The less flexible option is inputting objects, and it'll take their type as the one to check. Please be aware that this won't work with strings, as their contents are checked in the previously described method, which would lead to massive logical conflicts.

### Post creation

After a hook is created it'll create or place itself in the supplied object's `hooks` table. Please be aware that hook creation does not take into account name conflicts, so it'll overwrite any existing hooks with the same name.

*Overwriting of hooks is **silent** and will not forewarn you*

### Using a hook (Internal)

> A Note:
> Please be aware that you **CANNOT** iterate over the returns from a hook with `ipairs`.  
> Also if *NO* hook has a return the return value will simply be `nil`, instead of a table with `nil` values.

Using a hook internally is more of an art than a science, and I can't guide you much on *how* you choose to use a hook, but I can give you tips, tricks, and the basics of *what* you can do. A hook can be run by simply calling the hook as if it were a function. (eg. `object.hooks.hookName(args)`) and it'll return a table of all the returns given by any hooked in functions. You can use these to make further decisions, and modify how you react to any given situation.

#### Common return usages

##### Any Return

This interpretation method is characterized by its use of **any** non-`nil` return as its condition for branching.  
This can also be done in reverse. (Place a `not` in front of the result's conditional)

A common implementation of this method follows:

```lua
    local results = object.hooks.exampleHook()
    if results then
        -- Resulting logic.
    end
```

##### All Return

This interpretation is characterized by its requiring **all** hooks to return a non-`nil` or `false` value.

```lua
    
    local results = object.hooks.exampleHook()

    if results then

        local allTrue = true

        for i,v in pairs(results) do
                if not v then
                    allTrue = false
                    break
                end
        end

        if allTrue then
            -- Resulting Logic
        end
    end
```

##### First Result

This interpretation is characterized by it only requiring one result that isn’t `false` or `nil`, but afterwards you take it for downstream computations

```lua
    
    local results = object.hooks.exampleHook()

    -- if this is false or nil then there were NO results.
    if results then

        local firstResult = nil

        for i,v in pairs(results) do
                if v then
                    firstResult = v
                    break
                end
        end

        if firstResult then
            -- Resulting Logic
            -- Insert calculations here please.
        end
    end
```

##### Aggregate

In this interpretation, you use the results of all your hook's returns, and aggregate them together for a final result

```lua
    local results = object.hooks.exampleHook()

    if results then

        -- Use one or the other if possible
        local numberAggregate = 0
        local stringAggregate = ""

        for i,v in pairs(results) do
                if v then
                    if type(v) == "number" then
                        numberAggregate = numberAggregate + v
                    elseif type(v) == "string" then
                        stringAggregate = stringAggregate .. v
                    end
                end
        end

            -- Resulting Logic
            -- Insert calculations here please.

    end
```

##### Chaos

Don't use this suggestion.

```lua
    local results = object.hooks.exampleHook()

    if results then
        local chosenResult = nil
        for i,v in pairs(results) do
            local ran = math.random(1, #results)
            if ran == 1 then 
                chosenResult = v
                break
            elseif ran == #results then
                chosenResult = nil -- Unsafe. Good luck!
            end
        end

        -- Use computations
        -- Yes the chosen result can be nil.
    end
```

No but seriously I have no idea why you'd need questionably sound chaos in your code, but this is something you *can* do.  

### Using a hook (External)

As a module developer you likely won't be using a hook externally, but it's a vital skill to know in API usage. Luckily external usage is very simple. If you access a hook, (eg. `object.hooks.hookName`) you can run their [`addHook`](Modules%2FCore#hooksexplanation) and [`removeHook`](Modules%2FCore#hooksexplanation) functions on the hook object in order to 'hook in' to a hook, to have your function called when the hook is run, and depending on the hook's implementation you can use your return values to influence the program’s execution. For example returning anything other than `false` or `nil` in a `coreBuilder`'s `onModuleError` hook will 'catch' the error and prevent a crash.

*Keep in mind that removing a hook is done by using the metadata/id returned by `addHook`*
