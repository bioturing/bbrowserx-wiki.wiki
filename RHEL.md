1. Update the system
```
sudo yum update
sudo yum upgrade -y
```

2. Update kernel (For NVIDIA CUDA Toolkit installation)
```
sudo yum install -y kernel-devel-$(uname -r) kernel-headers-$(uname -r)
```

3. Install Development tools (For gcc, cc)
```
sudo yum groupinstall 'Development Tools'
```

4. Install wget, curl
```
sudo yum install -y wget
sudo yum install -y curl
```

5. Install NVIDIA CUDA toolkit:
- Go to the link https://developer.nvidia.com/cuda-downloads.
- Select your corresponding OS - architecture - distribution - version, then choose runfile (local) (or other options upon your choice).
- Follow the instruction from NVIDIA to install the latest NVIDIA CUDA Toolkit.
- After the installation is done, below is the command to test:
```
nvidia-smi
```

6. Install docker:


If you are using CentOS 7 / RHEL 7, start from 6.1. If you are using CentOS 8 / RHEL 8, start from 6.4:


6.1 Run:


```sudo vi /etc/yum.repos.d/docker-ce.repo```
6.2 Add the following contents to the `docker-ce.repo` file:


```
[centos-extras]
name=Centos extras - $basearch
baseurl=http://mirror.centos.org/centos/7/extras/x86_64
enabled=1
gpgcheck=1
gpgkey=http://centos.org/keys/RPM-GPG-KEY-CentOS-7
```
6.3 Run:


```
sudo yum install -y slirp4netns fuse-overlayfs container-selinux
```
6.4 Install docker:
```
sudo yum install -y yum-utils
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable docker
sudo systemctl start docker
```
- Command to test:
```
sudo docker ps
```

7. Install nvidia-docker2:
```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.repo | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo yum clean expire-cache
sudo yum install -y nvidia-docker2
sudo systemctl restart docker
```

8. Mount a persistent storage to /data. The below example is for mounting an Amazon EBS volume:
```
sudo mkfs -t xfs /dev/nvme0n1
sudo mkdir /data
sudo mount /dev/nvme0n1 /data
```

9. Make default directories:
```
sudo mkdir /data/app_data
sudo mkdir /data/user_data
```

10. Create a configuration file:
```
touch /data/app_data/configs.json
```
- Below is the content to put in the file:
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
- Change "yourcompany.com" to your actual domain name. For example: https://bioturing.com
- Change "yourbioturingtoken" to the token that BioTuring gives you. If you don't have one, contact support@bioturing.com


11. Pull BBrowserX image:
```
sudo docker pull bioturing/bbrowserx
```

12. Run the docker image:
```
sudo docker run --shm-size=64gb --rm --gpus all --name talk2data -v /data:/data -p 3000:3000 -d bioturing/bbrowserx
```
Now the system is running under port 3000. The following steps is to install and configure nginx so that users can access the platform via a web link through HTTPS.

13. Install nginx:
- Set up the yum repository for RHEL or CentOS by creating the file nginx.repo in /etc/yum.repos.d, for example using vi:
```
sudo vi /etc/yum.repos.d/nginx.repo
```
- Add the following lines to nginx.repo:

```
[nginx]
name=nginx repo
baseurl=https://nginx.org/packages/mainline/<OS>/<OSRELEASE>/$basearch/
gpgcheck=0
enabled=1
```
- <OS> is either rhel or centos
- <OSRELEASE> is the release number (6, 6._x_, 7, 7._x_ and so on)
- For example, to get the latest mainline package for RHEL 7, insert:
```
[nginx]
name=nginx repo
baseurl=https://nginx.org/packages/mainline/centos/7/$basearch/
gpgcheck=0
enabled=1
```
- Update the repository:
```
sudo yum update
```
- Install the NGINX package:
```
sudo yum install nginx
```
- Start nginx
```
sudo systemctl enable nginx.service
sudo systemctl start nginx.service
```

14. Prepare an SSL certifcate (.crt and .key files) and put them in:
```
/etc/pki/tls/certs/<yourcertname>.crt
/etc/pki/tls/private/<yourcertname>.key
```

15. Change permission of the SSL certificate
```
chmod 400 /etc/pki/tls/certs/<yourcertname>.crt
chmod 400 /etc/pki/tls/private/<yourcertname>.key
chown root:root /etc/pki/tls/certs/<yourcertname>.crt
chown root:root /etc/pki/tls/private/<yourcertname>.key
```

16. Install httpd-tools
```
sudo yum install httpd-tools
```

17. Create a HTTP basic authentication file:
```
sudo htpasswd -c /etc/nginx/.htpasswd <yourusername>
```
- Replace yourusername to your preferred username. It will prompt you to enter the password.
- The username and password will be used later to access the administrator pages.

18. Create the nginx configuration file:
```
sudo touch /etc/nginx/conf.d/yourcompany.com
```
- Replace yourcompany.com with your actual domain name

17. Below is the content to put in the file:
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

    ssl_certificate /etc/pki/tls/certs/<yourcertname>.crt;
    ssl_certificate_key /etc/pki/tls/private/<yourcertname>.key;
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
    location /sso_register {
        auth_basic "Private Property";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://127.0.0.1:3000/sso_register/;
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
- Replace yourcompany.com with your actual domain name
- Replace the <yourcertname> with your actual SSL certificate file names

18. Restart the nginx
```
sudo systemctl restart nginx.service
```

19. The system is up and running. It can be accessed at https://yourcompany.com