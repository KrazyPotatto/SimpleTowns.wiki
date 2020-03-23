In SimpleTowns, there is multiple commands for players, all prefixed by **/t**.

There is one permission node, **simpletowns.admin**.

This permission give a player access to all commands located in the *Commands for server admins* section

## Commands for all players
* /t create [Town Name]  -  Create a town with the name passed in argument (you CANNOT change a town name)
* /t list  -  List all towns
* /t join [Town Name]  -  Join a town, you need to be invited first
* /t quit [Town Name]  -  Quit a town, you need to be member of it first
* /t tp {Town}  -  Teleport to a town's spawn

## Commands for town admins
* /t claim {Town Name}  -  Claim chunk, protect them from fire, explosion, and non-member altering the terrain
* /t unclaim  -  Unclaim chunk, remove the above protection
* /t invite [Town Name] [Player]  -  Invite a player to join your town
* /t settp {Town Name}  -  Define a town's spawn

## Commands for town owners
* /t promote [Player]  -  Promote a member of your town to admin
* /t demote [Player]  -  Demote an admin of your town to member
* /t kick [Player]  -  Kick a member or admin of your town

In which, [Required Arguments] {Not-Required Argument (if you own a town)}

## Commands for server admin
* /ignoreclaims or /ic  - Allow a player to bypass all claim protection. Act like a toggle
* /townadmin or /ta
  * kick [Player] [Town]  -  Allow admin to kick anyone from any town.
  * unclaim  -  Allow admin to unclaim any chunk
