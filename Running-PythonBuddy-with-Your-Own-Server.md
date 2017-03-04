#***How to Deploy PythonBuddy as your own Server.***#
<br>
___Based off of https://blog.marksteve.com/deploy-a-flask-application-inside-a-digitalocean-droplet/___

***Digital Ocean***

1. Create DigitalOcean Droplet with the following features:
       * 14.04 Ubuntu x64
       * Any Size
       * Choose Closest Region
2. After Droplet is Created, ssh into the droplet:<br>
      ```
      ssh root@<DROPLET_PUBLIC_IP_ADDRESS>
      ```
<br>
3. Add User called deploy:<br>
      ```
      useradd -r -m -s /bin/bash deploy
      ```
<br>
4. Add User called deploy:<br>
      ```
      useradd -r -m -s /bin/bash deploy
      ```
<br>
5. Install pip and easy_install<br>
      ```
      apt-get install python-setuptools
      ```
<br>
      ```
      easy_install -U pip
      ```
<br>
6. Install virtualenv<br>
      ```
      pip install virtualenv
      ```
<br>
7. Install git<br>
      ```
      apt-get install git
      ```
<br>
8. Switch to the "deploy" user<br>
      ```
      su - deploy
      ```
<br>
9. Clone PythonBuddy repo and change to that repo<br>
      ```
      git clone https://github.com/ethanchewy/OnlinePythonLinterSyntaxChecker 
      ```
      ```
      cd OnlinePythonLinterSyntaxChecker
      ```
<br>

10. Make sure you are in the OnlinePythonLinterSyntaxChecker directory and install/activate virualenv<br>
      ```
      virtualenv venv
      ```
      ```
      source venv/bin/activate
      ```
<br>
<br>
11. Install requirements and gunicorn<br>
      ```
      pip install -r requirements.txt
      ```
<br>
      ```
      pip install gunicorn
      ```
<br>
<br>
12. Press "Ctrl-D" which will change you to root. Install Nginx <br>
      ```
      apt-add-repository ppa:nginx/stable      
      ```
<br>
      ```
      apt-get update      
      ```
<br>
      ```
      apt-get install nginx     
      ```
<br>
<br>
12. Configure nginx to point to gunicorn<br>
      ```
      nano /etc/nginx/conf.d/flask-app.conf     
      ```
<br>
Add this to configuration file:
<br>
      ```
      server {
         listen 80;

         server_name _;

         access_log  /var/log/nginx/access.log;
         error_log  /var/log/nginx/error.log;

         location / {
            proxy_pass         http://127.0.0.1:8000/;
            proxy_redirect     off;

            proxy_set_header   Host             $host;
            proxy_set_header   X-Real-IP        $remote_addr;
            proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
        }
     }  
      ```
<br>
<br>
11. Disable Default Nginx Welcome Page<br>
      ```
      nano /etc/nginx/nginx.conf
      ```
<br>
Comment out this line:
<br>
      ```
      include /etc/nginx/sites-enabled/*;
      ```
<br>
Reload Nginx:
      ```
      service nginx reload
      ```
<br>
<br>

12. Login back as deploy and load virtualenv<br>
      ```
      su - deploy
      cd OnlinePythonLinterSyntaxChecker
      source venv/bin/activate
      ```
<br>
Run as daemon by default:
<br>
      ```
      gunicorn -D app:app
      ```
<br>

Now Everything Should be working! Just go to your ip address!
