Howto:
https://www.phpbb.com/support/docs/en/3.0/kb/article/how-to-update-to-the-latest-version-of-phpbb3/

All files with patches:

http://sourceforge.net/projects/phpbb/files/phpBB%203/

We are need to use patch in steps:
0. Switch to phpbbUpdate branch and make merge from master
1. Change by version_to_version.patch
2. Update DB locally (install/db_update.php)
3. Check min functionality
4. Commit && push to phpbbUpdate branch
5. Update DEV version on server
6. Update DEV DB (install/db_update.php)
7. If all ok - merge phpbbUpdate to master
8. Update PROD files.
9. Update PROD DB (install/db_update.php)
10. Check min functionality
11. Remove install dir
12. Commit && push to master branch