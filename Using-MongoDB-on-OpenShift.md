1. Follow instructions to install rhc https://developers.openshift.com/en/getting-started-windows.html
**Note:** Make sure that you install ruby 1.9.3p550, otherwise errors will appear
2. Start port forwarding: rhc port-forward -a editor
Now your remote mongodb is available at 127.0.0.1:27017

3. restore monogoexport file into new db 
"C:\Program Files\MongoDB\Server\3.0\bin\mongoimport" -h localhost:27017 --authenticationDatabase admin  --db index_tests --collection collection1 --file ieml.json --username admin --password qsKUKgrHRb9W

the password can be obtained from the properties of the cartridge on web admin

4. To run commands when port forwarding is enabled, run 
mongo admin --username admin --password cExDpdDbxd_P


TODO: there are some issues which have to be sorted out. It could be caused by the fact I am using mongo 3 locally against 2.4 remote