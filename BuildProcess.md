# Task Scheduler
For this part, i completeley relied on [this](https://superuser.com/a/262880) SuperUser Thread. But this didnt actually work for me initially. Luckily a followup answer actually provided a solution, using a [custom Trigger](https://github.com/Meidimax99/iTunesSyncWin/blob/master/taskScheduler.txt) to start the script.
Your action for the custon Task will be simply 'wscript' in "Program" and as a Argument the absolute path to your folderScan.js

# folderScan.js
In here you will only have to adjust the paths to fit your situation

# sync.py
Here are also paths that need to be adjusted to your system. If that is done, build the .py to a .exe using pyinstaller --onefile ./sync.py. You wont need the sync.py anymore.


