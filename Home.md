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
* Add Image (to be removed)
  * Inputs: Device, Hostname
  * Outputs: Image File
  * Usage: 
    ```bash
    /data/piBack/piBack/add_img.sh -d /dev/sdx -s <hostname>
    ```

* Configure Client
  * Inputs: Server Name
  * Process:
    * Create Config Files(new):
      * Connect to host
      * Look for partitions
      * For each partition get partition name, size, Mount Point
        * Data needed for loopback design
      * Create exclude file lists for each partition
        * Look for nfs mounts on client
        * root partition should exclude boot by default
      * Create loopback device and empty partitions 
        * Must be big enough for FS and rdiff-backup-data
    * run intial backup to populate 

  * Outputs: 
    * Config Files:
      * Main Config - $CONFIGDIR/hostname.config
        * Line Format: LPART:BLOCKDEV:TARGET:UUID
          Example `loop0p1:/dev/mmcblk0p1:/boot:0EDC-9EC5`
      * Create exclude file lists for each partition
    * Backup Directory - $BCKUPDIR/$HOST.zip

  * Usage: 
    ```bash
    /data/piBack/piBack/add_client.sh -s <hostname>
    ```


## Backup
* Load host config values

* Mounts base image to loopback device
  * [makeloop.sh](https://github.com/edyoucaterself/piBack/blob/master/piBack/makeloop.sh) 
    * Usage: `sudo /data/piBack/app/makeloop.sh -i img_file`
    * Outputs loopback device
    * Need to handle image file not found

* Copies Files from pi to backup directory
  * Process:
    * Uncompress $BCKUPDIR/$HOST directory
    * Backup for each partition

      ```bash
      awk -F':' '{print $1" "$2" "$3" "$4}' $CONFIGDIR/$HOST.config | while read PARTNAME BLOCKDEV TARGET UUID
      do
         DEST = $BCKUPDIR/$HOST/$BLOCKDEV
         rdiff-backup --create-full-path --exclude-globbing-filelist $CONFIGDIR/$HOST.$NUM.exclude   root@$HOST::$TARGET $DEST
      ```
      * Other Options to consider:
        * --restrict-read-only
    * Compress $BCKUPDIR/$HOST directory
  * Inputs:$HOST, $DEST
  * Outputs: Exit Status

## Restore (Entire Image)
* Mount image
* Remove rdiff data folder
* Write to card
* Unmounts and removes loop back device
  * [rmloop.sh](https://github.com/edyoucaterself/piBack/blob/master/piBack/rmloop.sh) 
    * Usage: `sudo /data/piBack/app/rmloop.sh -d loopback_device`

## Restore (File Level) 
* Mount Image
* Copy over files

## Retention Policies

## Things to consider
* Compression on images
* Truncating unallocated space

