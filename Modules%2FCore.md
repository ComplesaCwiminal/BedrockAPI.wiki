## Bedrock's Core Module

The core module is one of the most important modules that's within the entire BedrockAPI suite. It is in charge of a staggering amount of things when it comes to how you interact with Bedrock, and how Bedrock interacts with itself. 

Namely Bedrock is in charge of real time timing, dependency management, module management, Inter-Process Communication (IPC) mechanisms (such as hooks, or the shared values system), singleton management (basically making sure there's only one Core at a time), and more

Also since we rely largely on duck typing, you do have the capacity to slot in your own Core in place of ours.

For more info on each function click on the function name

### Functions

| Function                                | Description                                               |
| --------------------------------------- | --------------------------------------------------------- |
| [Tick](#tick)                           | Runs Bedrock Cores functions; Blocks indefinitely.        |
| [Cleanup](#cleanup)                     | Strongly protected API level cleanup function.			  |
| [AddSharedValue](#addsharedvalue)       | Attempts to add a value to the shared value table		  |
| [RemoveSharedValue](#removesharedvalue) | Tries to remove a value from the shared value table	  	  |
| [GetSharedValue](#getsharedvalue)       | Tries to get a value in the shared value table		  	  |
| [ModifySharedValue](#modifysharedvalue) | Attempts to modify a value in the shared value table	  |

### Values

| Value                                  | Type   | Description                                              |
| -------------------------------------- | ------ | -------------------------------------------------------- |
| [moduleDefinition](#moduledefinition)  | table  | A table with a [standard format](Modules%2FModule-Overview#user-content-moduledef), required for a module to be integrated into Core |
| [type](#type)                    		 | string | A constant in all bedrock modules; Reads "BedrockModule" |
| [users](#users)				     	 | table  |	A debugging value with little external use               |
| [coreBuilder](#corebuilder)		   	 | table  | A core builder. Separate from Core, it's how instances are managed.|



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
A strongly protected (akin to that of `private` in other languages) cleanup function only allowed to be used by the first program to `require` us. It is rarely meant to be used over the core instance's cleanup function, but has it's uses in a bootstrapping use case.

#### Parameters
1. boolean
	- If true, we disallow shutdown. This is only intended for internal use; Be VERY careful with it.
2. table
	- Only used in conjunction with dissallowShutdown, it's what you set the source replacement since the original one gets removed.

#### Returns
- None

#### Usage

```lua
	bedrockCore.Cleanup()
```

### AddSharedValue(Value, Name) {#addsharedvalue}
Tries to add a shared value to the shared value table. This can fail for two reasons. An attached hook declined your request, or the value already exists within the table. It is **strongly** recommended to use this over a standard lua global table, because of it's modifiable accessors. Set the accessor functions to set data access policies, or prevent access entirely.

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
| name     | string   | the name as passed in |
| id | number | The ID of the value |
| value | any | The value as passed in |
| size | number | A *very* approximate size of your value |

| Functions | Params | Returns |
| --------- | ------ | ------- |
| onRemove  | none   | allowRemoval(boolean) |
| onModify  | self, newValue(any) | acceptModification (boolean), computedNewValue(any)|
| onRead | self | acceptModification (boolean), computedValue(any) |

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

Modifies a shared value within the shared value system. A value can deny it's own modification, and it can decide *how* it's modified. 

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

This also means any method that uses `self` as it's first argument, also returns `self`. You may also run code with the following pattern to implicitly set self as your first parameter: `coreBuilder:function(param)`.  
The key difference is that you use `:` instead of `.`. Keep this in mind.



| Function  |  Description 									 |
| --------- |  ---------------------------------------------- |
| [new](#corebuilder:new)       |  Instantiates a new coreBuilder instance        |
| [addModule](#corebuilder:addmodule) |  Adds a module to your core instance |
| [removeModule](#corebuilder:removemodule) | Removes a module from your core instance |
| [build](#corebuilder:build) | 'builds' your core instance. Can only be used once per core instance. You can still add and remove modules after `build`ing  |
| [Cleanup](#corebuilder:cleanup) | The cleanup function for your specific core. Typically you should use this in place of the main cleanup function.        |
| [registerEvent](#corebuilder:registerevent) | Registers 'interest' in a CC:Tweaked event, and will run the given function whenever one occurs. |
| [relinquishEvent](#corebuilder:relinquishevent) | Removes stated interest in an event, stopping it's function from running. |
| [queueTimer](#corebuilder:queuetimer) | Queues a timer and runs it's callback function when it elapses. |
|[deprecateFunction](#corebuilder:deprecatefunction) | Deprecates a function; **NYI** |
| [createHook](#corebuilder:createhook) | Creates a `hook`, which is one of our most robust and extensible methods for interacting with outside sources |




> A note:
> 
> All coreBuilder functions return `self`! Keep this in mind since it's what allows for the method chaining previously mentioned.

### coreBuilder:new() {#corebuilder:new}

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
### coreBuilder:addModule(module) {#corebuilder:addmodule}

adds a module to your core instance. This is **crucial** to allowing your module to function as intended, since it won't be included in updates without it. (nor will it get it's `init` or it's `cleanup`)


#### Parameters

1. table
	- The table given when you `require` a module.  

#### Returns

1. self

#### Throws

- If table given doesn't contain a module definition    
- If no module is given.
- ~~If you're too mean to it. This *IS* rare. but it's a well documented edge case.~~

#### Usage

```lua
	local core = bedrockCore.coreBuilder:new():addModule(bedrockInput)
```

### coreBuilder:removeModule(module) {#corebuilder:removemodule}

Removes the provided module by checking names together. It will try to remove the first module with a matching name to the module provided.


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

- If table given doesn't contain a module definition    
- If no module is given.

#### Usage

```lua
-- This does nothing, but you can do it!
	local core = bedrockCore.coreBuilder:new():addModule(bedrockInput):removeModule(bedrockInput)
```

### coreBuilder:build() {#corebuilder:build}

Builds a core into its running state. It's a one way operation that runs all the `Init` function defined in each of your added modules, and check for missing dependencies. Along with allowing your core's modules to have their `Main`s called every frame. However it does also increase scrutiny on your core instance. After building your core instance, it will now be subject to dependency checking whenever a module is added or removed. 


#### Parameters

- none 

#### Returns

- none

#### Usage

```lua
	local core = bedrockCore.coreBuilder:new():addModule(bedrockInput):build()
```