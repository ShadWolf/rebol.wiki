Welcome to the rebol v3 wiki!

## Who makes rebol v3?
Carl Sassenrath(initial progress), Alphé Salas (this intent to set rebol on the right tracks), Rebol Comunity (continuity to develop this right tracks). If you want your name to a list tell me.

## Why rebol v3 and not r3?

Rebol is REBOL whatever version it will. Rebol v3 has a big difference with rebol v2 the host /lib system which I hate, which apported nothing concretly.

## What is the right track?

Well let's ask this question to nodejs and python. Do a package manager (rebol v2 almost had with rebol/desktop and rebol.org) like npm or pip and orient for serving web page. make it easy to start a "web app" project using your package manager ...

Can rebol do that ? well yes rebol was almost doing 15 years ago what does npm and pip today. 

Main problem of rebol v2 was Carl Sassenrath constantly deluted REBOL into side modules (rebcode, Agg, etc..) more we had new possibilities in rebol v2 less we had portability. So being portable to 40 plateforms was in reality a great joke.

But since r3 is out and in public domain. We can see that little has been done to make rebol stronger. All the work around rebol wasn't done to make rebol stronger but to make author claim as their own Carl Sassenrath work.

What I liked most in r3 was the brand new debugging system.

I don't want a rebol that is this tiny  swiss knife, able to do everything with less code and less possibilities... I want rebol core to evolve only when absolutly needed. I want people to be able to get extensions like VID(Visual Interface Dialect) through the rebol integrated package manager and that to be automated. Let's explain this point more accuratly. I want to download rebol v3 (gitcomunity version shadwolf)
then you do rebol http://github.com/ShadWolf/rebscripts/viva-rebol.r and bam on your screen you see the viva-rebol IDE ready to start your brand new project. I want viva-rebol to evolve, I want the VID to evolve I want rebol to evolve in their separate way at their own pace without having to recompile rebol or force the users to recompile rebol. I want to be able to do rebol start-webpage and rebol to create a new project for distributing web pages in angular, react, or even rebol based framework, to plug to whatever database of your choosing.

I want rebol to be used massively, I want people to apport massively. I want people to code in rebol and not spend their times coding C stuff to bring this peace of small functionality into rebol VM which could have been done using parse.
  

## What to expect from this work?

Strong core, no more host/lib.  
Strong package manager (ever expending, ever evolving packages)
Portability (windows, linux, macOS, android?)

Documentations Develop (to be able to add things in rebol core)
External C lib system ( yet to be designed)

## Donations and future

Donations should go to Carl Sassenrath (rebol.com) which I don't have at the moment a donation mean to give you in order for you to send  your donations to him. E-mail him for that.

Future is uncertain and knowing rebol "volatile" community if Carl Sassenrath come some day with a r4 all this current effort will be abandonned and people will focus on the next rebol version. Hoping that Carl will give what people want and wait for.

As my own needs? I want a rebol that progress. I want a rebol that is rebol. I want rebol to be strong at what it is a meta language and the messaging language. I want to be able to do in rebol what I can do with java/Spring ecosystem or django/react ecosystem.

I hope this work will create a great community, to renew interest for rebol and whatever Carl comes with we will have two main branch one rebol community driven and one rebol reboltech driven. Like we can have in JAVA with openJDK and oracle JDK. Were they emulate each other they seek to have interrest on their own and strong compatibilities.

 





