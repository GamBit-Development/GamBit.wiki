# Setup

### In this guide, you'll learn:
* How to setup Welcome and Leave channels for your server
* How to customize the Welcome and Leave messages
* How to configure security automation for your server

***

## How to Setup Welcome and Leave channels for your server

To decorate your server, you can give a warm welcome to new users on your server!

To do this, you can run the command `$setwelcHomechannel <channel mention>`!

**Example**
- `$setwelcomechannel #welcomes`.

Or if you want to get a notification when users leave your server. you can use `$setleavechannel <channel mention>`. A pretty sad thing to do tho :(

**Example**
- `$setleavechannel #leaves`

***

## How to customize the Welcome and Leave messages

Because a welcome isn't enough, you can decorate it!

To customize your message, run the command `$setwelcomemessage <message>`!

Or if you want a custom leave message, you can use `$setleavemessage <message>`!

### Available options for custom messages

To give even more details to your message, you can use this options!

- `$username` - Returns the new user's username
- `$authorID` - Returns the new user's ID
- `$serverName` - Returns the current server name
- `$membersCount` - Returns the amount of members on the current server

> This options can be used for both Welcome and Leave messages!

**Examples**:
* `$setwelcomemessage Hello $username, Welcome to $serverName! Because of you, we are now $membersCount members! Ty <3`
* `$setleavemessage Goodbye, $username :(`

***

## How to configure security automation for your server (BETA!)

Every public server needs an automod feature for their server. GamBit provides that! (still in beta)

### Setup

GamBit counts with 1 automod feature *(for now)*, which is an `antilinks`! To enable this, run the command `$antilinks enable`! This will enable the Anti Links feature, and no user (except the ones with the **EMBED_LINKS** permission (this can be changed!)) will be able to send links.

To disable this, you can use `$antilinks disable`!

### Configure permissions for Auto Mod

To configure the user perms that are allowed to send links, you can use `$antilinksperms <perm>`.

> Available perms can be seen [here](https://discord.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags)

***

## See your server's configuration

To see your server configuration, you may run `$settings`!


# Thanks for using GamBit!

> Written by: Zumo#9999 | Head Developer & Maintainer