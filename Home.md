# Running the Honeypot Administration Tool (HAT)
The intent of this page is to offer some examples of execution of the HAT.


## Honeypot Administration Tool Overview
The Honeypot Administration Tool (HAT) is a tool created by and for the Malware Evaluation Team (MET) to more efficiently perform some of the administration tasks required by the honeypots used for capturing malware samples from the wild. The HAT has several capabilities available for use currently, and more can be added in each update. Some of these capabilities can be used by standard system users, while some can only be used by system administrators (because these capabilities require system administrator/superuser permissions).

Currently, the HAT is designed to be used for the administration of dionaea honeypots. Compatibility with other honeypots could be added in the future, but dionaea has been chosen because it captures binaries of the malware used.

Currently, the HAT has been tested, with its current capabilities, on the most recent version of REMnux (based on Ubuntu 18.04:bionic).

***


## Example Uses
A screenshot can be found at the bottom of this section, showing an example execution flow of the HAT. The following are examples of uses of the HAT:

### Displaying Current Malware Sample Count
The HAT can be used to display the current number of malware samples caught by the dionaea honeypot. To accomplish this, simply run the HAT and the first output from the tool will contain the current number of malware samples captured by the dionaea honeypot.

### Managing the dionaea Log File
The HAT can be used to manage the dionaea log file. Once the size of the dionaea log file reaches 2.0 gigabytes, the dionaea honeypot tends to stop capturing samples. To enable the honeypot to capture samples again, the dionaea log file can be deleted and re-created as an empty file that can be immediately added to once more by dionaea.

To allow the user to manage the size of this file, the HAT outputs the current size of the dionaea log file and then asks the user if it should be emptied. Resetting of the dionaea log file requires administrator/superuser privileges.

### Viewing an Up-To-Date List of Binaries
The HAT can be used to view the current list of binary files caught by the dionaea honeypot. There are three options available to be selected at this stage of executing the HAT: 1) the Filtered list, 2) the Unfiltered list, and 3) No list.

1. The Unfiltered list shows all of the files present in the directory where dionaea stores the binary files that it catches.
2. The Filtered list shows only the files with a size larger than zero (because the Unfiltered list contains empty files created by dionaea).
3. The No list option skips the printing of the list of binary file names and moves onto the next stage of execution of the HAT.

### Copying Captured Binaries to a New Directory
The HAT can be used to copy the binaries captured by dionaea into a new directory. This capability has only been tested with system administrator/superuser privileges. If this capability is used, the HAT will prompt for the source directory of the binaries (for compatibility purposes with other honeypots and use cases) and the destination directory for the binaries.

### Running VirusTotal Scans on Binaries
The HAT can be used to run scans of the captured binaries using the VirusTotal API and the script created by doomedraven on GitHub. This capability, if used, will print out the results of the VirusTotal scans to the standard output and simultaneously create a file to store the VirusTotal scans.

![Screen Shot 2020-09-08 at 1 39 54 PM](https://user-images.githubusercontent.com/62209904/92515757-c0056e00-f1d9-11ea-818b-2c2a4b196d68.png)

***

## Ideas for Feature Additions
The capabilities of the HAT can be expanded in the future. The following are ideas of possible additions of capabilities that may provide some value. As more capabilities seem useful to add to the HAT in the future, they can be added to the list here for further review and development. The list of these proposed new capabilities can be found below.

1. Automated transmission of the malware sample VirusTotal scans to administrators.
2. A capability to develop periodically-timed VirusTotal scans (a user-friendly interface for developing cron jobs).
3. Automated backup and removal of the dionaea log file, activated once the log file reaches 2.0 GBs. (Problem: How to prevent the inevitable clogging of storage space that this capability would cause?)

## Summary of Honeypot Administration Tool
The HAT is intended to streamline the process of carrying out several of the recurring tasks that must be completed when overseeing dionaea honeypots. In the future, compatibility can be added for other honeypot variants. As more capabilities become necessary, they can be added to the HAT.

This tool can be used as a standard, step-by-step process to be executed daily by honeypot administrators to ensure continued healthy functioning of dionaea honeypots. Keeping the honeypots healthy will ensure a continual inward flow of new malware binary samples for research by the Malware Evaluation Team.