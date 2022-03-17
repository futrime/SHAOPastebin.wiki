## User system

Will update later.

## Pastebin system

### creat new pastebin

request method:```POST```

request url:```/pastebin.php?type=add```

request parameter:```token,title,text,encryption,password,alias```

Tips: When encryption is 0, encryption is not enabled, and password can be empty. In addition, alias is submitted as needed, and other parameters cannot be empty.

Callback format:```json```

### update pastebin

request method:```POST```

request url:```/pastebin.php?type=update```

request parameter:```token,id,title,text,encryption,password,alias```

Tips: When encryption is 0, encryption is not enabled, and password can be empty. If the encryption is 1 and the password is empty, the original password is used by default. If there is no original password, the modification fails. In addition, alias is submitted as needed, and other parameters cannot be empty.

Callback format:```json```

### delete pastebin

request method:```POST```

request url:```/pastebin.php?type=delete```

request parameter:```token,id```

Tips: This id corresponds to the id of the current user's pastebin. If the pastebin corresponding to this id does not belong to the current user, an error will be reported.

Callback format:```json```

### list all pastebins of the current user 

request method:```POST```

request url:```/pastebin.php?type=list```

request parameter:```token```

Callback format:```json```

### get pastebin info

request method:```POST```

request url:```/pastebin.php?type=delete```

request parameter:```id,alias,password,token```

Tips: If the pastebin does not set a password, you only need to carry the id or alias. For example, carrying the id and alias parameters at the same time has the same effect as carrying only the id. If the pastebin is encrypted, the password parameter is required, or the token parameter of the pastebin owner.

Callback format:```json```

### backup all pastebins of the current user 

request method:```POST```

request url:```/pastebin.php?type=list&action=backup```

request parameter:```token```

Callback format:```json```

### batch import clipboards into user accounts

request method:```POST```

request url:```/pastebin.php?type=import```

request parameter:```token,json```

Tips: This json is the json exported by the backup function.

Callback format:```json```