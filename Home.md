Welcome to the tricerashopper wiki!

##Apache
- Stop with ```sudo apachectl stop```
- Start with ```sudo apachectl start```

##Solr
* Solr must be running for tricerashopper to function. When the server is restarted, solr may need to be started manually.
* ```cd /opt/solr```
* ```sudo nohup java -jar start.jar &```
* Ensure it's running by looking for processes 'sudo nohup java -jar start.jar' and 'java -jar start.jar'

##Postgres
Local Postgresql
- when restarting servers, check is postgres is running
- to start postgres: ```sudo service start postgresql start```

##Updates
1. After an update on GH, log in to server as a sudoer
2. ```cd /var/www/tricerashopper```
3. su tricerashopper
4. git pull
* if database updates are involved
5. RAILS_ENV=production rake db:migrate
* if styles have changed
6. RAILS_ENV=production rake assets:precompile
7. exit
8. ```sudo apachectl stop```
9. ```sudo apachectl start```


