# Ambrosia ADD

## How to register

## Games
* [Blackjack](https://github.com/amp7368/AmbrosiaADD/wiki/Blackjack)

# Casino Dealer
Ambrosia Casino staff in charge exchanging casino credits for emeralds and vise-versa
They also can link/verify a player's Discord and Minecraft accounts

# Casino Manager
// todo

# Commands

# Casino Dealer

## /cash
* ### /cash deposit [profile_name] [emeralds]
In exchange for emeralds, players receive credits from Casino Dealers.
* ### /cash withdraw [profile_name] [emeralds]
In exchange for credits, players receive emeralds from Casino Dealers.
* ### /cash win [profile_name] [emeralds]
Should only be used in the case that winnings were not properly awarded.
Remember to `/delete log` the incorrect transaction if needed
* ### /cash loss [profile_name] [emeralds]
Should only be used in the case that losses were not properly awarded.
Remember to `/delete log` the incorrect transaction if needed

## /create
* ### /create [profile_name] (discord)
Create a profile for a player
This will link a player's Minecraft account by [profile_name] if a matching account was found.
Optionally, link a player's discord in the same command

## /link
* ### /link discord [profile_name] [discord]
Link a profile with the player's Discord
* ### /link minecraft [profile_name] [minecraft]
Link a profile with the player's Minecraft

## /profile_view


# Casino Manager
// todo
## /delete
* ### /delete profile [profile_name]
Delete a player's profile *only works if there are no entries (deposits/winnings) associated with the account*
* ### /delete entry [id]
Delete an entry by its id. Should only be used if a mistake was made.

