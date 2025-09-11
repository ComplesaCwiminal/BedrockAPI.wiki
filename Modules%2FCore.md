## Bedrock's Core Module

The core module is one of the most important modules that's within the entire BedrockAPI suite. It is in charge of a staggering amount of things when it comes to how you interact with Bedrock, and how Bedrock interacts with itself.

Namely Bedrock is in charge of real time timing, dependency management, module management, Inter-Process Communication (IPC) mechanisms (such as hooks, or the shared values system), singleton management (basically making sure there's only one Core at a time), and more

Also since we rely largely on duck typing, you do have the capacity to slot in your own Core in place of ours.

##### For more info on each function click on the function name

### Functions

| Function                                | Description                                               |
| --------------------------------------- | --------------------------------------------------------- |
| [Tick](#tick)                           | Runs Bedrock Cores functions; Blocks indefinitely.        |
| [Cleanup](#cleanup)                     | Strongly protected API level cleanup function.              |
| [AddSharedValue](#addsharedvalue)       | Attempts to add a value to the shared value table          |
| [RemoveSharedValue](#removesharedvalue) | Tries to remove a value from the shared value table            |
| [GetSharedValue](#getsharedvalue)       | Tries to get a value in the shared value table                |
| [ModifySharedValue](#modifysharedvalue) | Attempts to modify a value in the shared value table      |

### Values

| Value                                  | Type   | Description                                              |
| -------------------------------------- | ------ | -------------------------------------------------------- |
| [moduleDefinition](#moduledefinition)  | table  | A table with a [standard format](Modules%2FModule-Overview#user-content-moduledef), required for a module to be integrated into Core |
| [type](#type)                             | string | A constant in all bedrock modules; Reads "BedrockModule" |
| [users](#users)                          | table  |    A debugging value with little external use               |
| [coreBuilder](#corebuilder)                | table  | A core builder. Separate from Core, it's how instances are managed.|

<br></br>

> ⚠**WARNING**⚠:  
>
> This function blocks **INDEFINITELY**
>

### Tick() {#tick}

Runs the main update loop for Bedrock Core. Every program using BedrockAPI should include this, as it's what allows for your attached modules, the event handler, and several other systems to start working in your shell.

#### Parameters

- None

#### Returns

- None

#### Usage

```lua
    function main()
        -- ...
    end
    
    parallel.waitForAny(main, bedrockCore.Tick)
```

### Cleanup(disallowShutdown, sourceOverride) {#cleanup}

A strongly protected (akin to that of `private` in other languages) cleanup function only allowed to be used by the first program to `require` us. It is rarely meant to be used over the core instance's cleanup function, but has its uses in a bootstrapping use case.

#### Parameters

1. boolean
    - If true, we disallow shutdown. This is only intended for internal use; Be VERY careful with it.
2. table
    - Only used in conjunction with dissallowShutdown, it's what you set as the source replacement since the original one gets removed.

#### Returns

- None

#### Usage

```lua
    bedrockCore.Cleanup()
```

### AddSharedValue(Value, Name) {#addsharedvalue}

Tries to add a shared value to the shared value table. This can fail for two reasons. An attached hook declined your request, or the value already exists within the table. It is **strongly** recommended to use this over a standard lua global table, because of its modifiable accessors. Set the accessor functions to set data access policies, or prevent access entirely.

#### Parameters

1. Value
    - The value of what you set in the shared table
2. Name
    - The name

#### Returns

1. storedValue (table)
    - Your value and it's metadata

OR

1. false
2. string
    - The error message

#### storedValue

|   Value  |   Type   | Description    |
| -------- | -------- | -------------- |
| name     | string   | The name as passed in |
| id | number | The ID of the value |
| value | any | The value as passed in |
| size | number | A *very* approximate size of your value |

| Function | Params | Returns |
| --------- | ------ | ------- |
| onRemove  | none   | allowRemoval(boolean) |
| onModify  | self, newValue(any) | acceptModification (boolean), computedNewValue(any)|
| onRead | self | allowRead (boolean), computedValue(any) |

#### Usage

```lua
    local addedValue = bedrockCore.AddSharedValue(12, "ExampleItem")
```

### RemoveSharedValue(id) {#removesharedvalue}

Attempts to remove a shared value from the shared values system. This process can fail if the value refuses removal, or because the value in question is unresolvable. You can use the shared value's id, name, or the value's metadata table itself to find, and remove the value.  

#### Parameters

1. table | number | string
    - The identifier

#### Returns

1. boolean
    - Whether the operation was a success  

IF `Failure`

2. string
    - The error message (if applicable)

#### Usage

```lua
    local addedValue = bedrockCore.AddSharedValue(12, "ExampleItem")
    
    bedrockCore.RemoveSharedValue(addedValue)
```

### GetSharedValue(id) {#getsharedvalue}

Gets a shared value from the shared value table. Now I should note this may not be *the* value stored in the shared value table, and a value can refuse to be read.

#### Parameters

1. table | number | string
    - The identifier

#### Returns

1. any | table(any)
    - The computed value(s) that was requested

IF `The operation failed`

1. false
    - Whether the operation was a success

2. string
    - The error message (if applicable)

#### Usage

```lua
    local addedValue = bedrockCore.AddSharedValue(12, "ExampleItem")
    
    print(bedrockCore.GetSharedValue(addedValue))
```

### ModifySharedValue(id, newValue) {#modifysharedvalue}

Modifies a shared value within the shared value system. A value can deny its own modification, and it can decide *how* it's modified.

#### Parameters

1. table | number | string
    - The identifier
2. any
    - The value that you attempt to set the value to.

#### Returns

1. boolean
    - Whether the operation was a success  

2. string
    - The error (or success) message

#### Usage

```lua
    local addedValue = bedrockCore.AddSharedValue(12, "ExampleItem")
    
    bedrockCore.ModifySharedValue(addedValue, 13)
```

### moduleDefinition {#moduledefinition}

A module definition is a simple piece of metadata that ALL Bedrock modules, including Core, have. It defines a large amount of important information, and we go more in depth on it **[here](Modules%2FModule-Overview#user-content-moduledef)**

Core's specific configuration is as follows:

| Item     | Value    | Description |
| -------- | -------- | -- |
| priority | 0(number) | Combining a priority of 0 with a runRate of 0 stops Main from running|
| runRate | 0(number) | |
| moduleName | Core(string) | Our simplified name for easier access for our dependents.  |
| version | 0.0.0(string) | A default version. |

### coreBuilder {#corebuilder}

The core builder is used to instantiate a core 'instance' to allow yourself to declare your usage of a set of Bedrock modules, and start them running on `Tick`. It is a builder pattern, which is a common pattern in many other languages due to it allowing method chaining which is vastly easier.

This also means any method that uses `self` as its first argument, also returns `self`. You may also run code with the following pattern to implicitly set self as your first parameter: `coreBuilder:function(param)`.  
The key difference is that you use `:` instead of `.`. Keep this in mind..  

| Function  |  Description                                      |
| --------- |  ---------------------------------------------- |
| [new](#corebuilder:new)       |  Instantiates a new coreBuilder instance        |
| [addModule](#corebuilder:addmodule) |  Adds a module to your core instance |
| [removeModule](#corebuilder:removemodule) | Removes a module from your core instance |
| [build](#corebuilder:build) | 'builds' your core instance. Can only be used once per core instance. You can still add and remove modules after `build`ing  |
| [Cleanup](#corebuilder:cleanup) | The cleanup function for your specific core. Typically you should use this in place of the main cleanup function.        |
| [registerEvent](#corebuilder:registerevent) | Registers 'interest' in a CC:Tweaked event, and will run the given function whenever one occurs. |
| [relinquishEvent](#corebuilder:relinquishevent) | Removes stated interest in an event, stopping its function from running. |
| [queueTimer](#corebuilder:queuetimer) | Queues a timer and runs its callback function when it elapses. |
|[deprecateFunction](#corebuilder:deprecatefunction) | Deprecates a function; Calling a hook if it is called. **NYI** |
| [createHook](#corebuilder:createhook) | Creates a `hook`, which is one of our most robust and extensible methods for interacting with outside sources |

| Hooks | Parameters | Description |
| ----- | ---------- | ----------- |
| onModuleAdd  | attachedCoreModules(table), module(table)       | Fires on a module being added |
| onBuild  | modules(table) | Fires when the core gets built |
| onUpdate  | deltaTime(number), core(table) | Fires on updates. |
| onTimerAdded  | timerObj(table) | Runs when a timer is added to the core |
| onTimerRemoved  | timerObj(table) | Occurs when a timer is removed from the core |
| onTimerElapsed  | timerObj(table) | Runs when the timer finishes |
| onModuleError  | attachedModules(table), module(table), message(string), errorFunc(table) | Occurs whenever a module’s `Main` has an error. Has the power to 'catch' errors if an attached function returns any positive result (anything other than nil or false) |
| onEventError  | event(table), message(string), erroredEvent(table) |  Occurs whenever an event encounters an error. Has the power to 'catch' errors if an attached function returns any positive result |
| onDeprecatedCall  | function, any, number       | Called when a deprecated function is called for logging|
| Log  | message(string), severity(string), level(number), extras(... (any))| The dedicated general purpose logging hook. It's generally preferred over the other hooks if you don't fit exactly into the above error categories. Especially since your severity is the most important decider for logs. |
| PreAddSharedValue  | TODO       | Fires before a value is added to the shared value table. If any positive result is received then it **blocks** the value from being added. |

> A note:
>
> All coreBuilder functions return `self`! Keep this in mind since it's what allows for the method chaining previously mentioned.

### [coreBuilder](#corebuilder):new() {#corebuilder:new}

Create a new and distinct version of the `coreBuilder`. You will not be able to modify other `coreBuilder`s through this instance, but you can still modify the global state of the above functions.  
**PLEASE DO NOT DO THIS.** There is almost *never* a time in which this would be useful.

#### Parameters

- none

#### Returns

1. self

#### Usage

```lua
    local core = bedrockCore.coreBuilder:new()
```

### [coreBuilder](#corebuilder):addModule(module) {#corebuilder:addmodule}

Adds a module to your core instance. This is **crucial** to allow your module to function as intended, since it won't be included in updates without it. (nor will it get its `init` or its `cleanup`)

#### Parameters

1. table
    - The table given when you `require` a module.  

#### Returns

1. self

#### Throws

- If table given doesn't contain a module definition.  
- If no module is given.
- ~~If you're too mean to it. This *IS* rare. but it's a well documented edge case.~~
- If the core is built and a dependency check fails.

#### Usage

```lua
    local core = bedrockCore.coreBuilder:new():addModule(bedrockInput)
```

### [coreBuilder](#corebuilder):removeModule(module) {#corebuilder:removemodule}

Removes the provided module by checking names together. It will try to remove the first module with a matching name to the module provided. After build dependency checks are enforced on module modification

#### Parameters

1. table
    - The table given when you `require` a module.  

#### Returns

1. self

IF `No module matches`

2. false
3. string
    - An error message.

#### Throws

- If table given doesn't contain a module definition.  
- If no module is given.
- If the core is built and a dependency check fails.

#### Usage

```lua
-- This does nothing, but you can do it!
    local core = bedrockCore.coreBuilder:new():addModule(bedrockInput):removeModule(bedrockInput)
```

### [coreBuilder](#corebuilder):build() {#corebuilder:build}

Builds a core into its running state. It's a one way operation that runs all the `Init` function defined in each of your added modules, and checks for missing dependencies. Along with allowing your core's modules to have their `Main`s called every frame. However it does also increase scrutiny on your core instance. After building your core instance, it will now be subject to dependency checking whenever a module is added or removed.

#### Parameters

- none  

#### Returns

- self

#### Throws

- If a module is missing a dependency.  
- If a module has a conflicting dependency.

#### Usage

```lua
    local core = bedrockCore.coreBuilder:new():addModule(bedrockInput):build()
```

### [coreBuilder](#corebuilder):Cleanup(disallowShutdown) {#corebuilder:cleanup}

A core level cleanup function. This one is safer because it only cleans up *your* core instead of all attached cores, and removing the global table for Bedrock. *You should **ALWAYS** use this if you're not a bootstrapper*. Does not return anything unlike the other builders.

#### Parameters

1. boolean | nil
    - disallows shut down if true; Designed only for internal use.

#### Returns

- none

#### Usage

```lua
    core:Cleanup()
```

### [coreBuilder](#corebuilder):registerEvent(EventName, EventFunction) {#corebuilder:registerevent}

An alternative to os.pullEvent. This alternative is non-blocking, meaning your code won't stop when you run this, and the function you set will run when the event is found.

#### Parameters

1. string
    - The event you're 'listening' for. Your function will run when this event occurs
2. function
    - The function you want run when the even occurs

#### Returns

1. self

#### Throws

- If no function is given.  
- If given `EventFunction` is not a function.

#### Usage

```lua
    local diskEvent = core:registerEvent("disk", handleDisk)
```

### [coreBuilder](#corebuilder):relinquishEvent(event) {#corebuilder:relinquishevent}

Unhooks your registered event from the event system. In simpler terms, it stops your function from being called when the event happens. If there was no event to remove, then the second return will be false.

#### Parameters

1. table | number
    - The event or id of the event that you're looking to remove.

#### Returns

1. self  
2. true  

IF `no event was found`  

2. false  

#### Throws

- If `event` is invalid (isn't a number or the table provided when registering an event).

#### Usage

```lua
    core:relinquishEvent(diskEvent)
```

### [coreBuilder](#corebuilder):queueTimer(ms, callbackFunc) {#corebuilder:queuetimer}

Queues a timer with a function attached that'll run when it finishes. It'll return a table representing the timer, with the ability to cancel it. Timer is calculated in real time, and will fire its function the first frame after it finishes.

#### Parameters

1. number
    - The length of the timer in ms
2. function
    - The function to call when the timer is done (elapses)

#### Returns {#corebuilder:queuetimer..returns}

1. self  
2. table ([timer](#coreBuilder:queueTimer.timer))  

#### Usage

```lua
    -- Multiply by 1000 to convert seconds into ms.
    local timer = core:queueTimer(3.5 * 1000, onTimerElapsed)
```

#### [timer](#corebuilder:queuetimer..returns) {#coreBuilder:queueTimer.timer}

| Value        | Type     | Description |
| ------------ | -------- | ----------- |
| maxDuration  | number   | The maximum duration this timer can be set for (by default it's the same as you initially set it to when queueing it)|
| duration     | number   | The time remaining in the timer |
| callback     | function(number) | The `callbackFunc` as defined before. Fires with the time it took to elapse. (use to account for timing errors) |
| Cancel       | function() | Allows you to 'cancel' the timer without its callback being run |

### [coreBuilder](#corebuilder):deprecateFunction(Func, ExtraInfo, Severity) {#corebuilder:deprecatefunction}

Marks a function as deprecated. This does not stop it from running but it will log when it's run, along with its `ExtraInfo`, and at the defined `Severity`. Core does not handle logging on its own, but most loggers will crash for you if you set the severity to `fatal`.

*Marked as NYI because of its capacity to misfire or fail to fire*

#### Parameters

1. function
    - The function to mark as deprecated
2. any | table
    - Extra related info to the functions deprecations. Use for explanations, function names, and more. I recommend using JSON or a table to format your values for easier searching for important information. (eg a function name)  
3. string
    - The level of the error (eg. "fatal", "info", "warning"). You should follow convention, but you don't need to

#### Returns

1. self  

#### Usage

```lua
    core:deprecateFunction(oldFunction, {name = "oldFunction"})
```

### [coreBuilder](#corebuilder):createHook(obj, hookName, ...) {#corebuilder:createhook}

Creates a hook. A fundamental data type in BedrockAPI. Used to allow outside sources to extend your functionality without needing to know exactly how it works. It's a fairly hard to understand system, so I'd recommend the [Hooks overview](Hooks-Overview) to learn more. After a creation a hook will be found at `obj.hooks.hookName`

#### Parameters

1. table
    - The object that you want to add the hook to
2. string
    - The hook’s name. Essential for using it.
3. ... (strings | any)
    - The expected types of your params. Leave them as nil to disable type checking (to expect nil, use "nil", and with strings, you'll need to do, "string")  

#### Returns

1. self  

#### Throws

- If `obj` is not a table.

#### Usage

```lua
    --- On Build hook
    self:createHook(self, "onBuild", "table")
```

### The Hooks System {#hooksexplanation}

Hooks have a special piece of functionality. Upon calling them (like you would a function) They run all attached functions, and collect their values to return to you. This is an abstract pattern, but depending on your usage it can be one of the more powerful ones.

| Value | type | Description |
| -------- | -------- | -------- |
| funcs | table     | The attached functions     |
| maxFuncID | number | the highest registered function; It's best not to touch this |

| Function | Parameters | Returns | Description |
| -------- | ---------- | ------- | ----------- |
| addHook | hook(function) | [hookMetadata](#corebuilder:createhook..addHook.hookMetadata)(table) | Adds a user defined hook. A way for external users to add their functions to be called in YOUR code. Each hook can return values of which you can choose to parse as you see fit|
| removeHook | id(number) | none | Removes a hook by its ID |
| `hookName` (__call) | any (unknown) | table (any / unknown) | Runs all the attached hooks, and returns their return values as a table |

### hookMetadata {#corebuilder:createhook..addHook.hookMetadata}

| Value | Type | Description |
| -------- | -------- | -------- |
| id     | number | The ID of an event. Typically used for removal. |
| event | function | The actual function to be ran. |
