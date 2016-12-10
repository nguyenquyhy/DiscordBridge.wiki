Below is a configuration showing all features that are already in and will/may be added in DiscordBridge.

**Note:** 
- This is not a valid configuration file due to the added comments inside.
- This is not a definite plan. Not everything here is possible with the current state of Sponge.

```
{
  "tokenStore": "JSON",
  "botToken": "APP_BOT_USER_TOKEN",
  "botDiscordGame": "Minecraft",
  "prefixBlacklist": ["!"],
  "ignoreBots": false,
  "minecraftBroadcastTemplate": "&2<BROADCAST> %s",
  "channels": [
    /* This channel is for general public */
    {
      "discordId": "DISCORD_PUBLIC_CHANNEL_ID",
      "discordInviteCode": "DISCORD_INVITATION_CODE",
      "discord": {
        "publicChat": {
          "authenticatedChatTemplate": "%s",
          "anonymousChatTemplate": "`%a:` %s"
        },
        "broadcastTemplate": "_<BROADCAST> %s_"
      },
      "minecraft": {
        "chatTemplate": "&7<%a> &f%s",
        "attachment": {
          "template": "&3[Attachment]&r",
          "hoverTemplate": "Click to open attachment.",
          "allowLink": false
        },
        /* This is role-based settings for different Discord roles. Settings/Roles not in here are automatically inherit from above. */
        "roles": {
          "Admin": {
            "chatTemplate": "[&3ADMIN&r] &7<%a> &f%s",
            "allowLink": true
          },
          "Helper": {
            "chatTemplate": "[&4MOD&r] &7<%a> &f%s",
            "allowLink": true
          },
          "Bot": {
            "chatTemplate": "[&2BOT&r] &7<%a> &f%s",
          }
        }
      }
    },
    /* This is a staff-only channel to monitor certain events on the server such as join/leave */
    {
      "discordId": "DISCORD_MONITOR_CHANNEL_ID",
      "discord": {
        "joinedTemplate": "_%s just joined the server_",
        "leftTemplate": "_%s just left the server_",
        "serverUpMessage": "Server has started.",
        "serverDownMessage": "Server has stopped."
      }
    },
    /* This channel is for announcement */
    {
      "discordId": "DISCORD_STAFF_BROADCAST_CHANNEL_ID",
      "minecraft": {
        "chatTemplate": "&l&2<ANNOUNCEMENT> %s"
      }
    },
    /* This channel routes message from/to staff chat channel from other plugin such as Nucleus */
    {
      "discordId": "DISCORD_STAFF_CHAT_CHANNEL_ID",
      "discord": {
        "staffChat": {
          "authenticatedChatTemplate": "%s",
          "anonymousChatTemplate": "`%a:` %s"
        }
      },
      "minecraft": {
        "chatTemplate": "%a: %s"
      }
    },
    /* This channel routes message from/to clan chat channel from other plugin such as MCClans */
    {
      "discordId": "DISCORD_CLAN_CHAT_CHANNEL_ID",
      "discord": {
        "clanChat": {
          "clanName": "Zapdos",
          "authenticatedChatTemplate": "%s",
          "anonymousChatTemplate": "`%a:` %s"
        }
      },
      "minecraft": {
        "chatTemplate": "%a: %s"
      }
    }
  ]
}
```