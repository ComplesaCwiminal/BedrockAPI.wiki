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
| [moduleDefinition](#moduledefinition)  | table  | A table with a [standard format](Modules%2FModule-Overview), required for a module to be integrated into the core |
| [type](#type)                    		 | string | A constant in all bedrock modules; Reads "BedrockModule" |
| [users](#users)				     	 | table  |	A debugging value with little external use               |
| [coreBuilder](#corebuilder)		   	 | table  | A core builder. Seperate from Core, it's how instances are managed.|



<br></br>

> WARNING:  
>
> This function blocks **INDEFINITELY** 
>


### Tick {#tick}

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
### Cleanup {#cleanup}
A strongly protected (akin to that of `private` in other languages) cleanup function only allowed to be used by the first program to `require` us. It is rarely meant to be used over the core instance's cleanup function, but has it's uses in a bootstrapping use case.

#### Parameters
1. boolean
	- If true, we disallow shutdown. This is only intended for internal use; Be VERY careful with it.

#### Returns
- None

#### Usage

```lua
	bedrockCore.Cleanup()
```

### AddSharedValue {#addsharedvalue}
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
| onRead | self | computedValue(any) |

#### Usage

```lua
	local addedValue = bedrockCore.AddSharedValue(12, "ExampleItem")
```