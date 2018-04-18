# Exercises

## Level 0: Study up 📚 

This level is very simple: All you need to do is take a look at the code in this repository.

#### Disclaimer: This exercise is very verbose, but that's because this is the tutorial-exercise. The next ones are more straightforward 😉

If you don't have the repository on your pc yet, [download it](https://github.com/ieeeupsb/workshop-distributed-systems/archive/master.zip) now.

Now, if you take a look at the code you'll see that you have what I coined "starter code" for working with multicast. You also have a choice of 3 different languages to work with: Python, Java, and Javascript (ES6) (nodejs necessary).

For each language, you have two files: A listener, which joins the multicast group prints anything received on that multicast group in the specified port to *stdout*, and a sender, which joins a multicast group and sends the message *testing* to the specified port.

Try it out! 

You can use any multicast group and port, but I'd suggest the group *229.2.1.2* and port *5003*. Why? Well, I just randomly chose those 😜 

If you used my suggested group and port, you might be seeing messages in your listener that you didn't send. That's great! You're receiving messages from other people's senders who also joined the same multicast group on your port. Now ain't that something?

You may also notice that senders and listeners work interchangeably, meaning that you can use a Python listener and it will catch messages sent by Python, Java, ES6 or any other language senders! This is where you realize that you're simply interacting with your computers TCP/IP stack, which means that anything you do is language-agnostic.

#### Disclaimer #2: If you don't feel comfortable using any of the three languages here, you can try to build your own mechanisms for interacting with multicast groups in the language you prefer. However, if you plan on doing the workshop's exercises I would suggest you just learn one of them on-the-fly to economize time.

So, you should have an understanding of how multicast works and how to work with it. Let's move on to the next exercise!

## Level 1: Let's talk! 📣

Guess what? You're making a multicast chat client! Yes, you!

How? Figure it out, that's how! Think about the elements that make up a chat client: You need to be able to type in messages to send out to the group and you also need to be able to read the messages that are sent to the group... That sounds a lot like what you already have! Maybe just need a few tweaks.

So, to make sure that you all talk to each other, I hereby decree that the multicast group to be used for these exercises will be *229.2.1.2*, port *5003*. 

## Level 2: Announce yourself 📛

So, you already have a chat up-and-running, huh? WRONG! Your chat is kinda lame right now... But hey, that's what we're here for, let's make it better 😃 

For example, it would be really nice you could identify the people you're talking to. Also, it would be cool to know whenever someone enters and leaves the chat. How? Well, in case you weren't paying attention last exercise, you're expected to 👏 FIGURE 👏 IT 👏 OUT.

Well, I'll give you some pointers, since this is probably kind of new to you... So, first of all, in order to know when someone enters the chat, it would be really nice of them to say so. Now, your client should keep track of the people that come in and out and their names, whereas right now your client probably just spits everything it reads over to *stdout*.

That means we're going to need to add a bit of extra functionality to the client here. To be specific, we need to be able to process what are called *control messages*. Control messages are messages that aren't supposed to be shown on the screen as messages from users, but are instead used by the clients themselves to exchange information (for example, to announce entry and departure from the group). So, command messages are supposed to be processed and actual messages are supposed to be printed... how do I know which is which? Well bud, that's what protocols are for!

#### (Remember in exercise 0 when I said that would be the most verbose exercise? Yeah, I kinda lied about that)

A protocol can be used to distinguish between different types of messages and to attribute different functionality to different incoming messages. Thing is, different clients need to agree on a common protocol in order to be able to properly communicate. So I'm just going to define a rudimentary protocol for you:

Messages will now be composed in the following way:

``` MessageType: *arguments* ```

Concrete messages:

``` NewUser: <Name of the user> ```

Where this name should NOT have any spaces. If emptyspace characters are included in the message, the client's name will be everything up to the *first* space.

``` Message: <Text> ```

Straightforward. You see one of these, you just print it. 

Bonus: Try to show who the message is from, like so:

``` DinoWarrior55: I like turtles!```

``` Leaving: ```

If you see one of these, you forget about that client's name. (Hint: IP addresses can be used to keep track of who is who)

Now, we don't want your client to flip out every time someone sends a message that's not predicted by our nifty little protocol. That means we should also monitor for those. In this case, that counts as backward compatibility to support the protocol (or lack thereof) of the clients made in the first exercise.

One last tiny thing: Your client would be a lot neater if you separated control messages from actual messages. You can achieve this by listening on two different channels: A control channel and a message channel.

Sounds hard? Well, no pain no gain! The control channel is available at *229.2.1.3*, port *5003* (Hint: Multithreading can be used to do two things at the same time (i.e listen to two multicast channels simultaneously))

## Level 3: Let's talk! (privately) 🔏 

Well well, you have made it this far. Good! By now you hopefully have a cool little chat client with a neat little protocol and sporting two different multicast channels. That's pretty impressive for a 2-3 hour workshop!

Let's keep going, shall we?

So you can now talk among everyone in your group. But let's say that *James* is in the chat. Nobody likes James, but y'all are trying to organize a dinner party and for some reason in this scenario the only viable communication method is your multicast channel, even though you're all in the same network. You might just wanna get private messages to all your friends without *James* knowing. Suck it James, you don't get dinner.

So, how do you go about this? Obviously, you need to extend your protocol to support private messages, but you can't just say a message is private, send to everyone in the group and expect James' client to ignore it. For this, we need to go off the multicast channel. 

Here's an idea: Have your client send a request for a private channel to the target person and have that person reply with a port number where, on its side, there is a TCP socket waiting for a private message. Sound good? No? Well, this is a free workshop so I don't really care if you cry from the difficulty of it. Man up, don't be a... James.

So, it's protocol specification time:

``` Private: <Name> ```

Where *Name* is the name associated with the client you want to send a PM to.

``` PrivatePort: <Port> ``` 

This message is used as a reply to the Private message.

## Level 4: Master Protocoler 🙇 

By now your chat is a pretty good software project. You've learned the basic concepts of how to build a message-based distributed system:

+ How to distinguish between command and actual messages
+ How to specify a protocol
+ How to prepare private data exchanges

But we can still make it better! There are still some tiny things we can add to the protocol that can be really useful in a chat program: 

+ A time-out for clients
+ A way to tell clients their name is taken

Also, another cool security feature for your PM functionality: If the TCP socket receives a connection from an IP other than the one from the client who requested the private channel, that client breaks the communication down immediately and sends another PrivatePort message.

Protocol stuff:

``` StillHere: ```

If you see one of these messages, you reset that client's timeout timer

``` Timedout: <Name> ```

This message should appear when a client stops sending StillHere messages for, say, 2 minutes. At this point all clients should forget about this name and IP even if the timed out client is still around for some reason.

``` Reject: <Name> ```

Message as a response to the NewUser command when the name is already taken. Simple.

There's nothing really new here, we're just improving upon your chat, so chop chop, go implement this!

## Level 5: You did it! 🔥 

If you made it this far then boy howdy, congratulations! You've achieved a pretty complex chat program for a three hour workshop. Right now there's nothing really distributed systems-related that you can do. If you still want to spend some time improving your chat, why not make a bot for your chat or a graphical interface?

If you do make a bot you can then try to get some cooperation going between those and maybe implement a protocol on top of your other protocol. You can even get a sort of botnet going!

If you make an interface, you can probably then make this chat available a LOT more easily.

Regardless, thank you for attending this workshop. We hope you had fun and learned a lot!



