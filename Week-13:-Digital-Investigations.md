# Module #13: 'Intro to Digital Forensics'
Lecture Slides: [Link](https://docs.google.com/presentation/d/17cAjnwBDG6o_9jf6SttA2IfgjukZrbJTC6sEN89A-mw/edit?slide=id.ge546415ea0_2_84#slide=id.ge546415ea0_2_84)
Date: 11/17 - 11/21



## Vocab --
### Digital Forensics
- the application of computer science and investigative procedures involving the examination of digital evidence
- the process of extracting evidence from computers and electronic devices
- usually for cyber crimes, but it can be for others too
### Artifacts
- anything that can be used as evidence in a case: process execution, information about the device, apps, folders, internet connections, and others
### Patent Evidence
- evidence that is immediately visible
### Latent Evidence
- Evidence that must be extracted an/or found
- digital forensics artifacts often fall under this category

### Common Artifacts
- Event Logs: found in C:\Windows\System32\winevt\Logs. shows the various events on the machine (power on/off, logon/off, remote access)
- File System: has its own view in Axiom Examine. Has all of the files on the drive, takes special note of user files (docs, downloads, desktop)
- Web related: any browser use on the device, includes google searches and history for all browsers and more
### Logs to look for (Event IDs)
- Power events (on/off)
- Event ID 6005: The Event Log service was started (system boot)
- Event ID 6006: The Event Log service was stopped (clean shutdown)
- Event ID 6008: Unexpected shutdown (system crash or power loss)
- Event ID 1074: System shutdown initiated by a user or process
- LOGON/OFF
- Event ID 4624: Successful logon
- Event ID 4625: Failed logon attempt
- Event ID 4634: Logoff
- Event ID 4647: User-initiated logoff
- Event ID 4648: Logon using explicit credentials (RunAs)
- Event ID 4672: Special privileges assigned to new logon (admin rights)
- Remote Access events
- Event ID 4624 Type 10: Remote Desktop logon (as mentioned above)
- Event ID 4778: Remote Desktop session reconnected
- Event ID 4779: Remote Desktop session disconnected
- Event ID 21: Remote Desktop Services: Session logon succeeded
- Event ID 24: Remote Desktop Services: Session disconnected
- Event ID 25: Remote Desktop Services: Session reconnection succeeded




### Magnet AXIOM
- AXIOM is a highly popular forensics tool that Champlain students have free access to
- used for desktop, mobile, and cloud forensics
### Autopsy
- free and open source
- many resources for learning online




## Main Ideas --
### Artifacts vs Evidence
- judges and lawyers decide what is evidence, artifacts are things that COULD be used as evidence
### tools
- Axiom Examine, EnCase, FTK, X-Ways, Autopsy
## Useful Commands --

### Visuals -- 

