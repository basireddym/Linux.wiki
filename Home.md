Welcome to the Linux wiki!

commands

# delete all files smaller than a certain size in all subfolders?

find . -name "*.tif" -type 'f' -size -160k -delete
find . -type f -size -1M -exec rm {} +

Run the command without -delete first to verify that the correct files are found.

Note the - before 160k. Just 160k means exactly 160 kilobytes. -160k means smaller than 160 kilobytes. +160k means larger than 160 kilobytes.

The -type 'f' forces the command to only act on files and skip directories. this would avoid errors if the path contains folders with names that match the pattern *.tif.

# How to identify same-content files on Linux
https://www.networkworld.com/article/3390204/how-to-identify-same-content-files-on-linux.html#:~:text=Probably%20the%20easiest%20way%20to,extra%20lines%20are%20in%20backup.


dmesg command - https://linuxize.com/post/dmesg-command-in-linux/

netstat command

apparmor - https://ubuntu.com/server/docs/security-apparmor

