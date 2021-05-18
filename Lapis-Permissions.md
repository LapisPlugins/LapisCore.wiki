Welcome to the wiki page for LapisCore permissions, some of my plugins use this unique permissions system. Hopefully, this page has all the information you require to understand the permissions system and how it works.

This wiki uses permissions from AFKPlus as an example, but everything here applies to my other plugins as well.

## How to setup and edit your permissions

First, let's look at the way you interact with the permissions system as a server operator

![An example of the AFKPlus permissions](https://imgur.com/wdQjI0b.png)

I have removed the comments to make it easier for us to read.

Now, let's go over this from top to bottom, we have the "Permissions" section in the config. This section is normally at the bottom of the config.yml, it contains each permission.
Under each permission is a list of values you can set, these must be set to a number.
If the value can be true or false then true = 1 and false = 0. Otherwise, you can refer to the comment above the value to get an understanding of what different values mean.

## Assigning Permissions

Now that you have set up your permissions and adjusted their values to suit your needs, you are going to want to assign these permissions to players. This can be done using the name of the permission group in the config, simply use a decimal point instead of a comma when entering the permission into your permission plugin. e.g. afkplus,player = afkplus.player

## Custom permissions

LapisCore permissions also allow you to make your own permissions to increase your options. These extra permissions only need to include what is different from the default options, which are listed in the config. Note how few items are required for the VIP permission in the image below, this is because these are the only settings we wish to change from the default

As an example, lets say I want to have a afkplus.assistant permission that can set other players AFK. But I will keep all the other settings from the VIP permission. Here is what that would look like.

![the same AFKPlus permissions with an assistant rank added](https://i.imgur.com/5fczQaZ.png)

I also changed the priority value, read the next section to understand why

## Understanding Default and Priority

### Default

This setting controls who will be given the permission without needing to use your permissions plugin. Keep in mind that these settings only affect who will get it by **default**, these permissions can always be given by your permissions plugin, regardless of the default value.

A value of 0 means that no players will automatically get this permission, the permission will need to be assigned to a player using your permission plugin for them to have that permission

A value of 1 means that every player will receive this permission, this is normally used for the player permission since it only allows basic use of the plugin by default. This means that every player who joins the server will automatically be assigned this permission.

A value of 2 means that only OPs will receive the permission, this is useful if you have a very powerful permission setting that should only be given to trusted players.

Using these settings properly can mean that only some players will need to be given permission in your permission plugin.

One issue that the default system causes is that players might have multiple permissions for one plugin. This is solved using the priority setting.

### Priority

The priority setting is used to work out which permission is ranked higher. This is useful when a player has more than one of the permissions. For example, an OPed player will have all permissions that have a default of 1 or 2. This is because they are a part of everyone and OPed players.

This means that they will show as having two permissions when my plugin attempts to check what permission they have.

This gets resolved by choosing the highest priority permission. If a player has both the player and VIP permission from our earlier example, they will be assigned the VIP permission by AFKPlus because it has a higher priority value.

This isn't important if you leave the 3 default permissions of player, VIP and admin. But you will need to think about which permission is more important/powerful if you decide to add your own permissions

## Issues with this wiki

Below are a few ways to contact me if you have any issues with this wiki or would like to ask more questions.

Make a GitHub issue (make sure you mention that you're having issues with the wiki) - https://github.com/LapisPlugins/LapisCore/issues/new

Contact me on Spigot (again mention issues with the permissions wiki) - https://www.spigotmc.org/members/dart2112.28556/