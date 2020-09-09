## Overview
The Modern Honeypot Network tool greatly simplifies and accelerates the deployment of honeypots, but that does not mean that deployment with this tool is without some complications. The main issue being run into currently while deploying dionaea honeypots onto modern Ubuntu systems is a dependency issue with a package called libemu. This library, like the dionaea software, is relatively old and does not have much modern documentation. Due to this, the Malware Evaluation Team (MET) has had to experiment with different configurations of the software to have it install properly.

## Using the Web Interface of MHN
Assuming that the Modern Honeypot Network (MHN) software is fully installed and functional (if it is not, request creation of a guide on setting up and installing MHN), the web interface of this software can be accessed by opening the internet browser and navigating to the computer’s IP address. To find the relevant IP address, open the Terminal and enter the following command:

`hostname -I`

This command will show all of the computer’s IP addresses (likely one local address, which likely begins with 127.*). If there are multiple addresses listed, feel free to try them all (there should not be too many). All IP addresses used in experiments run by the MET so far have begun with 192.* (e.g. 192.168.169.9). These addresses are local IP addresses, so the addresses will not necessarily be the same for all installations (due to dynamic IP address assignment, etc.). Due to this, be sure to check the IP address if there are any issues with accessing the web interface. If the IP address has changed since installation, it may be worth considering the use of a fixed IP address (which is typically a setting found in routers).

Once a connection has been established with the MHN server, a page should be displayed prompting for the input of login credentials. Once the proper credentials have been input (which should have been set during the installation process for MHN), the MHN dashboard should be displayed.

![Screen Shot 2020-09-09 at 10 31 06 AM](https://user-images.githubusercontent.com/62209904/92619788-93a82b00-f287-11ea-8c51-914c539d1493.png)

Now, the Deploy tab along the top (inside the toolbar of the page), can be clicked to navigate to the Deploy Management page. On this page, a deployment script can be selected from the Select Script dropdown menu. Once the desired deployment script is selected from the Select Script dropdown menu, the relevant deployment command and script will be displayed on the page. To complete the deployment of the honeypot, dionaea in this case, the deployment command can be copied from the Deploy Command section of this page and pasted into the command line of the system where the honeypot deployment is desired. Ensure that the provided IP address in the deployment command is replaced with the IP address of the MHN server (in the screenshot below, the default IP address is 72.242.35.32). The deployment command will look different for each MHN installation because of the key provided at the end of the command, as well as the default IP address provided.

> TIP: The deployment command is intended to be executed in the command line of the system where the honeypot is intended to run (e.g. a Raspberry Pi sensor). To accomplish this, it is recommended that SSH be used to connect to the remote system (the Raspberry Pi) from the MHN system (e.g. a separate computer from the Raspberry Pi/honeypot). For this to work, ensure that an SSH server is running on the Raspberry Pi and use the ssh command on the MHN system (if it is a Linux system), or use PuTTY (if on a Windows system). Contact a fellow team member if further clarity is needed for this section.


![Screen Shot 2020-09-09 at 10 34 08 AM](https://user-images.githubusercontent.com/62209904/92620201-00bbc080-f288-11ea-95a2-03203c1d2175.png)
