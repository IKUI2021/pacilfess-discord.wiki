The functionality of this bot tries to be as privacy focused as possible. Below is the details of what is being stored. All datas are stored for moderation purposes.

When you send a confession, the following will be recorded:
- SHA-256 hashed UID  
  Your hash does not directly points at you, but it is still unique to you. The purpose of this is for the bot to be able to mute you based on the message you have sent.
- Confession content  
  The purpose of this is to log your message when it is vote deleted, so that any admin could mute you if they seem fit.
- Time when you send your confess  
  This is for `/delete` command, since you can only delete confession earlier than 5 minutes. There is no other purpose than that.

When your confession is deleted by ANY means, the entry will be deleted from the database.

When you are muted, only your SHA-256 hashed UID will be saved.

When one of your confession is vote deleted, it will be logged to a channel, if the admin chooses so. The following is being logged:
- SHA-256 hashed UID
- Server ID
- Message ID of the confession from Discord

These will then be encrypted, then base64 encoded. The message ID serves no purpose other than making sure the resulting encryption is different, even if you are the same user. Therefore no admin is able to identify that you are the same person as the other confession that was also vote deleted.