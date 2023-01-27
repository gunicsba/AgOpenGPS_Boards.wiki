# Here, we'll discuss how to network your tablet and your Teensy, so they can talk to each other

## Topics to cover

### An introduction to networking

(Needs pictures, I know this is wordy AF at the moment)

Perhaps instead of all this, just have a "look, just do this will you" guide.



### aye, forget all this below, too wordy - will just do a simple guide instead (lansalot)

***


OK, so, you have more than 1 device and you'd like them to talk to each other? Sounds like you need some sort of network, and for that you'll need IP addresses and subnets gateways and... ah right, that's already sounding complicated. Let's try this another way.

We'll take your house as an example. Thanks to the walls, your house is a defined area that separates the inside and the outside world. And your house is further sub-divided into rooms. Let's say you're having a party, and there's 50 people round, and they're scattered in various rooms. Bob and Alice would like to talk to each other, in private, without straining to hear each other. So they do what anyone would do - they make sure they're in the same room where they can hear each other easily, and without having to wait their turn to talk among the noise of all the other people speaking in the rooms they aren't in.

Bob and Alice have joined something similar to, in networking terms, a subnet. If you imagine the whole house as being an unruly network (of people) all shouting to try and be heard, then computers work the same way - they have something to say, but sometimes not everyone needs to hear it. And also, they don't want to have to wait their turn to talk among hundreds of other computers who they aren't interested in. The people in the kitchen (one subnet) are unlikely to be engaging in the discussion that's going on in the front room (another subnet), and vice versa.

Let's imagine there's 10 people in the front room, if Bob just starts talking - or broadcasting - then Alice might not be aware that Bob is directly trying to converse with her, and she may well ignore him. So, he addresses her directly, "hey Alice, how are you enjoying the party?". She replies "Well Bob, the punch sucks and my feet ache".

So, going back to computers for a minute, we can see that if your tablet (Bob) wants to speak to your AgIO board (Alice), then they need to be in the same room, or subnet. And they have to have an address there too that clearly identifies them as being in the same room. Unlike people's names, computers addresses have to be unique, and we call these "IP Addresses".

But what if they're not in the same subnet? Then what happens? Back to the party - Bob is gone thru to the kitchen, shutting the door behind him and he's inspecting the punch. Alice would like to tell Bob about the clown at work, but he's not there. She can't just start talking - he won't hear her - and thanks to that shut door, there's now a clear delineation between the room she's in, and the room Bob's in. They're in "different subnets", in effect, and thanks to that door again, she has no route to speak to him. The route to Bob is simple, she opens the door, enters, and continues her conversation. She has more punch, leading Bob to suspect she was lying about it being bad.

Bob is still Bob, and Alice is still Alice - their identities haven't changed. But in computer terms, if you were to take a computer from one subnet and relocate it to another, it would likely have a different "IP address". And if there's no route from one subnet to another, then they just can't talk to each other.

At home, your laptop will be allocated a unique (within your house, not within the entire world) IP address from (most likely) your internet router. How that happens isn't very important, but what is is that uniqueness - you can't have two devices (TV, laptops, phones, xbox etc) in the same subnet with the same IP address, so your router keeps track of which device has been allocated what. Within your house, your router watches over your private network.

So let's suppose you're on your laptop, at home, with your unique address - sure, you can chat to the other devices in your house easily enough, but what happens if you want to visit a website to find out about some awesome free Autosteer project you've heard about? Your laptop has no idea how to get to the website for it, but the router says "well, I don't know either really, I don't see this website within your house, it's not on one of my private networks - so I'll send your request out this way, what's known as the DEFAULT GATEWAY, and someone at your internet provider will forward the request on. They'll get a response and I'll hand it back to you". If you take the laptop to a coffee shop, the router there will likely hand you a completely different (or possibly even exactly the same - it allocates from a known private range) and when you visit the AgOpenGPS page, it'll go "well, it's not in the coffee shop, out the default gateway we go!".

Woah.. how can the addresses be the same? You said they had to be unique? And that's right, they do - for simplicity, out on the internet, let's just say that everyone out there is on a unique IP address. But your house, and the coffee shop, have your own private networks, or subnets, that they manage.

So what does a typical private subnet look like? Well, most likely, your home router manages what's known as a Class C network. What that is isn't really important here, but it's probably that it looks something like this:

192.168.1.0/24 - or it might look like this 192.168.1.0/255.255.255.0

Yikes..., so what does that mean? In that example, we have a network of 192.168.1 and it's 24 bits in length. Computer jargon time: you may know that there are 8 bits in a byte, and a byte goes from 0-255, so the 192 is the first byte, the 168 is the second, the 1 the third and the 0 the fourth.

In our first example, 192.168.1.0/24, the "/24" means the network length and that 24 means "24 bits", 24 bits divided by 8 being 3, so that means our network in this example is 192.168.1 (notice, we've dropped the last zero at the moment). The fourth byte can be used to individually name - or address - the computers within that network, so you might have:

192.168.1.1 (your router, and this is the device allocating unique IPs to everyone)
192.168.1.2 MYPC
192.168.1.3 MYLAPTOP
192.168.1.5 XBOX

Something to note there - they all have the 192.168.1 start (our 24-bits in length) that marks the network, and then their unique address is the last bit - the .2, .3 and .5.

Hang on.. how did we get from 3 to 5? Well it's fine to have gaps in the address that are in use - the devices just have to be unique. Perhaps there was a device earlier that took - or leased- the .4 address, then the kids turned the xbox on, and it needed a unique address, so it was given .5. Then, the .4 device was turned off, and eventually that lease was returned for re-use.

Enough for tonight!

Some topics to cover:
Why broadcast information, how far can a broadcast go?

* what all those network interfaces are for, and why you don't care about most of them
  * the machine board
* different scenarios
  * direct-connect, or using a switch or router
  * crossover cables!
* IP addressing - why they must be unique, but able to talk to each other, and thus
  * the importance of subnets
* introducing your hotspot/internet to the mix for NTRIP/RTK corrections
