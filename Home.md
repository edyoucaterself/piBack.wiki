# piBack Notes

# Design

## Server Setup
* Create Application Directory `mkdir $APPDIR`
* Create backup user `useradd -md $APPDIR -s /bin/false piback`
* Give sudo rights `echo "piback  ALL = NOPASSWD: /usr/bin/rdiff-backup" >> /etc/sudoers`
* Create backup directory `mkdir $BKUPDIR`
* Create and Copy Key   `su - piback; ssh-keygen -t rsa`

## Client Setup
### Server Side
* Create Image
```bash
/data/piBack/piBack/add_img.sh -d /dev/sdx
```
* Mount Image
* Create file list of FAT partition

### Client Side
* Install rdiff-backup 
* Create backup user, give sudo rights
* Copy SSH Key to client
* Read Card `dd bs=4096 if=$INPUTFILE of=$DEST`
* Mount image 
```bash
APPDIR=$(dirname $0)
$APPDIR/makeloop.sh -i $IMGFILE
```

## Backup
* Mounts base image to loopback device
  * [makeloop.sh](https://github.com/edyoucaterself/piBack/blob/master/piBack/makeloop.sh) 
    * Usage: `sudo /data/piBack/app/makeloop.sh -i img_file`
    * Outputs loopback devices
    * Need to handle image file not found

* Copies Files from pi to base image
  * Backup for each partition
    * /boot 
      `rdiff-backup --create-full-path --exclude-globbing-filelist $CONFIGDIR/$HOST.boot.filelist root@$HOST::/boot $DEST`
    * / \:
      Must exclude /boot by default  
      `rdiff-backup --create-full-path --exclude-globbing-filelist $CONFIGDIR/$HOST.root.filelist root@$HOST::/ $DEST`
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

