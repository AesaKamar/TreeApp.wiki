Testing
=======

In order to run tests you must start the app differently.  
Open two terminals in the root directory of TreeApp. In  
the first shell enter the following command to start the db.  

```bash
$ docker-compose run db  
```

Next start the TreeApp bash in the other shell

```bash
$ docker-compose run -p 1337:1337 ginko bash
```

Now you can execute the tests

```bash
$ npm test  
```



