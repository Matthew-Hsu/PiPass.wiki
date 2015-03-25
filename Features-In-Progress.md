# Features In Progress
<b>FatMagic's Homepass Database</b>

Looking back at everything, I am not sure if using XML was necessarily the best decision. I am considering moving over to JSON as there tends to be better API support. I have a mini proof of concept already, but using Google's Spreadsheet API, I can pull data as a JSON directly from a spreadsheet. Though, the only caveat is that the data on the spreadsheet should be relatively clean (e.g., just the column names with its corresponding data).

What this means to everyone who uses this, is that we could technically have a shared database where we pull all our Nintendo Zones from. If FatMagic decides to have some tabs that contain clean data, we could all pull data from that one source and have a community driven list. Even if this does not happen, anyone can create their own Google Spreadsheet and pull data from there instead. Editing the list would be a process that exists out of PiPass, for example, but the advantage would be that you could share lists and always have a backup of that list. Plus, Google Spreadsheet is quite UI friendly.

I don't really have a time frame for this feature, but I can already pull data, so the actual work should not take too long. I would, however, have to rework some of the code in PiPass.