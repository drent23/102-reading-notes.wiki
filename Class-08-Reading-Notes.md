# Readings: Virtualization of Windows OS [What is an ISO file?](https://www.lifewire.com/iso-file-2625923): Only read sections 1.1 - 1.4 inclusively.

## What is an ISO File?
- ISO files, or images, are small files that are able to hold the contents of an entire optical disk.  They're used to transfer large files, like operating systems across a network or the Internet. Source: (https://www.lifewire.com/iso-file-2625923)

## How do you write an ISO file to a CD, DVD, or removable media (like a thumb drive)?
- In order to write an ISO file to a cd/dvd or removable media, you'd have to ensure it's blank/formatted, double click the ISO file, and follow the prompts which are usually user friendly. 

## How do you create an ISO file?
- In order to create an ISO file in Windows, you'd most likely need additional software like BurnAware, IsoDisk, or ImgBurn.  After downloading and installing whatever tool you use to burn ISOs from cds/dvds, you would then copy the contents of the optical disk to an ISO image. 
- If using a Mac or Linux, you'd use the Disk Utility, choose where the file/image is coming from and name it, then use some CLI in the terminal - ie hdiutil convert /path/originalimage.cdr -format UDTO -o /path/convertedimage.iso. Source: (https://www.lifewire.com/how-to-create-an-iso-image-file-from-a-dvd-bd-or-cd-2625180)

## How do you mount an ISO file?
- If you have Windows 10 or 11, you simply right click the file and select "Mount."  If not, you'd have to open the file using what's known as a disk emulator and then selecting a drive letter in order for it to "emulate" a disk drive. 

## Things I want to know more about
- I honestly would enjoy doing this so I'm looking forward to the lab!