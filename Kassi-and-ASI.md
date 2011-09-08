**This is important to understand if you are installing Kassi on your own!**

** Note we're currently working to make Kassi usable also without an ASI server. See below for details **

A complete Kassi service consists of two parts: Kassi and ASI.

Kassi needs an Aalto Social Interface (ASI) server to function. All the user accounts registered in Kassi are stored at the ASI server. ASI acts as the underlying social service platform, and the idea is that one ASI server can serve multiple social media applications via REST interface, and all the applications can share the same user accounts

It's important to note that currently **you cannot run Kassi without access to some ASI server**. ASI is also open source so you can install one for yourself, see instructions at: <https://github.com/sizzlelab/asi/wiki> 

For testing you can also use the test ASI server hosted by Aalto University's OtaSizzle research project. **But there is no guarantee for the data stored there. So do not use the test server for any serious Kassi use, if it gets shut down, you will lose all your user data.**

If you have further questions about this you can ask in Issues or send a message to Github user Gnomet.

## Using Kassi without ASI

Kassi can be used with an Aalto Social Interface (ASI) <https://github.com/sizzlelab/> to allow storing user accounts to a centralized server that can serve multiple different applications with the same accounts. If you only want to run Kassi, it's simpler without ASI. That is also the default configuration of Kassi. You can adjust this by changing the `use_asi` parameter in config.yml.

Using Kassi without ASI is a work in progress. Updating this page as we proceed.
