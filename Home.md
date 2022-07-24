
This is a program I made to automatically restart the voice recording service on a PABX for a company I worked for. The issue they had was the voice recording service kept stopping. This script would check to see if it was running or stopped, if stopped it would turn it on and email set email addresses about the switch. the scrpit was written in python and selenium. It uses a headless browser to login into the device and configure it.

It is most likely this will not work on your system without a few tweaks.

