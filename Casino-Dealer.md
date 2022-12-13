# Casino Dealer

## /cash

-   ### `/cash deposit [profile_name] [emeralds]`
    In exchange for emeralds, players receive credits from Casino Dealers.
-   ### `/cash withdraw [profile_name] [emeralds]`
    In exchange for credits, players receive emeralds from Casino Dealers.
-   ### `/cash award [profile_name] [emeralds]`
    Award credits to a player as a prize
-   ### `/cash un_award [profile_name] [emeralds]`
    Used in case a player has been awarded by mistake
-   ### `/cash win [profile_name] [emeralds]`
    Should only be used in the case that winnings were not properly awarded.
    Remember to `/delete log` the incorrect transaction if needed
-   ### `/cash loss [profile_name] [emeralds]`
    Should only be used in the case that losses were not properly awarded.
    Remember to `/delete log` the incorrect transaction if needed

## /create

-   ### `/create [profile_name] (discord)`
    Create a profile for a player
    This will link a player's Minecraft account by [profile_name] if a matching account was found.
    Optionally, link a player's discord in the same command

## /link

-   ### `/link discord [profile_name] [discord]`
    Link a profile with the player's Discord
-   ### `/link minecraft [profile_name] [minecraft]`
    Link a profile with the player's Minecraft

## /profile_view

-   ### `/profile_view [profile_name]`
    Show a player's profile
