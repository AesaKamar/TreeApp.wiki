Getting Started
======

Linux
-----
To begin with linux you must first install Docker

```bash
$ sudo apt-get install docker-engine    
```

Next clone the repository and cd into it

```bash
$ git clone https://github.com/AesaKamar/TreeApp.git     
$ cd TreeApp    
```

Now you're ready to build the docker image and start the app

```bash
$ docker-compose build    
$ docker-compose up     
```

If the app fails to start on the first attempt just try again and it should work.
Now that the app is running you can connect via [localhost:1337.](http://localhost:1337)