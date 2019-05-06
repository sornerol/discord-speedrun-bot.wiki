This quick start guide will help you get started using RaceBot. This page is meant to be a quick overview of how RaceBot works. For more detailed information, check out the [RaceBot commands reference page](https://github.com/sornerol/discord-speedrun-bot/wiki/Commands-Reference).

*This guide assumes you are already familiar with Discord. If you've never used Discord before, sign up for a free account at [discordapp.com](https://discordapp.com/)*

# For SRL Users
If you've used SpeedRunsLive's IRC racebot, you should have no problem adapting to Discord RaceBot. However, there are a few subtle differences you should know about:
* **Starting Races:** Unlike SRL, RaceBot does not care about what game or category you are racing. To start a race, type `.startrace [description]` in the `#racebot` channel, where description is a meaningful description of the race (such as "Super Mario Bros. - Any%."
* **Command Aliases:** With SRL, some commands have different aliases that will allow you to accomplish the same thing. For example, `.enter` and `.join` do the same thing. At this time, Discord RaceBot does *not* use these command aliases. If RaceBot doesn't respond to your command, make sure you're using the right one.

# Starting a Race
To start a race, go into the `#racebot` channel and type `.startrace [description]`, where description is a meaningful description of the race. Your description should make it clear to anyone what game and category you are racing. If your description is not unclear, a moderator may ask you to change your description (or they may change it for you).

Once you use the .startrace command, RaceBot will create a text channel and voice channel for your race, as well as a temporary race role. RaceBot will reply back with the text channel name.

# Joining a Race
To join a race, enter that race's text channel and type `.join`. RaceBot will reply to let you know you're entered. You may only join races that haven't started yet (status is "Entry Open"). If you need to leave before the race starts, type `.quit` and RaceBot will remove you from the race (you can reenter if you change your mind before the race starts).

You can also join the voice channel that's created for the race. Please be respectful in voice chat.

# Letting RaceBot Know You're Ready
Races will start once all racers are ready. To let RaceBot know you are ready, type `.ready` in the race channel. If you need to make yourself not ready again, type `.notready`.

Once all racers are ready, RaceBot will set the race status to "Countdown." No one may enter or leave during the countdown. After the 10-second countdown (RaceBot says **GO** in the race channel), RaceBot will set the race status to "In Progress."

# Finishing a Race
Once you complete the race goal, type `.done` in the race channel. RaceBot will reply back with your place and finish time.

If you decide not to finish a race, you can forfeit with the `.quit` command. This action cannot be undone, so make sure you really want to forfeit before using `.quit` in an in-progress race.

When all racers are finished racing, RaceBot will let everyone know the race is concluded and will set the status to "Recently Completed." After 10 minutes, RaceBot will delete the text channel and voice channel, and will set the race status to "Completed."