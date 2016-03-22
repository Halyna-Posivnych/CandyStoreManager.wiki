### You should follow this steps:
1. - Make sure you are using Windows operating system and have MS Visual Studio 2015 and Microsoft Sql Server 2014.
1. - Download latest build from Code page
1. - Open solution in MS Visual Studio
1. - On your right you can see Solution Explorer and CandyStore.Database folder with 5 files:
1.  - **create.sql**
1.  - **drop.sql**
1.  - **insert.sql**
1.  - **procs.sql**
1.  - **procsDrop.sql**
1. - In Sql Server create new Database with name CandyStore
1. - Drag and drop _scripts create.sql, insert.sql_ and _procs.sql_ and execute them one by one.
1. - If there will be some problems with the database, you can drop all tablex by executing script _procs.sql_, and drop all stored procedures by executing _procsDrop.sql_
1. - Then correctly configure connection string in _CandyStore.DesktopUI\App.config_. You can read more on this link [http://www.connectionstrings.com/sqlconnection/](http://www.connectionstrings.com/sqlconnection/)
1. - You can run program with specifying "**candy_seller**" login name and "**1111**" password
1. - You can change user or add new in SQl Server in tblUser. But you ought take to account, that password is encoded with _MD5CryptoServiceProvider_ ([password-encryption-using-md5-hash.html](https://www.junian.net/2014/07/password-encryption-using-md5-hash.html))