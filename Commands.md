# Command Structure
There are two parts to every command file:
1. exports.run
2. exports.command

## .run

.run contains your logic for the command. It should always terminate with a message being sent, to confirm that the command was accepted.
```
exports.run = (client, message, args) => {
	message.channel.send("this is a test");
}
```
## .command

.command contains an object with the name of the command.
```
exports.command = {
    "name": 'nameHere'
}
```