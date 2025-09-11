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