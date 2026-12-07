In order to run this lab deployment, you must:
Download the files in this repository and move them to a directory named "campus-design"
Now, run Containerlab and use the command:
```bash
cd ~/campus-design
```
Now, you must build the Dockerfiles. To do this you have to run the commands:
```bash
docker build -t custom-juiceshop:latest ./images/juiceshop
```
And
```bash
docker build -t custom-waf:latest ./images/modsec
```
After you build the Dockerfiles, you can run the lab deployment by running the command:
```bash
sudo clab deploy -t lab.clab.yml
```
Once the lab environment is set up and running, you can start to verify that it setup correctly.
The first verification command is:
```bash
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" http://10.10.40.80:8080/
```
The expected result is "200"
The second command is:
```bash
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" "http://10.10.40.80:8080/rest/user/login?email='OR'1'='1"
```
The expected result is "403"
The third command is:
```bash
docker exec -it clab-campus-network-security-faculty-client nc -zv -w 3 10.10.40.100 5432
```
The expected result is "open" or "connection succeeded"
The fourth command is:
```bash
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 5432
```
The expected result is "Connection timeout" or "failure"
The fifth command is:
```bash
docker exec -it clab-campus-network-security-admin-client nc -zv -w 3 10.10.40.100 22
```
The expected result is "Connection refused"
The final command is:
```bash
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 22
```
The expected result is "Connection timeout" or "failure"

Once you are finished testing in the lab environment, you can run this command to end the lab deployment:
```bash
sudo clab destroy -t lab.clab.yml
```
