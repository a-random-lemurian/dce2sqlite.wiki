# dce2sqlite User Manual
Thank you for coming here! dce2sqlite is a tool that takes DiscordChatExporter's .json export files and converts it to an SQLite database for you. This allows you to use SQL to search through the data. If you like your Discord servers and data science, this tool is for you.


## Installation
To make use of dce2sqlite, you need the following:

- Python 3.8 or newer ([download](https://www.python.org/downloads/))
- SQLite ([download](https://sqlite.org/download.html))
- DiscordChatExporter ([download](https://github.com/Tyrrrz/DiscordChatExporter))


## Your First Archive
Before this tool will be useful, you need a DCE .json file. Assuming that you have it installed, just run this:

```xml
<dce> export -t <token> -c <channel-id> -f json -o YourArchive.json
```
where:
- `<dce>` is how you call the tool (like `dotnet DiscordChatExporter.Cli.dll`)
- `<token>` is your Discord token (**KEEP THIS A SECRET.**)
- `<channel-id>` is the channel ID you want to export.
- `-f json` tells DCE to output JSON.
- `-o YourArchive.json` tells DCE to save it to `YourArchive.json`. You can change this to something you like.

When you run this, DCE will do it's usual archiving business. Now, assuming that you did this in the same directory as where your tool was, now run:

```xml
python3 ./main.py YourArchive.json -o messages.db
```
where:
- `YourArchive.json` is the input filename. Change this to the actual filename of the JSON, though.


Once this has completed, run this (make sure SQLite is in your `$PATH`, a.k.a where your shell looks for executables to run).
```
sqlite3 messages.db
```

Then, you'll see this.
```
SQLite version 3.37.0 2021-11-27 14:13:22
Enter ".help" for usage hints.
sqlite> 
```
`3.37.0 2021-11-27 14:13:22` will be different though, it might not be the same.

You can type in any SQL you like. Let's say for instance that we want to determine what emoji was used the most. In Discord, you send emotes with `:emote:`.

This is optional, but it makes the results look better.
```
.mode box
```
This sets your mode to `box`, which makes the results look nicer.

Copy this SQL statement:
```sql
  SELECT content,
         COUNT(*)
      AS EmojiInstances 
    FROM messages 
   WHERE content 
    LIKE ':%:' 
GROUP BY content
ORDER BY EmojiInstances DESC
   LIMIT 50;
```

And paste it in the prompt.

You'll see some results. What SQLite has given you is a count of how many times each emoji has been used in the server.

And you're done. Enjoy your archive.

Consider learning how to use SQL to get more out of your archive. Your SQLite database file is powerful, and to unlock it's power and get to know your Discord servers on a larger scale, learn SQL, you must.