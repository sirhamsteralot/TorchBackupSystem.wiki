Below is an example setup:

![](https://i.imgur.com/8svJZrb.png)

This setup will make a Backup every 10 minutes, every hour, every day and every week. 
The duetime needs to be a decently high value so that the server is started when it tries to make a backup, if its not started(when the duetime is too short) it may miss a scheduled backup. The backup amount decides how many of your old backups will be saved before being deleted.

