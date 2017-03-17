# piBack Notes

# Design
## General
* Use rdiff-backup to backup all partitions found
* Backup:
  * Backup files to directory
  * Compress directory for storage
* Restore
  * File Level
    * Decompress Files
    * Restore requested files to client
    * Compress Images
  * Full Restore 
    * Decompress Files
    * Create Loopback based upon client config file parameters
    * Restore files to device
    * Write out image file
    * Write image file to media

## Server Setup
* Create Application Directory `mkdir $APPDIR`
* Create backup user `useradd -md $APPDIR -s /bin/false piback`
* Give sudo rights `echo "piback  ALL = NOPASSWD: /usr/bin/rdiff-backup" >> /etc/sudoers`
* Create backup directory `mkdir $BKUPDIR`
* Create and Copy Key   `su - piback; ssh-keygen -t rsa`

## Client Setup

### Client Side
* Install rdiff-backup 
* Create backup user, give sudo rights
* Copy SSH Key to client

### Server Side

* Script Name: add_client.sh
* Inputs: 
  * -s Server Name
* Usage: 
  ```bash
  add_client -s <hostname>
  ```
* Process:
  * Create Config Files(new):
    * Connect to host
    * Get BLOCKDEV Info
      ```bash
      DEVICE=ssh $HOST -q "df /boot" | sed 1d | awk '{print $1}'| sed -E 's/p[0-9]*+$//'
      read SIZEKB BLOCKSIZE <<<$(ssh -q $HOST "sudo blockdev --getsize64 --getbsz $DEVICE")
      echo "DISK:$DEVICE:$SIZEKB:$BLOCKSIZE" >> $CFGFILE
      ```
    * Look for partitions

      ```bash
      ssh $HOST -q "sudo sfdisk -d $DEVICE" > $CONFIGDIR/$HOST/$DEVICE.part
      for PART in `sed 1,3d $CONFIGDIR/$HOST/$DEVICE.part | awk '{print $1}'`
          do
          TARGET=ssh -q $HOST "sudo mount | grep $PART | awk '{print $3}'"
          [[ $PART =~ \/dev\/(.*)(p.*) ]]
          DEVICE=${BASH_REMATCH[1]}
          PARTNUM=${BASH_REMATCH[2]}
      done
      ```
        
    * For each partition get PARTNAME, TARGET
      * Data needed for backup/restore
    * Create exclude file lists for each partition
      * each partition should exclude all dummy file systems and nfs mounted under TARGET
  * run initial backup to populate 

* Outputs: 
  * Config Files:
    * Main Config - $CONFIGDIR/hostname.config
      * Device Line Format: TYPE:BLOCKDEV:SIZEKB:BLOCKSIZE

        Example `DISK:mmcblk0:75490080:4096`
      * Partition Line Format: TYPE:PARTNAME:PARTNUM:TARGET

        Example `PART:mmcblk0p1:p1:/boot`
    * Partition file - $CONFIGDIR/$HOST/$DEVICE.part
    * Create exclude file lists for each partition
  * Backup Directory - $BCKUPDIR/$HOST.zip

## Backup
* Script Name: backup.sh
* Inputs: 
  * -s Server Name
* Outputs: Exit Status
* Usage: 
  ```bash
  piback -s <hostname>
  ```
* Process:
  * Uncompress $BCKUPDIR/$HOST directory
  * Backup for each partition
    ```bash
    awk -F':' '{print $1" "$2" "$3}' $CONFIGDIR/$HOST.config | while read BLOCKDEV PNUM TARGET 
    do
       DEST = $BCKUPDIR/$HOST/$BLOCKDEV/$PNUM
       rdiff-backup --create-full-path --exclude-globbing-filelist $CONFIGDIR/$HOST.$BLOCKDEV.$PNUM.exclude   root@$HOST::$TARGET $DEST
    ```
    * Other Options to consider:
      * --restrict-read-only
  * Compress $BCKUPDIR/$HOST directory and cleanup
    ```bash
    tar -jcf $HOST.bzip2 $BCKUPDIR/$HOST
    rm -rf $BCKUPDIR/$HOST
    ```



## Restore (Entire Image)

* Script Name: restore_img.sh
* Inputs: 
  * -s Server Name
  * -a age
* Outputs: Image File
* Usage: 
  ```bash
  pirest -s <hostname>
  ```
* Process:
  * Create Loopback device 
     ```bash
     dd if=/dev/zero of=./test.img bs=1024 count=0 seek=$[$BLOCKSIZE/1000]
     losetup $LOOPDEV ~/$HOST.img
     sfdisk $LOOPDEV < $CONFIGDIR/$HOST/$DEVICE.part
     ```
  * rdiff restore to image
  * Unmounts and removes loop back device
    * [rmloop.sh](https://github.com/edyoucaterself/piBack/blob/master/piBack/rmloop.sh) 
    * Usage: `sudo /data/piBack/app/rmloop.sh -d loopback_device`

## Restore (File Level) 
* Decompress Directory
* Copy over files
* Compress directory

## Retention Policies

## Things to consider

