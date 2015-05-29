Howto:
https://www.phpbb.com/support/docs/en/3.0/kb/article/how-to-update-to-the-latest-version-of-phpbb3/

All files with patches:

http://sourceforge.net/projects/phpbb/files/phpBB%203/

We are need to use patch in steps:
Switch to phpbbUpdate branch and make merge from master
Change files by version_to_version.patch
Update DB locally (install/db_update.php)
Check min functionality
Commit && push to phpbbUpdate branch
Update DEV version on server
Update DEV DB (install/db_update.php)
If all ok - merge phpbbUpdate to master
Update PROD files.
Update PROD DB (install/db_update.php)
Check min functionality
Remove install dir
Commit && push to master branch