[Home](https://github.com/srz2/CSC470/wiki) //
[Project Documents](https://github.com/srz2/CSC470/wiki/Project-Documents) //
[Developers](https://github.com/srz2/CSC470/wiki/Developers) //
[Technical Strategy](https://github.com/srz2/CSC470/wiki/Technical-Strategy) //
[Guides](https://github.com/srz2/CSC470/wiki/Guides) //
[Meeting Notes](https://github.com/srz2/CSC470/wiki/Meeting-Notes) //
[Feature Log](https://github.com/srz2/CSC470/wiki/Feature-Log) //
[Final Report](https://github.com/srz2/CSC470/wiki/Final-Project-Report)
* * *

# EC2

The MyM backend is a Rails server running on EC2, specifically, an EC2 micro instance running the Amazon Linux AMI. Rails accesses RDS and SES resources using IAM.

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

### Rails

The Rails runtime environment is set in ```~/.bash_profile```.

Running the server in detached mode:
```bash
rails s -d 
```

Kill a detached server:
```bash
cat tmp/pids/server.pid
kill -9 [pid]
rm tmp/pids/server.pid
```

# SES

For SES functionality an SES verified sending address will need to be setup, ideally with "production access" sending limits (10k/day, 5/s). This address can then be used within Rails (```app/mailers/user_mailer.rb```) to send the welcome and friend request emails.

# RDS

SQLite is fine for the testing and development environments in Rails, but for production, an RDS instance should be provisioned.

MyM is currently using a 5GB db.t1.micro running MySQL, but of course this is flexible.

Once the instance is available (it can take ~20mins to become accessible after provisioning), the ```config/database.yml``` can be edited to access RDS for production. Don't put the access credentials directly in the YAML though: set them in your ```~/.bash_profile``` (or equivalent).

# S3

No setup is required on for S3 aside from provisioning a bucket and changing the references to that bucket in the iOS code. For interest's sake, however here is the information on how S3 storage is organized.

Moment data is stored flat in an S3 bucket as follows:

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

# IAM

IAM is used throughout the application ecosystem to manage access to the various AWS resources.

A user profile should be set up to limit the server's access to RDS and SES, and a similar arrangement should be made with iOS's access to S3.

iOS accesses the core MyM functionality through HTTP requests, so it's access is inherently limited. By keeping core functionality within the AWS infrastructure, we can maximize security and reduce possible entrypoints for malicious attacks.