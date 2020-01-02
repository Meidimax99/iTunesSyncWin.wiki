# Purpose
I needed a quick way to synchronise my iTunes Library on my Home Windows Machine with my Library on my Laptop. That needed to be one-sided only, since new Music would generally be added to my Home System and not my Laptop.

# Implementation
The file transmission uses a shared folder via the local network. In order to run the script only when the right network is connected I am using the windows task scheduler with a custom event trigger. This event trigger will run a JavaScript file with WScript. This js File is executing the sync.exe which is what actually syncronises the directories and returns the newly added paths as Stdout. Now the folderScan.js that started the sync.exe will take that output and uses it with the iTunes COM for windows to add those new directories to your iTunesLibrary, so no manual adding of the files is required.

# Requirements
If you want to fit the script to your own system you will have to make some changes in order for it to work.
Generally, you will need python3 and dirsync installed on both your systems, and additionally pyinstaller on the system you are building this script for yourself.