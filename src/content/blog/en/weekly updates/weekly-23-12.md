---
title: "Weekly #02 — 23/12"
pubDate: 2026-12-23T17:21:00-03:00
# updatedDate: 2026-12-13T00:00:00-03:00
category: "weekly-updates"
description: "Prom, phone coming back, and dying again"
tldr: "it was going well until everything went wrong"
draft: true
tags: ["prom", "goodbyes", "email"]
series: "Weekly Notes"
seriesOrder: 2
featured: true
mood: "stressed + sad + something i don't know"
listeningTo: "A Escrava Isaura - Lupe de Lupe"
externalLinks:
  - label: "Nowboxd"
    url: "https://github.com/bagi-sh/nowboxd"
  - label: "404media article"
    url: "https://www.404media.co/manifestos-fear-and-loser-thinking-inside-protons-ai-reckoning/"
  - label: "Now Listening Post"
    url: "https://bagi.dev.br/en/blog/general/now-listening/"
---

hey, it's me again, hope you're doing well cause i'm not. this post is late, btw, cause i was expecting to post it after my prom party, which was yesterday.

maybe you're asking now "how are you feeling?", "sad after finishing school?", "happy to be an adult now?" or something like that (or maybe not, you might not even care about it), but honestly i can't answer any of these questions.

let's start from the beginning. first of all, just 1 or 2 days after the last weekly update, my phone came back, and then i finally bought the domain that the website now lives under (`bagi.dev.br`, which i think is a pretty cool domain name btw), and if you're asking yourself this, yes, i _did have_ the money to get my phone fixed.

## Email services

anyway, after buying the domain, i thought that now i wanted to have an email under it (like those short corporate emails, e.g. `contact@bagi.dev.br`), but as someone who grew up on the internet, i have many emails (and i'm not proud of it) and i needed to truly organize it all. as you can see on my website, i'm now using proton as my main email, but i still have at least four more gmails. organizing everything will be a mess, and i'm too lazy

but since i already use a password manager, i thought it wouldn't take that long or be difficult, but i haven't done it anyway cause my phone died again (i'll get there soon)

and btw, are you guys seeing what's going on with proton (the email, not the proton from valve) lately? its CEO, Andy Yen, is going crazy like any other tech company CEO. that one article by 404media about him is making me trust its services less, but it also made me realize that literally all email services suck. anyways, it looks like Andy Yen is being very... mad with its employees about AI using. He even said that them should ignore cryptography pentests (which btw is some of the few deferences of proton from other services, but even on this, tutamail is going better)

i was trying to search for some other option instead of proton mail to use, thought about tuta mail, mailbox.org, etc. and bro, why is proton the only one that has BRL prices? like, my main goal is not using a big tech email service and getting my own domain on email, but this is getting hard, maybe i'll have to keep using proton even with these red flags. maybe i'll make another post about this situation too

## Nowboxd

remember when i made the post about the [Now Listening issue?](https://bagi.dev.br/en/blog/general/now-listening/) <- (clickable text btw, but it's white, i don't know why) so, the first version is finally working, and i called it nowboxd, cause it submits now listening stats from rockbox and it's a daemon (very creative name, btw). the file descriptor strategy i described in the other post didn't completely work either, cause rockbox stores like 4 of them, for the next tracks too, and it's not possible to know which one is now playing by only reading `/proc/{pid}/fd`, so i needed to use a dumpsys thing to read notifications and then, through the notification, it knows which fd to open and read the rest of the metadata. it's cool, i could even make a post about it too, but i still owe you guys a few other posts so i'm feeling too lazy (i need a to-do list for this thing)

this project turned out really cool, cause i'm actually using it (and being the only one btw) and now the now listening widget on the website header will be more active. and talking about activities, now the discord one can come back when i'm using the player, just like the spotify one — for now it isn't, cause the vencord music stats plugin based on listenbrainz is pretty mediocre, it keeps bugging out. luckily for me, i already have a project about discord activities that i might use to make my own (btw, discord phoenix looks really cool)

and only now i realized why listenbrainz isn't calculating my stats — actually it's not calculating anyone's. it looks like they're having a hard time doing a huge refactor cause their user numbers grew really fast. i hope they're doing well, i can kinda imagine what they're going through reading the details in their post, not complaining about them anymore

## Prom party

i was making a post just about my graduation, the prom party, and the last 3 years, but it'll take me a while to finish, i have a lot to say. but the prom party itself was pretty fun. it was simple, like, i just wore a cool suit, got my diploma, shook hands with some of my teachers (almost all of them), and talked to everyone around. i also did my nails to match my tie (wine red was the party color/theme).

i don't have much to say about the prom party itself without bringing up past stuff, so i'll leave that for another post, but i also don't know how to feel — i'm kinda nostalgic, worried, and all this stuff that you feel when you're a teenager who just finished school. i'll try not to think only about the bad things, at least.

and bro, yesterday, right after the party, when i got home, i tried to charge my phone and it just didn't work... now i'm without it again. i promise you it was working just yesterday morning :(

now, because of the christmas and new year's holidays, i'll probably only be able to get it fixed in january, which is very sad.

anyway, i think that's all for this week, see you soon, bye

<small>off topic but yall mind if i laugh with "kkkkk" on these posts? "lol" is like league of legends and "lmao" is just like limão (lemon), it is ridiculous though (don't even get me started on "HAHAHA")</small>
