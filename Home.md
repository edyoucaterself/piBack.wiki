# piBack Notes

# Design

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
* Add Image
  * Inputs: Device, Hostname
  * Outputs: Image File
  * Usage: 
    ```bash
    /data/piBack/piBack/add_img.sh -d /dev/sdx -s <hostname>
    ```

* Configure Client
  * Inputs: Server Name
  * Outputs: 
    * Config File:
      * Need to map partitions to loops, appears to follow same order
        * Mount Image
        * Loop Through partitions and get UUID
        * On Client use UUID to look up BLOCKDEV
        * On Client find TARGET `mount | grep BLOCKDEV | awk '{print $3}'`
      * Name: $HOST.config
      * Line Format: LPART:BLOCKDEV:TARGET:UUID
      Example `loop0p1:/dev/mmcblk0p1:/boot:0EDC-9EC5`
    * Create exclude file lists for each partition
      * Look for nfs mounts on client
      * root partition should exclude boot by default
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

* Copies Files from pi to base image
  * Backup for each partition
    ```bash
    awk -F':' '{print $1" "$2" "$3" "$4}' $CONFIGDIR/$HOST.config | while read LPART BLOCKDEV TARGET UUID
    do
       DEST = $MNTDIR/$IMAGE-$LPART
       rdiff-backup --create-full-path --exclude-globbing-filelist $CONFIGDIR/$HOST.$NUM.exclude root@$HOST::$TARGET $DEST
    ```

  * Other Options to consider:
    * --restrict-read-only
  * Inputs:$HOST, $DEST
  * Outputs: Exit Status
* Unmounts and removes loop back device
  * [rmloop.sh](https://github.com/edyoucaterself/piBack/blob/master/piBack/rmloop.sh) 
    * Usage: `sudo /data/piBack/app/rmloop.sh -d loopback_device`

## Restore (Entire Image)
* Mount image
* Remove rdiff data folder
* Write to card

## Restore (File Level) 
* Mount Image
* Copy over files

## Retention Policies

## Things to consider
* Compression on images
* Truncating unallocated space

