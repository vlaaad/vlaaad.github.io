---
layout: post
title: "History of Dice Heroes"
description: "From Android game 12 years ago to a web game today"
---

I always wanted to make games, I became a programmer to make games. Despite this, I only ever shipped a single game — Dice Heroes. I tried to make different games many times before and after. It's really puzzling how I always get annoyed or bored or disappointed with my creations. Almost always. Here is Dice Heroes:
![Dice Heroes Map](/assets/history-of-dice-heroes/map.png)

And here is its history:

# First month

12 years ago, I decided to join [an October challenge](https://www.gamedeveloper.com/business/ludum-dare-s-october-challenge-2012) to make a game, take it to market, and earn $1 from it. Somehow, this simple idea with a small scope clicked with me. At the time, I was reading Squidi's three hundred game mechanics catalogue, and got inspired by his [Dice Warriors idea](https://www.squidi.net/three/entry.php?id=115). Squidi's idea was slightly different than what I ended up doing, but I guess this is how game ideas are typically born. In 2014, I knew ActionScript and Java. Flash was on its way out, so I could realistically only do it for Android. I used [libgdx](https://libgdx.com/). At the time, it only really worked good on Desktop and Android.

Technically, I succefully completed the challenge: on the last day of October, I asked my colleague to test in-app purchases, and he made a successful payment. It immediately crashed the game. But I saw a clear path for this project to becoming a real thing!

# First quarter

First product version of Dice Heroes was released on Android on January 4th, 2014, several. Curiously, on the same date 4 years later, my daughter will be born. Thou I'm getting a bit ahead of myself. Initial version included just 2 classes, warriors and archers. It relied only on dice rolls — later versions would add class abilities with cooldowns, that allow avoiding randomness at some points.

![Dice Heroes Battle](/assets/history-of-dice-heroes/battle.png)

It was a real game that people somehow found, played and enjoyed!

# First year

Me and my then girflriend kept working on the game (she's an illustrator, and made all the graphics — [check out her stuff](https://sashakolesnik.com/)!). We added mages. We added multiplayer. We went abroad for the first time, and posted about Dice Heroes from Spain:

![Developers in Spain](/assets/history-of-dice-heroes/spain.png)

# First decade

Me and Sasha got married. We went on a honeymoon to Italy. We later did the calculations, and it turned out the money we spent on honeymoon is more or less equal to the money we earned from Dice Heroes. We completed the game — added shamans, clerics, and a climatic boss battle. My best friend did the music theme. Finally, we open sourced it. Here is a historical about page with us and our cat: 

![About page with a cat](/assets/history-of-dice-heroes/about.png)

Then we tried making more games, but somehow I kept getting bored or disappointed with all the prototypes. Then even more life happened, and all game stuff went into background for a while: we got a kid, and we moved from Russia to Sweden. So much stuff happened!

# These days (obligatory — and cool! — ai mention)

Dice Heroes got removed from Google Play store because I had to have a valid payment method, but the Play Store account was bound to Russia, and due to Russia's terrible war on Ukraine Google stopped any payments to Russian developer accounts. At this point, the game didn't get any updates for almost 10 years. I think I could transfer the game to a Sweden-based account, but I didn't. I guess I moved on from it. I thought the game was fun, but limited due to being Android-only. Besides, the markets changed significantly...

But then the agentic era came! I kept prototyping various games, still not releasing anything. I guess that's why I decided to get back to Dice Heroes. What is your secret? How is it possible that I can release you, but nothing else?..

I had this idea to port Dice Heroes to [Defold](https://defold.com/). This game engine is perfect for starting on the web, while making it easy to port the game elsewhere. I also work on it, BTW. So I guess I'm biased.

So, I set up the agent with a goal of a 1-to-1 port of Dice Heroes to Defold. Since it could run both games together on the same machine, could make screenshots and synthesizes inputs, it was a really smooth sailing. Except, I guess, with the part where "1-to-1" was treated to literally. Freaking genies, always do what they are told... Anyway, I had to stop it at some point where it was really leaning into a proper 1-to-1 porting such as:
- porting LibGDX's particlefx system instead of using Defold's
- porting java hashing to ensure that values taken from an unordered hash map and then shuffled give the exact same result (this is how random drop was set up on the level)

Heh.

In addition to ai port, we added a new game mode, and also had to do some other changes:

![Before and After](/assets/history-of-dice-heroes/before-and-after.jpg)

So, now, just a few weeks ago, I released [a web version of Dice Heroes](https://dice.vlaaad.dev)! Check it out!

# More fun with AI

Original Dice Heroes used a lot of google functionality that I had to reimplement myself, such as payments, accounts, multiplayer matchmaking/networking. Yeah, it was easy to port. It was also ez pz to make a level editor to add a dungeon mode to the game. But I also wanted to share how I made an amazing bot for multiplayer! Because you see, not many people know about the web version of the game, so the chances of finding a real player to play against in a multiplayer mode right now are pretty slim. So I wanted to make a bot that plays better then what I have in the main campaign. But how? I could ask the agent to write a better bot code, but instead... I tried to make it **train a neural network** to play Dice Heroes! I know nothing about this stuff, so it's like magic to me. But it worked!

I had to do a lot of back and forwth, we changed architecture a couple of times. And we had to iterate on inputs, since initial implementations didn't provide enough info to the bot for it to make good decisions in some situations. Like, sometimes it didn't know why it had to pick a die, it just had to do it... But now it's just great! Very fun and tough to play against! It uses transformer architecture! I don't quite know what it means, but I heard it powers LLMs that we all torture these days! It's small, just 40k params, which added 145kb to the build size. I trained it on my laptop. Fun stuff. Didn't know I would ever be able to do such things.

# Conclusion

Not sure what's the lesson here. Perhaps I should try to set a goal of releasing something fun instead of prototyping something fun...