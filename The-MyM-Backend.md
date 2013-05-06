[Home](https://github.com/srz2/CSC470/wiki) //
[Project Documents](https://github.com/srz2/CSC470/wiki/Project-Documents) //
[Developers](https://github.com/srz2/CSC470/wiki/Developers) //
[Technical Strategy](https://github.com/srz2/CSC470/wiki/Technical-Strategy) //
[Guides](https://github.com/srz2/CSC470/wiki/Guides) //
[Meeting Notes](https://github.com/srz2/CSC470/wiki/Meeting-Notes) //
[Feature Log] (https://github.com/srz2/CSC470/wiki/Feature-Log)
* * *

# EC2

The MyM backend runs on EC2, specifically, an EC2 micro instance running the Amazon Linux AMI.

To prep a fresh AMI for use, use the following guide. Substitute appropriate current version numbers as necessary.

``` bash
// update defaults
sudo yum update

// install basics
sudo yum install git
sudo yum install gcc
sudo yum install gcc-c++
sudo yum install make.x86_64
sudo yum install openssl097a.x86_64
sudo yum install openssl-static.x86_64
sudo yum install python-devel
sudo yum install sqlite-devel

// install rvm
bash -s stable < <(curl -s https://raw.github.com/wayneeseguin/rvm/master/binscripts/rvm-installer)
echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bash_profile
source ~/.bash_profile
rvm install 1.9.3 && rvm use 1.9.3 (workaround if fails because of patch - run "rvm get head" and then "rvm install 1.9.3 --autolibs=3")
rvm rubygems latest

// install mym dependancies
gem install aws-sdk
gem install rails
gem install therubyracer
```

# S3

set Identifier:
```text
latitude_longitude_title_username_timestamp
(eg. 3.546318_-69.960938_Bike Ride_adamc_1366135254)
```

set Content-Type:
```text
image/png
audio/mpeg
video/mp4
text/plain
```

set Caption:
```text
lalala
```

This schema is used so that the mapview only has to query S3. When a user wants to view a moment in more detail, the additional data (namely, comments) will be accessed from RDS via the Rails server.

# Rails

Detach the server:
```bash
rails s -d 
```
Kill a detached server:
```
cat tmp/pids/server.pid
kill -9 [pid]
rm tmp/pids/server.pid
```