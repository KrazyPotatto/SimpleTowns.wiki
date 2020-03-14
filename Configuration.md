There is a config file, it is called _config.yml_ in the SimpleTowns folder inside your plugins folder.

In there, you can edit the messages sent to players. ***And more to come!***

## Town File

Inside of the _SimpleTowns_ folder, there is a folder called _Towns_.

In there, you can find all save file for every town on the server. All data in these file are formated in json.

Here is an exemple of town save in one of these files. 

**Please note that if you want to edit data from one of these files, you need to restart your server for the changes to be considered.**

**I would advise editing these files when your server if shutdown, and you have the knowledge to edit them without breaking everything. If you do one little mistake while editing one file, when the server will start, the town will not be recognized.**

```json
{

  "name": "KrazyPotatto",

  "worldName": "world",

  "owner": "uuid-owner",

  "members": [

    "uuid-owner",

    "uuid-member",

    "uuid-admin"

  ],

  "invited": [

    "uuid-invited"

  ],

  "admins": [

    "uuid-owner",

    "uuid-admin"

  ],

  "claims": [

    {

      "chunkX": -2,

      "chunkZ": 10,

      "world_name": "world",

      "town_name": "KrazyPotatto"

    },

    {

      "chunkX": -2,

      "chunkZ": 9,

      "world_name": "world",

      "town_name": "KrazyPotatto"

    },

    {

      "chunkX": -1,

      "chunkZ": 11,

      "world_name": "world",

      "town_name": "KrazyPotatto"

    }

  ],

  "spawnX": -22.903934055127674,

  "spawnY": 72.78261590512203,

  "spawnZ": 174.4413510452136

}
```