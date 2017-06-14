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
3. Add User called deploy:<br>
      ```
      useradd -r -m -s /bin/bash deploy
      ```
4. Add User called deploy:<br>
      ```
      useradd -r -m -s /bin/bash deploy
      ```
5. Install pip and easy_install<br>
      ```
      apt-get install python-setuptools
      ```
      ```
      easy_install -U pip
      ```
6. Install virtualenv<br>
      ```
      pip install virtualenv
      ```
7. Install git<br>
      apt-get install git
8. Switch to the "deploy" user<br>
      su - deploy
9. Clone PythonBuddy repo and change to that repo<br>
      ```
      git clone https://github.com/ethanchewy/OnlinePythonLinterSyntaxChecker 
      ```
      ```
      cd OnlinePythonLinterSyntaxChecker
      ```

10. Make sure you are in the OnlinePythonLinterSyntaxChecker directory and install/activate virualenv<br>
      ```
      virtualenv venv
      ```
      ```
      source venv/bin/activate
      ```
11. Install requirements and gunicorn<br>
      ```
      pip install -r requirements.txt
      ```
      ```
      pip install gunicorn
      ```
12. Press "Ctrl-D" which will change you to root. Install Nginx <br>
      ```
      apt-add-repository ppa:nginx/stable      
      ```
      ```
      apt-get update      
      ```
      ```
      apt-get install nginx     
      ```
12. Configure nginx to point to gunicorn<br>
      ```
      nano /etc/nginx/conf.d/flask-app.conf     
      ```
Add this to configuration file:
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
11. Disable Default Nginx Welcome Page<br>
      ```
      nano /etc/nginx/nginx.conf
      ```
Comment out this line:
      ```
      include /etc/nginx/sites-enabled/*;
      ```
Reload Nginx:
      ```
      service nginx reload
      ```

12. Login back as deploy and load virtualenv<br>
      ```
      su - deploy
      cd OnlinePythonLinterSyntaxChecker
      source venv/bin/activate
      ```
Run as daemon by default:
      ```
      gunicorn -D app:app
      ```

Now Everything Should be working! Just go to your ip address!
