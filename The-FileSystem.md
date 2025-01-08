# How the filesystem works (and curiosities)

## How works
the filesystem works with a magic number and a header to identify and save information of a file originally the filesystem was from the kernel but i have make HeaderFs and now it is a copy-paste from it

### -Header
####    - MAGIC_NUMBER 0xF6F3 (this number say's to the system "¡Hey! i'm a file")
####    - NS 1 how many sectors is for the file
####    - NAME_POS 3 where is the name 
####    - DATA_BEGIN 27 where the data begin's


##### -----------#### IMPORTANT ####--------- 
### THE FILESYSTEM USES UINT16_T
##### -----------#### IMPORTANT ####---------

-then all the things are easy-

-the filesystem uses a func to read all the disk and list the files-