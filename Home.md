# piBack Notes

# Design
* Mounts base image to loopback device
  * [makeloop.sh](https://github.com/edyoucaterself/piBack/blob/master/piBack/makeloop.sh) 
    * -i - Image file
    * Outputs loopback devices
    * Need to handle image file not found

* Copies Files from pi to base image
* Unmounts and removes loop back device

## Things to consider
* Compression on images
* Truncating unallocated space

