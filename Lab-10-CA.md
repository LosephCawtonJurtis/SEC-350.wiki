move the adapter to the lan network in vsphere

create a new user

`adduser *username*`

`usermod -aG wheel *username*`

`passwd *username*`

enter nmtui

static ip of 172.16.150.12/24 on the lan network

when exiting make sure to set the hostname to ca01-joseph


### Creating a Certificate Authority

`cd /etc/pki/tls/misc`

`./CA -newca`

### I set my password to toor

the answers after setting a password to the prompts are as follows

![](https://user-images.githubusercontent.com/54682392/139921985-303f60d9-d567-46a1-b339-a3c43efbfb2b.png)

up next is creating certificate signing request from web 01

first update fw01 to allow LAN to DMZ tcp traffic over port 22

action accept, destination port 22, protocol tcp

### ssh into web01 and create two private keys, one with a passphrase and one without

![](https://user-images.githubusercontent.com/54682392/139923989-2165a4cd-52cf-4f84-a1dc-1c4a43bf6df1.png)

then

![](https://user-images.githubusercontent.com/54682392/139924022-42ad48de-8647-469c-8ce7-2c11e44f0bd8.png)

### finally create the CSR

the information here will all be the same as earlier except that your common name will be the hostname of this machine

![](https://user-images.githubusercontent.com/54682392/139925295-14b507b7-f28d-4dda-8451-e91d5921cdca.png)

### signing the csr

this involves moving the parts we've already created back and fourth through the systems

first we pull the web01.csr  

from with in a new admin powershell window

`scp joseph@172.16.50.5:/home/joseph/web01.csr .` <<< do not forget the period, I don't know why it's there either

then send it to the CA

`scp web01.csr joseph@172.16.150.12:` <<< do not forget the colon

now the web01.csr should be in your home/user directory on CA just cp it from there to /etc/pki/CA/newcerts directory

`cp web01.csr /etc/pki/CA/newcerts/web01.csr`

now sign it from ca as directed below

![](https://user-images.githubusercontent.com/54682392/139928012-b1a9e270-34ff-4c3f-bb95-a12530f2693b.png)

copy the cert file to the home directory and then convert it(for a reason) while in the home directory like this

`openssl x509 -in web01.cert -out web01.cert`

now back in mgmt retrieve the cert

`scp joseph@172.16.150.12:/home/joseph/web01.cert .` <<< again stress on the period

then push it back to web01

`scp web01.cert joseph@172.16.50.5:` <<< one more time, colon

next go back into ca01 and change directories to the one containing the cacert.pem file

`cd /etc/pki/CA`

convert and copy it to the home directory in one step

`openssl x509 -in cacert.pem -out /home/joseph/cacert.pub`

back on mgmt01

`scp joseph@172.16.150.12:/home/harry/cacert.pub .`

then move it to web01

`scp cacert.pub joseph@172.16.50.5:` << do not for get the semicolon






































