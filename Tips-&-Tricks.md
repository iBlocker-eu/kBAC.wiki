Welcome to the kBAC wiki!


1. User upload his **.kdbx** database
2. An unique  **.kdbx ID** is generated
3. Using the unique **.kdbx ID** and his **Master Password** the user can extract the needed information as PIN, Password etc


The used could use below docker-compose.yml file:
```
version: '3.4'
services:

  kbac:
    image: iblocker/kbac:v2.0.0
    environment:
    - "ENDPOINT=http://localhost:8087"
    ports:
    - "8087:80"
    container_name: conkbac
    restart: always

  messenger:
    image: iblocker/messenger:v2.0.0
    environment:
    - "ENDPOINT=http://localhost:8086"
    ports:
    - "8086:80"
    container_name: messenger
    volumes:
       - /sys:/sys:rw
    restart: always

  encryptor:
    image: iblocker/encryptor:v2.0.0
    environment:
    - "ENDPOINT=http://localhost:8085"
    ports:
    - "8084:80"
    container_name: conencryptor
    volumes:
       - /sys:/sys:rw
    restart: always

  convertor:
    image: iblocker/convertor:v2.0.0
    environment:
    - "ENDPOINT=http://localhost:8083"
    ports:
    - "8083:80"
    container_name: conconvertor    
    restart: always


  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.51.0
    container_name: cadvisor
    ports:
       - 8080:8080
    volumes:
       - /:/rootfs:ro
       - /var/run:/var/run:ro
       - /sys:/sys:ro
       - /var/lib/docker/:/var/lib/docker:ro 
       - /dev/disk/:/dev/disk:ro 
    devices:
       - /dev/kmsg   
    privileged: true
    restart: always
```