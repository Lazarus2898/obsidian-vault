# Sweet Rice Initial Access

Looking into the version number then the exploit database. Found an exploit.
Following it and doing something like

`ip/content/inc/mysql_backup/`

Gave us `Manager:Hash`

Going to crackstation to crack the hash.

Looking around going to `ip/content/as`

# Landing in the Box as a User Shell

```bash
sudo -l
# You can run perl

```

Looking at the file you can run and following it seeing the file, its a basic reverse shell you can modify.

`sudo perl /home/itguy/backup.p1`
