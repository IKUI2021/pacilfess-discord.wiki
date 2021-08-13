# Usage
```
TODO: Add images
```

In this page, we will learn how to use Pacilfess.

If you are the server admin, read the following.  
If you are a server member, feel free to skip to [User Guide](#user-guide).

***

## Admin Guide
### Setup
After you have invited the bot, you will be required to set up the following:
- The channel that will be used to send confessions.
- The number of reactions required for vote deletion.
- The channel to log all vote deleted messages, so that you can mute them if you desire.
- Admin's role(s) for moderation tools.

To do these, you will need to do the following commands:
- `p!addAdminrole @AdminRole`  
  You may only add one role at a time.
- `p!fessChannel #channel-name`
- `p!minimumVote 10`  
  You may only use positive integer excluding zero.
- `p!voteLogChannel #channel-name`  
Make sure you are actually mentioning the name of the channels or roles. Or you may use channel/role ID instead.  

<p align="center"><img src="https://d.rorre.xyz/jXEPUFb3h/KChzWo2vjW.gif"/></p>

After you're done with it, you may use `p!listConfig` to list the server's config.

### Commands
All administrative commands is in `/fessmin`.
- `delete`: Deletes a confession.  
  This command will **not** strike and mute the user, if you want to strike and mute them, use `mute`.  
  Required param:  
  - link  
    Link to confession that will be deleted.

- `unmute`: Unmutes a user.  
  Required param:  
  - user  
    User to be unmuted.

- `mute`: Deletes a confession, then strikes the user and mutes them.  
  This command will strike and mute the owner of the confession, if you only want to remove their message, use `delete`.  
  Required param:  
  - link  
    Link to confession that will be deleted.  
  - severity: `low`, `medium`, `severe`  
    The severity of the strike.

- `muteid`: Strikes the user and mutes them based on identifier.  
  Required param:  
  - id  
    The unique identifier of the user.  
  - severity: `low`, `medium`, `severe`  
    The severity of the strike.

***
 
## User Guide
- `/confess`: Sends a confession  
  Required param:
  - message  
    Message to be sent. You may use markdown.  

  Optional param:
  - attachment  
    Link to an image. Any other file type will error out.
  
  <p align="center"><img src="https://d.rorre.xyz/np99FACQr/rt0TfbtL2c.gif"/></p>
- `/delete`: Deletes a confess from the last 5 minutes.  
  Default behavior is to delete the latest confess, however you may override with `link` param.  
  Optional param:
  - link  
    Confess message URL to delete. This must be your confess.