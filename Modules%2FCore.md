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
| [AddSharedValue](#addsharedvalue)       |                                                           |
| [RemoveSharedValue](#removesharedvalue) |                                                           |
| [GetSharedValue](#getsharedvalue)       |                                                           |
| [ModifySharedValue](#modifysharedvalue) |                                                           |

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