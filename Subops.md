## Wut?

\#philosophy has implemented a system of operators which do not need channel operator status to operate.

## Commands

These commands only work if the bot `usefully` is opped.

* `!kick <nick> <message>`: Kick a user from the channel
* `!ban <nick> <message>`: Kick and ban a user from the channel
* `!dance <nick> <message>`: Initiate a dance-off with a user

## How to be a subop:

1. Be a regular
2. Have a static hostmask or ask for bot credentials
3. Don't be stupid

## Operator Control

Anyone with voice is considered a subop. Manually voicing a user is therefore going to be punished by the bots, in voicebitch mode. In cases where the channel is +m and you want to voice users, do the following

1. `.deop usefully #philosophy`
2. `.chanset #philosophy -voicebitch`

Then you can voice whomever you like. Once the channel is "normalized" again, set +voicebitch and re-op usefully.