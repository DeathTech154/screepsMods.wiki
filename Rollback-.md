Rollback+ is an automated database backup system released here on github for the game "Screeps".

It has the following features:
-Automated backups on a preset time basis.
-Manual backups
-Rollback to a previous state.

IT has several commands to execute.

## Backup
-backup(string foldername)
This command manually backs up the game progress to the named folder.

## startauto()
This command manually initiates the backup system in case you did not activate it in config.

## restore(string foldername)
This command restores the server to a previous state by finding the backup by foldername and then loading that in.