**Copying an image to the SD Card in Linux (command line)**

Please note that the use of the "dd" tool can overwrite any partition of your machine. If you specify the wrong device in the instructions below you could delete your primary Linux partition. Please be careful.

Download a zipped image from this link or other mirrors
http://com.odroid.com/sigong/nf_file_board/nfile_board.php
Extract the image, with (just an example)

```
unzip ~/OdroidX_image_31-Jul-2012.zip
```

Run `df -h` to see what devices are currently mounted
If your computer has a slot for SD cards, insert the card. If not, insert the card into an SD card reader, then connect the reader to your computer.

Run `df -h` again. The device that wasn't there last time is your SD card. 

The left column gives the device name of your SD card. It will be listed as something like "/dev/mmcblk0p1" or "/dev/sdd1". The last part ("p1" or "1" respectively) is the partition number, but you want to write to the whole SD card, not just one partition, so you need to remove that part from the name (getting for example "/dev/mmcblk0" or "/dev/sdd") as the device for the whole SD card. 

_Note that the SD card can show up more than once in the output of df: in fact it will if you have previously written a ODROID image to this SD card, because the ODROID SD images have more than one partition._

Now that you've noted what the device name is, you need to unmount it so that files can't be read or written to the SD card while you are copying over the SD image. So run the command below, replacing "/dev/sdd1" with whatever your SD card's device name is (including the partition number)

```
umount /dev/sdd1
```

Note that if you are not logged in as root you will need to prefix this with sudo
If your SD card shows up more than once in the output of df due to having multiple partitions on the SD card, you should unmount all of these partitions.

In the terminal write the image to the card with this command, making sure you replace the input file if= argument with the path to your .img file, and the "/dev/sdd" in the output file of= argument with the right device name (this is very important: you will lose all data on the hard drive on your computer if you get the wrong device name). Make sure the device name is the name of the whole SD card as described above, not just a partition of it (for example, sdd, not sdds1 or sddp1, or mmcblk0 not mmcblk0p1)

```
sudo dd bs=1M if=ubuntu-14.04lts-server-odroid-xu3-20150725.img of=/dev/mmcblk0
```

Note that if you are not logged in as root you will need to prefix this with sudo
The dd command does not give any information of its progress and so may appear to have frozen. It could take more than five minutes to finish writing to the card. If your card reader has an LED it may blink during the write process, or you can run pkill -USR1 -n -x dd in another terminal (prefixed with sudo if you are not logged in as root).

As root run the command sync or if a normal user run `sudo sync` (this will ensure the write cache is flushed and that it is safe to unmount your SD card)
Remove SD card from card reader, insert it in the ODROID, and have fun


Copying an image to the SD Card in Linux (graphical interface)
If you are using Ubuntu and hesitate to use the terminal, you can use the ImageWriter tool (nice graphical user interface) to write the .img file to the SD card.

Download a zipped image from this link or other mirrors
http://com.odroid.com/sigong/nf_file_board/nfile_board.php
Right click the zip file and select "Extract here"

ATTENTION: As of this writing (15 June 2012), there is a bug in the ImageWriter program that causes it to fail if the filename of the image file or its path (i.e. all the names of any parent folders that you extract the image file into) contain any space characters. Before going any further, ensure that neither the file name of the image you're using or the path contain any spaces (or other odd characters, for that matter). 

A bug has been opened for this issue: https://bugs.launchpad.net/usb-imagewriter/+bug/1013834 Once the issue is fixed, edit this page to advise people to use an updated/patched version of ImageWriter.
Insert the SD card into your computer or connect the SD card reader with the SD card inside

Install the ImageWriter tool from the Ubuntu Software Center

Launch the ImageWriter tool (it needs your administrative password)

Select the image file (example ODROID-X_31_07_2012.img) to be written to the SD card (note: because you started ImageWriter as administrator the starting point when selecting the image file is the administrator's home folder so you need to change to your own home folder to select the image file)

Select the target device to write the image to (your device will be something like "/dev/mmcblk0" or "/dev/sdc")
Click the "Write to device" button

Wait for the process to finish and then insert the SD card in the ODROID
