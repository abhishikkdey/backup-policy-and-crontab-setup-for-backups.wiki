# create a directory for backups and related files

real time environemnt backup activities are performed by using automation and shell scripting

<img width="322" height="89" alt="image" src="https://github.com/user-attachments/assets/6606ca88-b0e2-4dce-be76-7f7df11167a5" />

'export ORACLE_SID=orcl
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH

rman target / nocatalog log=/u01/rman/RMAN_backup.log >> EOF
run
{
allocate channel ch1 device type disk;
allocate channel ch2 device type disk;
allocate channel ch3 device type disk;
allocate channel ch4 device type disk;
sql ‘ALTER SYSTEM ARCHIVE LOG CURRENT’;
configure retention policy to recovery window of 5 days;
CONFIGURE DEVICE TYPE DISK BACKUP TYPE TO COMPRESSED BACKUPSET PARALLELISM 4;
CROSSCHECK BACKUP DEVICE TYPE DISK;
CROSSCHECK ARCHIVELOG ALL;
delete noprompt archivelog all backed up 1 times to device type disk;
backup incremental level 0 as compressed backupset database archivelog all tag weekly_Full_backup delete input;
DELETE NOPROMPT OBSOLETE;
DELETE NOPROMPT EXPIRED BACKUP;
release channel ch1;
release channel ch2;
release channel ch3;
release channel ch4;
}
EOF
'


<img width="1026" height="425" alt="image" src="https://github.com/user-attachments/assets/019402d3-0bfd-414d-8da6-66fd18173946" />

changing the permission


'chmod 775 full_backup.sh'

# Schedule RMAN backup on crontab

<img width="555" height="482" alt="image" src="https://github.com/user-attachments/assets/b5b26017-8d2d-426f-8a9d-83cf7805180e" />

