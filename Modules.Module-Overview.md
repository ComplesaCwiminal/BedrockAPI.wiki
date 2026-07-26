## The Basics of Modules

In Bedrock API a module is a core loadable chunk of code with a simple predefined pattern. It's an abstract pattern, but it's also very powerful as a result. Modules can be used for almost anything, from largely internal computations like graphics, or user driven madness like I/O.

### The foundation

Every Module has 6 required things before you can start working. They are as follows:

- The module Name
- Init function
- Main function
- Cleanup function
- Your Type (BedrockModule)
- A module definition

### Module Definitions {#moduledef}

A module definition is something you must return as a part of whatever table you `return` at the end of your API. The basic form for this would be as follows:

 ```lua
{
    type = "BedrockModule",
    moduleDefinition = {
            moduleName = "NAME",
            Init = init,
            Main = main,
            Cleanup = cleanup,
            OnModuleChange = onModuleChange,
            events = {
            },
            dependencies = {
                requirements = {
                },
                optional = {

                },
                conflicts = {

                }
            },
            requirementWhitelist = nil,
            requirementBlacklist = nil,
            version = "VERSION"
    }

}
```  

It seems daunting, I know, but the format is much simpler than I can persuade you to believe. We'll start with the most complex part of my example, as I believe it'll quickly quell any fears you may have.  

### Dependencies  

Dependencies are a very robust and extensible system that you can use when making a module for bedrock. They have 3 different categories that'll you'll want to make extensive use of unless you want your own 'dependency hell'. We use a versioning method called semantic versioning. If you don't know what that is then I'd recommend looking it up by name, or using **"0.0.0"** as your version. Now defining a dependency is done with the following piece of code in the category you need it in:

```lua
    { 
        moduleName = "NAME",
        version = "VERSION",
        operand = ">="
    }
```

#### What these pieces mean  

- Module Name
        - The name of the module you're looking for
- Version
        - The version of the module you're looking for, using semantic versioning. (or pick any version with the wildcard of '*', which will allow any version to pass)
- Operand
        - The operation you need to do to for it to be a success (eg. >, <, =, ==, >=, <=)

### Requirement Whitelist and Blacklist

The requirement whitelist and blacklists are rather similar to what we've already been talking about,
however, they have a twist. They control how the dependencies we talked about can effect you. For example, if you don't want modules to be able to require you, you could write something like:

```lua
        requirementBlacklist = "*",
```

This is because in code '*' is a symbol called the wildcard symbol. When used like you see above it
means "match anything", and for a blacklist if you match anything you're saying to blacklist everything.
To further extend this if you only wanted to blacklist a few items you'd instead write something like

```lua
        requirementBlacklist = {
                moduleA = true, -- You can use
                moduleB = true,   -- Any module you want
                moduleC = true,     -- As long as you know it's name!
        }
```

You see? Just add it as the 'key' in the blacklist list and it'll be blacklisted. To use the whitelist
works the same way! Although if there is no whitelist then it'll be ignored and it will skip whitelisting. Blacklisting does this, too, but you wouldn't notice it.

### Events

Events are complex in their own way, but can be quickly explained. They are similar to events as they pertain to Computer Craft, however unlike Computer Craft, we give out events to anyone interested. Events can be declared in two main ways

#### 1.) Module Definition

Using a module definition to declare events can be done using the following pattern

```lua

{
    eventName = "NAME",
    eventFunction = FUNCTION
},

```

#### 2.) Explicit Core Registration

The core can be used to register an event after you obtain one from your init function. This is primarily used for event registrations that you cannot predict beforehand. I'll go more into detail into this later.

### Lifecycle functions

Your life cycle functions such as init, main, and cleanup in your module definition need to have their own functions within your module. (or outside. I don't judge) Each one of these functions is special, and some come with special parameters.

Init:  
Is called once during the modules addition or when the core is 'built'. Comes with 2 parameters.  

- Modules
        - a table with the requested modules from your module definition. They are indexed by their module name.
- Core
        - The core that your module is attached to. Use in place of the Core module.  

Main:  
Is called every tick or at a defined rate.

- DeltaTime
        - The time between ticks. This is not accurate to the time it took your main to 'tick', just how long it took for the last frame to push.  

Cleanup:
Called just before your core shuts down, and is used to release whatever assets you may have used.

### Other Module Definition Things

- Run Rate
        - The delay (in ms) between your main function being called. Setting this too low could cause your computer to freeze, or otherwise lose responsiveness.
- Priority
        - An older and worse version of run rate. Decides how many times you'll run per update cycle. It is planned to be reworked as a security mechanism against abuse.
- OnModuleChange
        - An optional thing that will allow you to detect if your modules change during runtime. If you have `optional`s then you'll likely want to set this to a function.

### Final notes

Anything past what is defined here is completely up to your specific design needs. This is just the requirements, but there are several other largely useful features you may find useful in other places. There are several other safety and security mechanisms that you'll likely want to use over many conventional Lua techniques like global tables, however they aren't strictly necessary for your module to function and are up to your own discretion to use.

Oh and please remember to `return` your module definition at the end of your script, or else we can't use it.