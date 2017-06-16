Steps:
1. Pulling ubuntu docker image from repo.
2. Change repository from archive.ubuntu.org --> ftp.daum.net
3. apt-get update
4. Install basic utils: vim, git, ...
5. Install JAVA
6. Install Arcus dependencies: build-essential autoconf automake libtool libcppunit-dev python-setuptools python-dev
7. Clone and Build
8. Error - command not found: ant --> apt-get install ant
9. Rebuild
10. Setup a local cache cloud with conf file.
11. Error - command not found: nc --> apt-get install netcat
12. Test


Result Docker Image(Docker Hub link): https://hub.docker.com/r/madstein/arcus-ubuntu/

Result Screenshots:
![](https://dl.dropbox.com/s/sbs2zmcigr09h00/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202017-06-16%20%EC%98%A4%ED%9B%84%208.41.42.png?dl=0)
![](https://dl.dropbox.com/s/l1dg5a37wx403l0/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202017-06-16%20%EC%98%A4%ED%9B%84%208.42.13.png?dl=0)


References:
- How to install JAVA on ubuntu https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get
- Arcus README.md https://github.com/naver/arcus