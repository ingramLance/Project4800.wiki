# Introduction
The overall Idea is to create a website that draws from API the data for stock markets and other useful investing and budgeting tools
## Start of the server
* Created the Apache server the new goal is to harden it as well as the mySQL.
## First steps of hardening
* Altered the files of the server to block access to the OS and other data that is important such as port and server version.
* Added a firewall with firewalld and allowed access to ports 80 and 443
  * Need to adjust access/flow in and out of the ports.
* Added an SSL Key for encryption for later creating an HTTPS signature