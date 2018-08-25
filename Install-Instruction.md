1. download ubuntu 14.04 - http://releases.ubuntu.com/14.04/

2. download http://www.kannel.org/download/1.5.0/gateway-1.5.0.tar.gz <br/>
 `wget http://www.kannel.org/download/1.5.0/gateway-1.5.0.tar.gz`<br/>
 unzip archive<br/>
 `tar -xzf gateway-1.5.0.tar.gz` <br/>
 `cd gateway-1.5.0`

3. install lib for compilation\build<br/>
`sudo apt-get install build-essential libxml2 libxml2-dev`

4. configure <br/>
`sudo mkdir /usr/local/kannel`<br/>
`sudo ./configure --prefix=/usr/local/kannel  --enable-start-stop-daemon`

5. compile and install<br/>
`sudo make`<br/>
`sudo make install`

6. configure service start\stop<br/>
`sudo vi /etc/init.d/kannel`<br/>
`sudo chmod +x /etc/init.d/kannel`<br/>
`sudo update-rc.d kannel defaults`<br/>
`sudo mkdir /var/lock/subsys`<br/>
`sudo mkdir /var/log/kannel`

7. create config file /etc/kannel/kannel.conf<br/>
`sudo mkdir /etc/kannel`<br/>
`sudo vi /etc/kannel/kannel.conf`

8. edit source code: `convert_addr_from_pdu` in file `/gw/smsc/smsc_smpp.c` on line 347<br/>
compile and build<br/>
`sudo make`<br/>
`sudo make install`

9. run kannel <br/>
`sudo service kannel start`

10. check http://yourip:13003/cgi-bin/sendsms?user=username&pass=pa$$w0rd&charset=UTF-8&coding=2&to=yourphone65789031&text=text
