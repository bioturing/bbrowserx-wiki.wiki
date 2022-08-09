## BBrowserX - GPU enterprise version installation guide
This edition of the installation guide describes the installation process of BioTuring&reg; Browser X (BBrowserX) for supported Linux distributions
## 1. Introduction
BBrowserX is a GPU-accelerated single-cell platform developed by BioTuring&reg;. It enables dramatic increases in single-cell analysis computing performance by harnessing the power of the graphics processing unit (GPU).
<br/>

### 1.1. Pre-Installation Requirements

Before installing the BBrowserX on Linux, some pre-installation steps are required:
- The system has one or multiple NVIDIA GPU(s) (at least 16 GB memory per GPU)
- The system is running a supported version of Linux
- The system has build tools such as make, gcc installed
- SSL certificate and a domain name for users to securely access the platform on the web browser

**Note**: The ideal system that we recommend for most companies is AWS [g5.8xlarge](https://aws.amazon.com/ec2/instance-types/g5/)

### 1.2. OS Support Policy

- BBrowserX support for Ubuntu 18.04.x, Ubuntu 20.04.x, Ubuntu 22.04.x, RHEL 7.x, RHEL 8.x, RHEL 9.x and CentOS 7.x.
- BBrowserX supports a single and latest Debian release version - as this is the only version of Debian that has CUDA support. For Debian release timelines, visit https://wiki.debian.org/DebianReleases.

Refer to the support lifecycle for these supported OSes to know their support timelines and plan to move to newer releases accordingly.

### 1.3. Installer Formats

BBrowserX is available in three formats for installation on Linux distributions
- Terraform scripts (for AWS EC2 deployment)
- Prebuilt binary files
- Docker image

## 2. Terraform scripts
This section includes instructions for automatically deploying BBrowserX on supported Linux distributions using Terraform.\
AWS EC2 is the currently supported cloud infrastructure. For other infrastructures, please contact us at [support@bioturing.com](mailto:support@bioturing.com).

**Note**: We suggest running the following instructions on a Linux-based laptop/computer/server. Internet connection is required.

### 2.1. Installation steps
1. Install [Terraform](https://www.terraform.io/downloads).

2. Install [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

3. Configure AWS credentials. Your credentials should have sufficient permissions to create an AWS EC2 instance. For example:
```
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```
4. Make a working directory and go to that directory
```
mkdir ~/deploy
cd ~/deploy
```
5. Create a key pair for remotely accessing the server during installation. The key pair will be created on your default region.
```
aws ec2 create-key-pair --key-name MyKeyPair --query 'KeyMaterial' --output text | out-file -encoding ascii -filepath MyKeyPair.pem
```
6. Clone BioTuring terraform source code.
```
git clone https://github.com/bioturing/bbrowserx-terraform.git
cd bbrowserx-terraform
```
7. Prepare an SSL certificate with two files: `yourcompany.com.crt` and `yourcompany.com.key`. Copy them to the `config` directory inside the ```bbrowserx-terraform``` directory.
```
mkdir -p bbrowserx-terraform/config/etc/ssl/certs
mkdir -p bbrowserx-terraform/config/etc/ssl/private

cp <your location>/yourcompany.com.crt bbrowserx-terraform/config/etc/ssl/certs
cp <your location>/yourcompany.com.key bbrowserx-terraform/config/etc/ssl/private

chmod 400 bbrowserx-terraform/config/etc/ssl/certs/yourcompany.com.crt
chmod 400 bbrowserx-terraform/config/etc/ssl/private/yourcompany.com.key
```
8. Run
```
terraform init
```
to initialize a working directory containing Terraform configuration files

9. Run
```
terraform apply -auto-approve\
  -var "bioturing_token=yourtoken" \
  -var "domain=yourcompany.com" \
  -var "key_name=MyKeyPair" \
  -var "private_key=~/deploy/MyKeyPair.pem"
```
to proceed to create the required resources and install BBrowserX.

10. Once this is complete, the instance public IPv4 address can be obtained using:
```
terraform output -raw instance_public_ip
```
11. Map the instance public IPv4 to a domain name using your domain provider name (e.g Namecheap).
12. BBrowserX is up and running. The platform can be accessed at https://yourcompany.com/t2d_index_tool/
<br />

### 2.2. Available parameters

- **bioturing_token: *string, required***\
 A token is provided by BioTuring for authenticating API calls to the BioTuring server.
- **domain: *string, required***\
A domain name for users to access the private Talk2Data platform through the web interface.
- **key_name: *string, required***\
The name of the AWS key to use for the created instance(s).
- **private_key: *string, required***\
The private key is associated with the instance key.
- **environment: *string, optional***\
Can be development or production.
- **port: *number, optional***\
*default=3000*\
A number from the range 1024 - 65535 to specify the port where the private Talk2Data process is running on.
- **htpasswd: *string, optional***\
*default=admin:\$apr1\$c4jacuLY$ulHszg0B7fcO0u\*\*\*\*\*\*\*\**\
A string contains the username and encrypted password for nginx authentication. Can be generated using the command `htpasswd -n username`\
For the default username and password, please contact [support@bioturing.com](mailto:support@bioturing.com)
- **region: *string, optional***\
*default=us-west-2*
AWS EC2 region. Refer to this [link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-available-regions) for a full list of the region.
- **instance_type: *string, optional***\
*default=g5.8xlarge*
AWS EC2 Accelerated Computing instance. We recommend choosing [G5 instance](https://aws.amazon.com/ec2/instance-types/g5/).
- **root_block_device_type: *string, optional***\
*default=gp2*
The root block device type of the instance. Can be standard, gp2, gp3, io1, io2, sc1, or st1.
- **root_block_device_size: *number, optional***\
*default=128*
The root block device size of the instance in GiBs.
- **max_ingress_rules: *number, optional***\
*default=60*
The maximum number of ingress rules per security group.
- **ssh_ingress_ip_ranges: *list(string), optional***\
*default=[]*
The CIDR blocks to allow SSH access.
- **https_ingress_ip_ranges: *list(string), optional***\
*default=[]*
The CIDR blocks to allow HTTPS access.
- **additional_ssh_ingress_ip_ranges: *list(string), optional***\
*default=[]*
CIDR blocks to always append to the SSH ingress CIDR list.
- **additional_https_ingress_ip_ranges: *list(string), optional***\
*default=[]*
CIDR blocks to always append to the HTTPS ingress CIDR list.
- **ebs_size: *number, optional***\
*default=1024*
The size of the EBS volume in GiBs.
- **ebs_type: *string, optional***\
*default=gp2*
The type of EBS volume. Can be standard, gp2, gp3, io1, io2, sc1, or st1.
- **final_snapshot: *bool, optional***\
*default=false*
If true, a snapshot will be created before volume deletion. Any tags on the volume will be migrated to the snapshot. By default set to false.
- **ssh_timeout: *string, optional***\
*default=5m*
The timeout to wait for the connection to become available. Should be provided as a string (e.g., \"30s\" or \"5m\")

## 3. Prebuilt binary files
This section includes instructions for deploying BBrowserX on supported Ubuntu 20.04.x using prebuilt binary files.\
For other OSes installations, please contact us.\
**Note**: We suggest starting from scratch to avoid package/driver conflicts.

1. Install NVIDIA CUDA Toolkit 11.7.

Run the commands below to install NVIDIA CUDA Toolkit 11.7 on Ubuntu 20.04.x:
```
wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda_11.7.1_515.65.01_linux.run
sudo sh cuda_11.7.1_515.65.01_linux.run
```
2. Install nginx.

Run
```
sudo apt update
sudo apt install nginx apache-utils2
```
3. Make sure that /dev/shm size is at least half of physical memory.\
To change the configuration for /dev/shm, add one line to /etc/fstab. For example, if the system has 128 GB of physical memory:
```
tmpfs /dev/shm tmpfs defaults,size=64g 0 0
```
Run the command below to make the change immediately:
```
sudo mount -o remount /dev/shm
```
4. Generate a htpasswd file for providing basic authentication on the admin and IAM page. Only the administrator should know these credentials.
```
sudo htpasswd -c /etc/nginx/.htpasswd yourusername
```
5. Prepare an SSL certificate with two files: `yourcompany.com.crt` and `yourcompany.com.key`. Copy them to the default directory of the OS.
```
sudo cp yourcompany.com.crt /etc/ssl/certs/yourcompany.com.crt
sudo cp yourcompany.com.key /etc/ssl/private/yourcompany.com.key
sudo chmod 400 /etc/ssl/certs/yourcompany.com.crt
sudo chmod 400 /etc/ssl/private/yourcompany.com.key
```
6. Create an nginx configuration file.
```
sudo touch /etc/nginx/sites-enabled/yourdomain.com
```
7. Configure the file. Below is an example:
```
server {
    listen 0.0.0.0:80;
    server_name yourcompany.com www.yourcompany.com;
    return 301 https://yourcompany.com$request_uri;
}
server {
    listen 0.0.0.0:443 ssl http2;
    server_name yourcompany.com www.yourcompany.com;
    if ($host = 'www.yourcompany.com' ) {
        rewrite  ^/(.*)$  http://yourcompany.com/$1  permanent;
    }
    ssl_certificate /etc/ssl/certs/yourcompany.com.crt;
    ssl_certificate_key /etc/certs/yourcompany.com.key;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:20m;
    ssl_prefer_server_ciphers on;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH;
    ignore_invalid_headers off;
    client_max_body_size 0;
    client_body_timeout 1d;
    proxy_buffering off;
    proxy_read_timeout 1d;
    proxy_connect_timeout 1d;
    proxy_send_timeout 1d;
    location /t2d_iam {
        auth_basic "Private Property";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://127.0.0.1:3000/t2d_iam/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
    location /t2d_admin_server {
        auth_basic "Private Property";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://127.0.0.1:3000/t2d_admin_server/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
    location = / {
        rewrite ^(.*)$ /home$1 permanent;
        proxy_pass http://127.0.0.1:3000/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
    location / {
        proxy_pass http://127.0.0.1:3000/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
}
```
8. Restart the nginx service.
```
sudo systemctl restart nginx.service
```
9. Create default directories to store user data. We highly recommend using persistent storage for these directories. In the commands below, we use an empty EBS volume.
```
sudo mkfs -t ext4 /dev/nvme2n1
sudo mkdir /data
sudo mount /dev/nvme2n1 /data
sudo mkdir /data/app_data
sudo mkdir /data/user_data
```
10. Create a configs.json file.
```
sudo touch /data/app_data/configs.json
```
Below is the file content. All the keys are required.\
Remember to change the `port`, `token`, and `base_url` to appropriate values.
```
{
    "host": "0.0.0.0",
    "port": 3000,
    "has_gpu": "TRUE",
    "private_t2d_host": "https://update.bioturing.com",
    "user_data": "/data/user_data",
    "base_url": "https://yourcompany.com",
    "validation_string": "",
    "datapath": "/data/app_data/t2d_data",
    "temppath": "/data/app_data/t2d_temp",
    "logspath": "/data/app_data/t2d_logs",
    "token": yourbioturingtoken
}
```
11. Download `bbrowserx_controller` and `bbrowserx_router` to `app_data` directory.
```
cd /data/app_data/
sudo wget https://bioturingpublic.s3.us-west-2.amazonaws.com/bbrowserx_controller
sudo wget https://bioturingpublic.s3.us-west-2.amazonaws.com/bbrowserx_router
sudo chmod +x bbrowserx_controller
sudo chmod +x bbrowserx_router
```
12. Install tmux:

Run the command below to install tmux for running the BBrowserX as a background process
```
sudo apt install tmux
```
13. Open a new tmux session on the `app_data` directory
```
 cd /data/app_data/
 tmux new -s bbrowserx
```
14.  On the terminal inside the tmux session, run the below command:
```
sudo ./bbrowserx_controller --configure configs.json
```
Wait for a few minutes for the platform to download all of the required services.\
After that, BBrowserX is up and running. The platform can be accessed at https://yourcompany.com/t2d_index_tool/
## 4. Docker image
This section includes instructions for deploying BBrowserX on supported Ubuntu 20.04.x using docker.\
For other OSes installations, please contact us.\
**Note**: We suggest starting from scratch to avoid package/driver conflicts.

1. Install NVIDIA CUDA Toolkit 11.7.

Run the commands below to install NVIDIA CUDA Toolkit 11.7 on Ubuntu 20.04.x:
```
wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda_11.7.1_515.65.01_linux.run
sudo sh cuda_11.7.1_515.65.01_linux.run
```
2. Install docker.
```
curl https://get.docker.com | sh
sudo systemctl --now enable docker
```
3. Install the NVIDIA container toolkit.
```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
  && curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt update
sudo apt install nvidia-docker2
sudo systemctl restart docker
```
4. Install nginx.

Run
```
sudo apt update
sudo apt install nginx apache-utils2
```
5. Make sure that /dev/shm size is at least half of physical memory.\
To change the configuration for /dev/shm, add one line to /etc/fstab. For example, if the system has 128 GB of physical memory:
```
tmpfs /dev/shm tmpfs defaults,size=64g 0 0
```
Run the command below to make the change immediately:
```
sudo mount -o remount /dev/shm
```
6. Generate a htpasswd file for providing basic authentication on the admin and IAM page. Only the administrator should know these credentials.
```
sudo htpasswd -c /etc/nginx/.htpasswd yourusername
```
7. Prepare an SSL certificate with two files: `yourcompany.com.crt` and `yourcompany.com.key`. Copy them to the default directory of the OS.
```
sudo cp yourcompany.com.crt /etc/ssl/certs/yourcompany.com.crt
sudo cp yourcompany.com.key /etc/ssl/private/yourcompany.com.key
sudo chmod 400 /etc/ssl/certs/yourcompany.com.crt
sudo chmod 400 /etc/ssl/private/yourcompany.com.key
```
8. Create an nginx configuration file.
```
sudo touch /etc/nginx/sites-enabled/yourdomain.com
```
9. Configure the file. Below is an example:
```
server {
    listen 0.0.0.0:80;
    server_name yourcompany.com www.yourcompany.com;
    return 301 https://yourcompany.com$request_uri;
}
server {
    listen 0.0.0.0:443 ssl http2;
    server_name yourcompany.com www.yourcompany.com;
    if ($host = 'www.yourcompany.com' ) {
        rewrite  ^/(.*)$  http://yourcompany.com/$1  permanent;
    }
    ssl_certificate /etc/ssl/certs/yourcompany.com.crt;
    ssl_certificate_key /etc/certs/yourcompany.com.key;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:20m;
    ssl_prefer_server_ciphers on;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH;
    ignore_invalid_headers off;
    client_max_body_size 0;
    client_body_timeout 1d;
    proxy_buffering off;
    proxy_read_timeout 1d;
    proxy_connect_timeout 1d;
    proxy_send_timeout 1d;
    location /t2d_iam {
        auth_basic "Private Property";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://127.0.0.1:3000/t2d_iam/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
    location /t2d_admin_server {
        auth_basic "Private Property";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://127.0.0.1:3000/t2d_admin_server/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
    location = / {
        rewrite ^(.*)$ /home$1 permanent;
        proxy_pass http://127.0.0.1:3000/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
    location / {
        proxy_pass http://127.0.0.1:3000/;
        proxy_intercept_errors on;
        error_page 404 /404_not_found;
    }
}
```
10. Restart the nginx service.
```
sudo systemctl restart nginx.service
```
11. Create default directories to store user data. We highly recommend using persistent storage for these directories. In the commands below, we use an empty EBS volume.
```
sudo mkfs -t ext4 /dev/nvme2n1
sudo mkdir /data
sudo mount /dev/nvme2n1 /data
sudo mkdir /data/app_data
sudo mkdir /data/user_data
```
12. Create a configs.json file.
```
sudo touch /data/app_data/configs.json
```
Below is the file content. All the keys are required.\
Remember to change the `port`, `token`, and `base_url` to appropriate values.
```
{
    "host": "0.0.0.0",
    "port": 3000,
    "has_gpu": "TRUE",
    "private_t2d_host": "https://update.bioturing.com",
    "user_data": "/data/user_data",
    "base_url": "https://yourcompany.com",
    "validation_string": "",
    "datapath": "/data/app_data/t2d_data",
    "temppath": "/data/app_data/t2d_temp",
    "logspath": "/data/app_data/t2d_logs",
    "token": yourbioturingtoken
}
```
13. Pull the BBrowserX image.
```
sudo docker pull bioturing/bbrowserx
```
14. Run the docker image.
```
sudo docker run --shm-size=64gb --rm --gpus all --name talk2data -v /data:/data -p 3000:3000 -d bioturing/bbrowserx
```
Wait for a few minutes for the platform to download all of the required services.\
After that, BBrowserX is up and running. The platform can be accessed at https://yourcompany.com/t2d_index_tool/

## 5. Notices
### 5.1. Security
- The BBrowserX platform uses HTTPS protocol to securely communicate over the network.
- All of the users need to authenticate using a BioTuring account or the company's SSO to access the platform.
- We highly recommend setting up a private VPC network for IP restriction.
- The data stays behind the company firewall.
- The BBrowserX platform does not track any usage logs.
### 5.2. Data visibility
- Data can be uploaded to Personal Workspace or Data Sharing group.
- In the Personal Workspace, only the owner can see and manipulate the data she/he uploaded.
- In the Data Sharing group, only people in the group can see the data.
- In the Data Sharing group, only people with sufficient permissions can manipulate the data.