## How TaterLib Came to be

Last year I started working on some basic mods, and inevitably found myself wanting to port them to different versions and different APIs. This process took hours of trial and error, branches, and oodles of commits to get an end result that sorta worked fine. While getting deeper into the modding scene I also noticed the sheer amount of forks of different projects. Backports, updated forks, ports to other mod loaders, you name it, but all the while it was a huge pain to find what you wanted if there wasn't a direct link to it. That experience shifted my overall mentality with how I was structuring my projects. I sat down and bit the bullet, trying to learn the ins and outs of Gradle subprojects, hours of trial and error until I finally had something usable. Albeit my process isn't perfect as I still need to unzip all the Jars and merge them with a bash script, it's leagues better than having an individual Jar per version per loader.

Over time working in my new setup, I began to see some different patterns in my code, and got to a point where I started abstracting things out and bringing it all down to plain Java, this gave birth to what I inevitably called TaterLib (I have a bit of a theme going).

## How TaterLib's Internals Work

With TaterLib I take those sweet ol' OOP concepts baked into the Java language and twist them to encapsulate modding APIs' objects and share them in common Java code. As an example I'll take an `ItemStack` and explain how it gets from the modding API down to common Java with no issues whatsoever.

In `...common.abstractions.item` there lives the interface `AbstractItemStack` that defines the common behavior of the `ItemStack` abstraction, defining methods that will alter the underlying object. `BukkitItemStack` implements `AbstractItemStack` and encapsulates Bukkit's native `ItemStack` class as a property, and every method defined in `AbstractItemStack` has a direct effect on that property.

I hope that makes sense, then again I find myself scratching my head looking sideways at my code. By now you must be asking "why didn't you just make some weird remapper that implements X API for B platform??", and to that I say: I honestly don't know how. In the end I thought it would offer a lot more compatibility just to create a library that abstracts everything down to a common codespace.

You also might be thinking to yourself "isn't this just what [Architectury](https://github.com/architectury) does?", and you'd be mostly correct, the differences being that TaterLib supports plugin APIs, only has one maintainer, and none of the pretty buildtools ~~yet~~.

## The Best Part

The cross-API event API. Yes you heard that right, this is my pride and joy with this project and allows me to do most of what I do. Before I had this implemented I'd have to write event listeners for every API and send all the objects down to the common logic. Now I just have event listeners defined in common Java that just get the abstracted objects delivered right to them.

I must admit, the current implementation needs some work, which is what I'm doing over on [this branch](https://github.com/p0t4t0sandwich/TaterLib/tree/event-rewrite) where I'm abstracting the events themselves down to common Java. I do think however, that I'll drop the `Abstract` prefix when I inevitably rewrite the project ~~again~~.

## The End Goal

Currently as it stands, this project in it's current form can abstract most of a projects logic (usually with some additions to the lib itself in the process). The last hurdle I need to get over are commands, since their implementations differ greatly from API to API. I'm sure there's some fancy way to use Brigadier to abstract commands in a common way, maybe I'll be able to do so once the lib is better fleshed out. Once that is accomplished all a project will need is it's common Java code and an entry-point for each platform, anything version dependent being abstracted into TaterLib (might think of a way to auto-generate those at some point for basic mods). Even the current implementation allows for tiny mods/plugins, and given that I write most of my stuff in a cross API manner now, the time invested into the lib has been worth it.