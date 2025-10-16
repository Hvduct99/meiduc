Quick deploy steps (Ubuntu 22.04) - copy/paste

1) Upload project to server

scp -r . youruser@SERVER_IP:/tmp/meiduc_upload

2) On server: move files, install deps, build frontend

sudo mkdir -p /var/www/meiduc
sudo chown $USER:$USER /var/www/meiduc
mv /tmp/meiduc_upload/* /var/www/meiduc/
cd /var/www/meiduc
npm install --production=false
npm run build

3) Create .env from example and edit secrets

cp deploy/.env.example /var/www/meiduc/.env
sudo nano /var/www/meiduc/.env   # edit LOL_API_KEY and other values

4) Install and enable systemd service

sudo cp deploy/systemd/tyso2025.service /etc/systemd/system/tyso2025.service
sudo systemctl daemon-reload
sudo systemctl enable tyso2025.service
sudo systemctl start tyso2025.service
sudo journalctl -u tyso2025.service -f

5) Setup nginx

sudo apt update
sudo apt install -y nginx
sudo cp deploy/nginx/meiduc.conf /etc/nginx/sites-available/meiduc.conf
sudo ln -s /etc/nginx/sites-available/meiduc.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

6) Open firewall (ufw)

sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable

7) Get SSL cert (Certbot)

sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d meiduc.com -d www.meiduc.com

8) Test from client

curl -I https://meiduc.com
curl https://meiduc.com/api/leagues

If anything fails, check logs:
sudo journalctl -u tyso2025.service -n 200
sudo tail -n 200 /var/log/nginx/error.log
