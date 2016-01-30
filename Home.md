# [Informacje o projekcie LMS Plus](https://github.com/lmsgit/lms/wiki/Informacje-o-projekcie-LMS-Plus)

**Latest versions**

[1.11.19.5 (LMS Plus)](https://github.com/chilek/lms-plus/archive/v1.11.19.5.tar.gz)  
[1.11.19](https://github.com/lmsgit/lms/archive/LMS_011119.zip)  
[1.11.18](https://github.com/lmsgit/lms/archive/LMS_011118.zip)  
[1.11.17](https://github.com/lmsgit/lms/archive/LMS_011117.zip)  
[1.11.16](https://github.com/lmsgit/lms/archive/LMS_011116.zip)  
[1.11.15](https://github.com/lmsgit/lms/archive/LMS_011115.zip)  
[1.11.14](https://github.com/lmsgit/lms/archive/LMS_011114.zip)  

**GIT repo**  

[Go to GIT repo](https://github.com/lmsgit/lms/)  

**Install latest development version in Debian packages (build daily)**

`echo "deb http://apt.ramocki.pl/ unstable/" > /etc/apt/sources.list.d/lms.list `

`wget -O - -q http://apt.ramocki.pl/pub.gpg.key |apt-key add -`

`apt-get update`

`apt-get install lms`

**Build own Debian packages**

`git clone https://github.com/lmsgit/lms.git`

`cd lms`

`dpkg-buildpackage`
