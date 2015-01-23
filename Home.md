# FAQ

### What about security?
A: By default all messages are send encrypted and signed (RSA 2048). This can be set on 'per receiver' basis.

But note that private key and messages are saved unencrypted on your computer! Other applications can read them, so be aware of malware.

Another potential risk is the server you are connecting to, as the client receives public keys from it. Make sure it can be trusted.

### Somebody sent me a message, which client will receive it?
A: That depends on which client is online:
 - when both (Android/Desktop) are online, both receive it
 - otherwise the first client that connects will get it

We know this behaviour can be improved...

### I found a bug, what to do?
A: Please create a new issue. An attached log file is always helpful. You find it here:
  - Windows: {user dir}/Kontalk/debug.log
  - Linux: {user dir}/.kontalk/debug.log

**Note: the log file can contain private/personal information.** Remove these information or send it directly to me (abiku@cs.tu-berlin.de ,PGP supported)

### Where is all my data (configuration,messages,etc.) stored?
A: In one folder:
  - Windows: {user dir}/Kontalk
  - Linux: {user dir}/.kontalk

### How can I compile the code?
A: It's a simple Java Ant project. First, update the git submodule:

    $ git submodule init
    $ git submodule update

Now, compile and run with

    $ ant run



