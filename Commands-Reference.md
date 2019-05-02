# #racebot channel commands
## .startrace [description]
Creates a new race channel. RaceBot will create a new text channel and voice channel for the race, as well as a race role that will be assigned to racers. `[description]` is displayed to other members to explain what the race is for (e.g. *Super Mario Bros. - Any%*). Limit of 50 characters.

# Race channel commands
## .join
Enter the race. Once you enter the race, you'll need to use `.ready` when you are ready to start.
## .ready
Changes your status to "Ready." Once all racers are ready, the countdown will begin immediately.
## .notready
Changes your status to "Not Ready."
## .done
When you have completed the race goal, use `.done` to let RaceBot know you've finished. RaceBot will respond with your place and finish time.
## .notdone
Used if you mistakenly type `.done.` RaceBot will set your status back to "Ready" and will clear out your finish time and place. If the race status is "Recently Completed," RaceBot will change the race status back to "In Progress."
## .quit
Remove yourself from a race. If the race status is "Entry Open," RaceBot will simply delete your entry information, and you will be free to rejoin if you change your mind. If the race status is "In Progress," RaceBot will record your result as a forfeit, and you will not be able to rejoin the race. This command will not work if the race has any other status.
## .comment
**Not implemented yet**  
Record a comment for the race.
## .cancel
Cancels an open race. The race creator can use this command as long as the race status is "Entry Open." Moderators can use this command at any time.
## .setdescription [description]
Changes the description of an existing race. The race creator can use this command as long as the race status is "Entry Open." Moderators can use this command at any time.
## .time
Returns the amount of time that's elapsed since the race began.

# Moderator-only commands
## .purge
Deletes all messages from a channel. Works in any channel that a moderator can send messages to.
## .refresh
Forces RaceBot to update the race channel topic. If the race hasn't started yet, this command also makes RaceBot check whether the race can start. If the race is in progress, this command makes RaceBot check whether the race is completed.
## .forcestart
Attempts to force a race to start. A 30-second warning will be given to everyone. During this time, no new racers can join. At the end of 30 seconds, anyone who is not ready will be kicked from the race. If everyone readies up before the 30 second timer, the race will start normally. If `.forcestart` causes fewer that two racers to remain, the race will not start, and the race status will be returned back to "Entry Open."


