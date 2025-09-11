## LabWare and it's Generic


Labware is a neat project that I sunk a lot of time into, but why did I do that?

I mean it's not like everyone's going around hacking each other all the time, and I mean even if they are it's not like most of them can get past many even simpler security measures. I mean you'd probably be right in that line of thinking. In ComputerCraft security through obscurity or even very basic security by design probably would've neutralized all attacks.


### So then, why?


Admittedly a large portion of it was I was curious. It's not public but a few months back I made a password system that was somewhat secure but even at the time I knew it was flawed, but even though I needed a break from cryptography for the time, it left a lingering curiosity in me.


After working on Bedrock for a bit and getting it into a state where it could be used I was left feeling a lack of motivation. I made the tool but I didn't have a use for it. I had a music player, but it was done and without working on another *massive* chunk of Bedrock I wouldn't be able to improve it. (BedrockUI) I couldn't just leave it behind though. It was still a really interesting problem set and I needed new ways to test Bedrock.


### The beginning


Initially I intended this to be a quick and dirty project. A smart home system for over the air and reliable management. Make some automations, and some scheduling, and it's done. Boom. Quick and dirty. So I started. Small idea but I continued and when it came to networking I realized a small issue that made things feel unstable.


**The issue?**


*How do I make sure my messages aren't tampered?*


My first solution was correct but simplified. I looked for encryption libraries, and eventually settled on the `~ecc.lua` library from [VeriCode](https://gist.github.com/MCJack123/7752c85918bcf23ada028abd615e8750). I removed the `~` symbol from it because it was annoying to me, and I was worried if lua would play strange with it. `~` is a pretty common special or escape character in places so I wanted to be safe.  

Now I'm not actually a security expert. I've been doing computing for years now and I know a lot of things, and my logic parsing is pretty good at this point, but cryptography is not something I'm trained in. Now that's fine, and actually something I planned for. It just so happens that ComputerCraft is the perfect sandbox for that. I mean I'm the only one who's likely to pen test my own project in reality so It's a mostly safe environment.


### The issue with encryption


Encryption is something LabWare still uses but it's not going to fix my previous issue on it's own. I realized a bit later that encryption only protects people from understanding your transmissions, not from just modifying it with no idea whats inside. That's still a threat, and encryption on it's own DOES NOT solve it.  

So what's the solution?


Once you have encryption in the solution is actually pretty easy. It's called a MAC (Message Authentication Code) and in our case we used the hash based version. (HMAC) It probably doesn't make inherent sense why a MAC is easy now that we're encrypted so I'll explain a bit about encryption's internals.


### Encryption's Foundations; Keys


Keys in computing are something you've probably interacted with before. Some of you may have noticed but basically everyone who's used a computer has used in some way shape and/or form. Keys have two components. Public and private. I won't go into too much detail but to set up encryption safely without causing security holes both sides need to send their public keys to each other. A public key is useless without a private key, and for encryption you combine your partners public key with your private key to make a shared secret.


If all is correct **NOBODY** else *in the world* will have the same shared secret as you... probably. It's statistically impossible (it varies but most have a 1 in 2^128 to 1 in 2^256 chance) but I don't know your luck. Which means that combining it with your message in a ***one way*** function and attaching that along with the original message creates a code that is probably impossible to forge 

### So that's it? We're done now, right?  

I'm sorry, but no. We know that our message is secret, and we know it's not modified but what if you just copy that message you heard, then play it again. If you know of when the Flipper Zero was on the news this is what they did. It's not hard to protect against this attack but this is also where you have more freedom to either make your design lean or expensive. Both work, but I think you'll agree that you'd prefer it lean. (Not all solutions should be lean in cybersec. So be aware)  

Okay, I know that's an issue, but how do you even fix it?

I can explain that! There are two things you can do to stop this kind of attack. The first type I would look into is a number used only one. (or nonce) It's just a random number that if you EVER see again. You reject the message. Make sure these numbers are big so that you don't see them again out of pure luck. Or remember them and never generate a number that you know you've sent.  
This does need care however, since if your NEXT number can be guessed than if they send a message with your number they guessed before you do then it'll treat it as real. 

The second one is iteration or sequence numbers.

Now this seems complicated but it's very simple. Just increment a number when you send or receive a message. Be aware that you shouldn't do this as your singular method for this kind of attack. Since it's so easy to guess and be correct, but one of the nicest things about security is that if you layer more different ideas together you usually get more security not less.

### How do I use sequence numbers?

That's actually simple. I just use it to make my memory footprint cheaper. Each nonce I make is 256 bits. Which isn't a lot on their own but if I'm tracking millions and millions of them I will run out of memory before I can even fix it. So I only track about 25 nonces. If you're outside of the sequence by a certain window (USE A WINDOW. NETWORKING ISN'T CONSISTENT) then we reject it so we only need enough nonces to fill that window and maybe a few extra for good luck.

### So security makes sense. Now are we done?

I wish; No we aren't done because not everyone wants to sneak in or find secrets. Some people just want to break things, and so we need to fortify against that. You've probably have heard of CloudFlare or DDOS attacks before, and you probably know those can take down sites for long periods of time. Those exist here too, so we need to protect against them.

### DOS? DDOS? What are those?

A DOS is just a DDOS with only one computer. They're simpler and easier to manage but don't forget to because they can easily be deadly to your poor server. There are plenty of ways to handle it but the simplest is rate limiting. Which just means you cut off or ignore anyone who's sending too many things for you to handle or just seems weird.

### Okay fine, rate limiting. How?

Rate limiting is a complex topic in LabWare but we'll start with the simplest. Just don't let people send messages faster than a specific rate. It's simple, it's easy, and it works more than I want to admit. Although it's not perfect so there's a bit more you need to do to be safe. For one. The easiest way to attack someone is through one computer, and in ComputerCraft it can be very effective.

How do you deal with that?

Simple. You track anyone who's ever connected. The messages they've sent recently, the amount of times you've seen them do something weird. How much or how little you trust them as a result.  
For our case this means if you send too many messages over the course of a minute you will get put in time out. You've probably heard of it before, and it just means you'll get ignored if you continue sending. Now we track how many times you've been in timeout and do two things.   
First when you get time out your recent messages gets halved. This is so after time out you can send messages again, but not as many. The more time outs you have. The less you can send. At the same time we also make your time out longer and longer as you get timed out more and more. 

### Why do you do this?

This is a bit complex. Most things like DoSes are actually accidental. Somebody makes something but realized they left an infinite loop in it somewhere. Foolish but an accident. We can't let their accident take us down with them, but we also know they won't do it again.

Other times though, it's purposeful, and they will do it again, and again... and again. So if they're cruel like that then they'll likely need to get more creative than just sending messages over and over and over again, and they'll struggle to iterate on it because every time they fail we get more suspicious.

### What if everything fails?

Yeah, sometimes that happens, but if everything else fails we have one last ace up our sleeves. It's called lockdown mode, or preservation mode. As a server you NEVER want to crash. **EVER**. So you need to avoid it at all costs. Here we use preservation mode as a last resort. Turn off all authentication steps, and even trusted clients will be prevented from doing anything but the bare minimum to prove themselves.

Ideally this should never come into play, but in the off chance it does. You'll be glad this exists because falling in battle exposes your users to so much more than just rolling up and hiding in your shell for a while.
 
### Expansion

I design all my toys to be as expandable as I can think to. From BedrockAPI as a microkernel and it's modules. To this and everything else. The labware server has functions to handle authenticated messages for easy expansion. You can prevalidate messages to check if they're yours then run a callback to do your action. Or circumvent my entire system. It's all up to you. I've set up the tools for sending and receiving authenticated messages in the leanest, most efficient package I can think of; So now it's up to you to compose these tools to make a whole. Or use it as I made it and make a smart home. That's cool, too.