# piBack Notes

# Design
## Backup

* Mounts base image to loopback device
  * [makeloop.sh](https://github.com/edyoucaterself/piBack/blob/master/piBack/makeloop.sh) 
    * Usage: `sudo /data/piBack/app/makeloop.sh -i img_file`
    * Outputs loopback devices
    * Need to handle image file not found

* Copies Files from pi to base image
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

## Things to consider
* Compression on images
* Truncating unallocated space

