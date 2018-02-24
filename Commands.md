# Commands

Commands are one of the main features of **Chat Room**. When using the app, they are the primary means of doing just about anything, apart from sending messages to others. Commands are, in fact, needed to connect to or start [[Servers]], meaning you can't even start chatting without them. A full documented list of commands can be found below.

### Basic Usage

Commands can be executed by "sending a message" that matches a command's syntax, but prepending a `/` in front of the message. For example, if you're connected to a server, to send a message you would simply type a string of text
* Hello. My name is Jimmy.

This would appear in the console as text you sent; your message will appear prepended by your username and a `>`, like so:
* Timmy > My name is Jimmy.

The message will be colored by the application, to help the user distinguish the name from the actual message.

Then, maybe someone would reply and you would get a message from them:
* Jimmy > Quit trying to make my name you sick f
> _They must've hit enter too soon..._

A command, however, may look something like:
* /stealname Jimmy

Where `stealname` is the name of the command and `Jimmy` is the first argument.

### Command List

Here is a list of commands added to the application, presented by their usage. I'll try to keep these as updated as possible. For lucidity, the descriptions have been omitted. They can be found navigating (or clicking the link) to any of the following command's pages.

1. **[[/new]] (...)**
   1. **[[client|new client]] (server-address) [port] (client-name)**
   1. **[[server|new server]] [port] (server-name)**