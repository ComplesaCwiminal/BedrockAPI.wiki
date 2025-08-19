## Making your first project.

BedrockAPI is a powerful tool for complex applications and rich experiences, but as a result it can be hard to quickly dive into. Making your first application can be daunting, and learning about complex topics like the difference between a conventional style project or a module project is likely too much to start with for many. That being said, for this project we'll be making an conventional style project, and since I know that probably doesn't mean much to you, I'll explain more about what that entails as we continue.

### What are the differences between the two project types?

There are many differences between the two project types, but the most important is that they're made for completely different use cases. A conventional style project is what you'll likely be using if you're making applications or user tools as a developer, but on the other hand, a module style project is what you'd likely want to use if you were making a complex API that needs Bedrock's structure.  

### Why does this guide choose a conventional project style?

A conventional project style is the more common use case for many developers. It's also a more flexible approach, allowing you to declare how Bedrock works for you and what you want to use it for. You have more control and this method is more useful for user facing projects.

## Getting started.  

Before you can begin writing code you'll need several things. Most of these will likely feel like a given to many who are familiar with programming, but it's useful to mention them because those inexperienced will benefit from explicit advice, and even if you're experienced going over it from writing may help you remember what you'd otherwise forget.

#### What you'll need  

- A text editor or IDE (such as Visual Studio, or VSCode)
- Bedrock Modules:
        - Bedrock Core
        - Bedrock Graphics
        - Bedrock Input
- 2 KB of free space (after the modules are installed)

#### Setting up Bedrock  

In order to set up Bedrock you'll likely want to set things up in the following manner. While this isn't an absolute requirement, and I won't force you, the following steps in the guide may not work as written without you following this setup.

#### Setup Steps

1. Create the folder BedrockAPI in your root directory (`/`)  
        - You can go to your root directory by just running `cd /`
        - Then you can do this by running `mkdir BedrockAPI/` in the above directory.
        - Afterwards run `cd BedrockAPI/` to move into the directory
        - Lastly you can simply drag and drop your files into the folder to copy them over.

2. Create your program file within your IDE  
        - We'll be calling our file `BasicProject.lua`, but you can give it any name you want.
        - We'll come back to the file's contents in a second.
3. Verify your installation
        - This step is more abstract, but if `require("BedrockAPI.BedrockCore")` errors  when run within lua, then the installation has failed.

### Writing your program

In order to use any API in both Lua and CC:Tweaked, you'll need to write some code to interface with it. This is something you cannot get around, and is a Lua enforced requirement. Luckily it's pretty simple, especially since we already know the modules we'll be using.  

#### Writing the header pieces.

To `require` any bedrock module:

```lua
local YOURNAME = require("BedrockAPI.YOURMODULENAME")
```

`require`ing our specific bedrock modules:

```lua
local bedrockCore = require("BedrockAPI.BedrockCore")
local bedrockInput = require("BedrockAPI.BedrockInput")
local bedrockGraphics = require("BedrockAPI.BedrockGraphics")
```

BedrockAPI in specific also has a few extra lines you'll need to get started.

You'll need to make a new core instance, which you'll use to control your other modules life cycles.

```lua
-- You'd use this to create a new core instance. Every project should only have one
local coreInstance = bedrockCore.coreBuilder:new()
```

If you want to use the modules you've `require`d then you'll also need to add them to your core instance with the following

```lua
coreInstance:addModule(YOURNAME)
```

or for our case, we'll just do this:

```lua
-- You don't need to add core, since it adds itself.
coreInstance:addModule(bedrockInput):addModule(bedrockGraphics)
```

This can be compacted into the following line: 

```lua
local coreInstance = bedrockCore.coreBuilder:new():addModule(bedrockInput):addModule(bedrockGraphics)
```

Afterwards, you 'build' your core with `coreInstance:build()` to declare that it's ready, and to start checking dependencies.

Here's how our code should look at this point in the project:

```lua
    local bedrockCore = require("BedrockAPI.BedrockCore")
    local bedrockInput = require("BedrockAPI.BedrockInput")
    local bedrockGraphics = require("BedrockAPI.BedrockGraphics")

    -- Add your modules to your core instance
    local coreInstance = bedrockCore.coreBuilder:new():addModule(bedrockInput):addModule(bedrockGraphics)

    -- build your core so it'll be run in the update loop
    coreInstance:build()
```

#### Writing the footer content.

To start we'll need to create the `main` function, however it's just a bit too soon to do anything with it, since we need to write the footer, first. So for now just create with the following line:

```lua
local function main()

end
```

Now we can really start on the footer. The footer itself is a very simple piece of code, but the 'why' behind it is a bit more complex, so I'll guide you through it in pieces.

To start bedrockAPI cannot function without it's tick function `bedrockCore.Tick()`, but it's got a major unfixable flaw. It is blocking (and also misnamed, sorry), so if you want to use it in a useful way, you're going to need to use the `parallel` library. In order to be able to run two (or more) functions at once.
You can do this with the following line:

```lua
-- main is for your own logic, and tick is for Bedrock's logic.
parallel.waitForAny(main, bedrockCore.Tick)
```

Now there's an important concept I have to explain to you, that isn't a common concern in Lua or in CC:Tweaked. Memory management. If you aren't careful a core can linger after your program ends leading to all sorts of bugs that are incredibly difficult to figure out. Now in most cases it is simple to handle BedrockAPI's memory. Just after you're done with your program (eg. after the `parallel` block) run this line:

```lua
    -- Make sure to cleanup your core to avoid resource leaks
    coreInstance:Cleanup()
```

Now if you followed our guide correctly, you technically have a functional BedrockAPI program, however it doesn't do anything just yet. What you should have is this:

```lua
    local bedrockCore = require("BedrockAPI.BedrockCore")
    local bedrockInput = require("BedrockAPI.BedrockInput")
    local bedrockGraphics = require("BedrockAPI.BedrockGraphics")

    -- Add your modules to your core instance
    local coreInstance = bedrockCore.coreBuilder:new():addModule(bedrockInput):addModule(bedrockGraphics)

    -- build your core so it'll be run in the update loop
    coreInstance:build()

    -- Your own main function. When it completes your program is over
    local function main()
    end

    -- main is for your own logic, and tick is for Bedrock's logic.
    parallel.waitForAny(main, bedrockCore.Tick)

    -- Make sure to cleanup your core to avoid resource leaks
    coreInstance:Cleanup()

```

#### The bread and butter. The Main function.

We should now start on the main function, since without it we'll struggle to ever get anything ever displayed. (while also using Bedrock's features)  
In order to do anything graphical you'll likely want to wrap a monitor or terminal. Bedrock Input (which should actually be called I/O) luckily provides a convenient way to access peripherals. While CC:Tweaked has some peripheral capabilities, our peripherals are superior due to their use of callbacks, and their easily mutable shared state.

Things will start speeding up from here on. Since we'll need to introduce many different pieces of Bedrock.

We'll be using a generic display peripheral. It supports pretty much all display peripherals from the term to printers. Today we'll just be using the term since it's the most versatile.

```lua
-- Create a monitor to render to; Set term to a wrapped peripheral for another monitor
local monitor = bedrockInput.GetGenericDisplayPeripheral(term)
```

Now you'll be introduced to something you'd recognize if you've ever done web development. We will be creating a DOM (document object model), however unlike a conventional DOM, this is not designed for interaction. It's another misnomer that appeared over the course of development, again, I'm sorry, however it does still share plenty in common with a DOM. To create a DOM, you need to instantiate it with `bedrockGraphics.domBuilder:new()`, then set the monitor it displays to with `addMonitor(monitor)`, the full line would be:  

```lua
-- Create a new DOM to render to and set the monitor 
local DOM = bedrockGraphics.domBuilder:new():addMonitor(monitor)
```

After you're going to want to create a new object to show a simple hello world message. Objects like this are referred to as `gObject`s, and the modification functions we'll be using are, `setPosition(X,Y,Z)`, `setText(Text)`, and finally we'll be using `setStyle(Name, Value)`. Set style is a little special, being capable of setting any style attached to the `gObject`, and in this case we'll be using it to set the text align, since by default it is set to centered.  

Creating a `gObject` is simple. We'll do it like this here. Keep in mind you need to parent it to the DOM, or else it will never render.

It's important to note that we don't clear the screen every frame. You can do that yourself or I'll go into a simple solution that I recommend.

```lua
-- A Hello World Object! Make sure it's on the DOM
local hello = bedrockGraphics.objectBase:new():setParent(DOM)
```

Now we need to set it's style. We'll do that like this.

```lua
-- Set it's position and text align, then it's hello world!
hello:setPosition(1,1):setStyle("textAlign", "topleft"):setText("Hello World!")
```

You now have an object that says "Hello World!", but I should note. Since nothing stops the programming from just finishing, and clearing itself up, so you'd struggle quite a lot to see that result.

So we'll fix that!

First for clarity, we'll just make another visual object. That's simple enough, as you can set it up in a largely similar way, like this:

```lua
-- Methods can be chained infinitely. 
bedrockGraphics.objectBase:new():setPosition(1,monitor.height):setStyle("textAlign", "topleft"):setText("Press any key to continue"):setParent(DOM)
```

Since that's only a visual element, we'll wait for a key press with `os.pullevent`. While Bedrock has it's own event system, we want to use this one specifically because of its blocking flaw.

```lua
os.pullEvent("key") -- Base CC event pull because it's blocking.
```

Lastly, we'll make a quick background object to make sure the frame is 'cleared' every frame. With everything we've learned so far it's a very simple task. We'll set the color of this one to black (`0`):

```lua
-- Z can be any number. It's just a sorting number. -9999 like this should be the background, unless you set a number lower.
bedrockGraphics.objectBase:new():setPosition(1,monitor.height):setSize(monitor.width, monitor.height, -9999):setBackgroundColor(0):setParent(DOM)
```

Put this block just after making your DOM. It's not a needed block, but it'll make expansion easier in many places.

After all of this your project should more or less look like this:

```lua
    local bedrockCore = require("BedrockAPI.BedrockCore")
    local bedrockInput = require("BedrockAPI.BedrockInput")
    local bedrockGraphics = require("BedrockAPI.BedrockGraphics")

    -- Add your modules to your core instance
    local coreInstance = bedrockCore.coreBuilder:new():addModule(bedrockInput):addModule(bedrockGraphics)

    -- build your core so it'll be run in the update loop
    coreInstance:build()

    -- Your own main function. When it completes your program is over
    local function main()
        -- Create a monitor to render to; Set term to a wrapped peripheral for another monitor
        local monitor = bedrockInput.GetGenericDisplayPeripheral(term)

        -- Create a new DOM to render to and set the monitor 
        local DOM = bedrockGraphics.domBuilder:new():addMonitor(monitor)
        
        -- A background object to stop buffer bleed.
        bedrockGraphics.objectBase:new():setPosition(1,monitor.height):setSize(monitor.width, monitor.height, -9999):setBackgroundColor(0):setParent(DOM)

        -- A Hello World Object! Make sure it's on the DOM
        local hello = bedrockGraphics.objectBase:new():setParent(DOM)

        -- Set it's position and text align, then it's hello world!
        hello:setPosition(1,1):setStyle("textAlign", "topleft"):setText("Hello World!")

        -- Methods can be chained infinitely.
        bedrockGraphics.objectBase:new():setPosition(1,monitor.height):setStyle("textAlign", "topleft"):setText("Press any key to continue"):setParent(DOM)
        os.pullEvent("key") -- Base CC event pull because it's blocking.
    end

    -- main is for your own logic, and tick is for Bedrock's logic.
    parallel.waitForAny(main, bedrockCore.Tick)

    -- Make sure to cleanup your core to avoid resource leaks
    coreInstance:Cleanup()

```

### Copying Over, and Running Your program.

In CC:Tweaked, you're going to want to navigate back to your root folder (`/`), by running the same `cd /` as you did before, and like you did with the modules, you can just drag and drop your files. Now that the file is on your pc, you can just run your file by typing its name, which, in our case, is `BasicProject`.

#### Whats the expected result?

The expected result from this program is simple.  
On the top left of your screen should be 'Hello World!', and the bottom left should contain, 'Press any key to continue'. The program should end once any button was pressed.

### Final Thoughts.

This is a simple, yet effective teaching program showcasing a simple Hello World. We did it this way in order to show off as many concepts as possible quickly, and hopefully without being overwhelming. While there are plenty of more advanced concepts that you could leverage, this project only aims to show off the basic functions any program will likely need to be effective.
