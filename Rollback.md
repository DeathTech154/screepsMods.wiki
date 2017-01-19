Rollback+ is an automated database backup system released here on github for the game "Screeps".

It has the following features:
* -Automated backups on a preset time basis.
* -Manual backups
* -Rollback to a previous state.

## Configuration
- enableAutoBackup = 1
- enableAutoStart = 1
- backup_type = "time"
- backup_frequency = 60
- backup_format = "%u-%Y-%M-%D-%h-%m-%s"
- blocktimer = 10000
- TBRBA = 5000

## Caveats
### 1
Currently the system can only select a target database for rollback once.<br>
Afterwards any further executions of the restore command will only restore the same file over an over again.<br>
This behaviour will not stop regardless of corrupting or removing the loaded database file.<br>
The only way to select a different target is to restart the server or the cli interface.<br>

### 2
Because the current released version is a test version full zone detection is not yet build in so the mod demands to be at least in one subdirectory. Mainly it assumes to be in a folder called "mods".

## Commands

### backup(string foldername)
This command manually backs up the game progress to the named folder.

### startauto()
This command manually initiates the backup system in case you did not activate it in config.

### restore(string foldername)
This command restores the server to a previous state by finding the backup by foldername and then loading that in.

### format(string foldernamedformat)
A test command to pre-test formatting.<br>
Following can be used to format the name:<br>
Any strings you want to add.<br>
%D = day<br>
%m = minute<br>
%M = month <br>
%s = second<br>
%Y = year  <br>
%h = hour  <br>
%t = time since Jan 1 1970<br>
%u = unix timestamp (%t in seconds)<br>
example: ServerA-%Y-%M-%D-%h-%m-%s-%t -> ServerA-2017-18-3-21-58-26-1484776706179<br>