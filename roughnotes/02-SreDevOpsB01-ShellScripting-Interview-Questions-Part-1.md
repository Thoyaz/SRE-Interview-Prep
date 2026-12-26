1. What are the tolls that need to be installed in your system?

- VSCode -> Shell, Python, Terraform, Dockerfiles, K8S Manifests, Ansible Playbooks.
  Log Parsing using RegEx in VsCode.
- Try to use wwindows WSL UBUNTU in order to create new EC2 for an interview

![Shell Formate extention installation](/images/shell-format-vs-code-extention.png)

2. Linux Troubleshooting?

============

Intw Question:

1. Write a shell script to check if nginx webserver is running or not.
2. If its not running make sure you start it and let the user know its started.

How to takel this question:

1. write a script

Let us try to check wether the nginx is running or not using "service nginx status"

```bash
#!/bin/bash

#Check the nginx service is running or not.
status=$(service nginx status) # OR systemctl status nginx
echo $status

#Condition to start the service.
if [ $? -eq 0 ]; then
    echo "Nginx Is Running"
else
    echo "Nginx Is Not running"
    service nginx start
fi
```

Do you thing this scripts work, Not really as we are checking for the condition where the condition only checks the last command which ran successfully or not, So here if we comment out "echo $status", Then the previous command is "status=$(service nginx status)" now our condition checks wehter the previouus command run successfully or not and move to the condition

=======================

To fix this we can take different approch, Like checking throught the port number, Since nginx run's on port number 80 wew can check weather it is running or not and then we can try to build the script

let us understand our approch:

1. nginx runs on : 80 ==> to checkk that use netstat -nltp (makke sure you run this command as an root user, if not you wont see program names, to see this programs only we use 'p' in netstat cmd)

2. Now search for tch
   `netstat -nltp | grep -i tcp`

If we run this we can see the tcp6 as well

3. To get only 'tcp' exactly you need to use bellow CMD
   `netstat -nltp | grep -i -w tcp`

4. Now here what if interviewer asks that, What about reverce/i need to see remaining without 'tcp', then we use bellow cmd
   `netstat -nltp | grep -i -w -v tcp`

![about grep](/images/about-grep.png)

Now we can go back to our question,
using this CMD can see the tcp running services
`netstat -nltp | grep -i -w tcp`

Now we can search for nginx
` netstat -nltp | grep -i -w tcp | grep -i -w nginx`

![fins only nginx](/images/about-grep.png)

Now we can take this for next level, Now here how we can get only port number?
`netstat -nltp | grep -i -w tcp | grep -i -w nginx | awk -F" " '{print $4}'`

using above cmd we get both IP and the port, now in order to get only port we can use CUT cmd

`netstat -nltp | grep -i -w tcp | grep -i -w nginx | awk -F" " '{print $4}' | cut -d ":" -f2`

![get nginx port number only](/images/get-nginx-port-only.png)

Now we can write a script

```bash

#!/bin/bash
PORT=$(netstat -nltp | grep -i -w tcp | grep -i -w nginx | awk -F" " '{print $4}' | cut -d ":" -f2) # here port prints in string format
if [ "${PORT}" == "80" ]; # so here we are comparing for string only, not for numeric
then
echo "Nginx Is Running...."
else
echo "Starting Nginx..."
service nginx start
fi

```

Another way to find this is using NC CMD
![using nc cmd to check nginx port is running or not](/images/using-nc-to-check-port-is-running-or-not.png)

Here 
-z              Zero-I/O mode [used for scanning]
-v              Verbose

use "nc -help" to know more

=================

Now here another question may come that, here we are only checking for nginx what if i want to check for 1+ services

we can create a script where user enter portes while running the script then our script will check wether the ports are running or not

```bash

#!/bin/bash
# read ports
read -p "Enter ports to check: " PORTS

for PORT in $PORTS
do
    if nc -zv localhost $PORT 2>/dev/null; then
        echo "Port $PORT is UP"
    else
        echo "Port $PORT is DOWN"
    fi
done


# NOTES
# command > /dev/null     # Hide normal output
# command 2> /dev/null    # Hide error output
# command &> /dev/null    # Hide both normal and error output
```

=========================
Interview Question:
Now you have an API which is pokemon https://pokeapi.co/api/v2/pokemon?limit=100&offset=0

if you jjust check for only  values modify URL like this https://pokeapi.co/api/v2/pokemon?limit=5&offset=0

Make sure you have installed JQ in your linux
use this CMD to install JQ : ``` sudo snap install jq ```

after installing if you hit curl https://pokeapi.co/api/v2/pokemon?limit=5&offset=0 it wont work because of "&offset=0" is there in the URL

try ``` curl https://pokeapi.co/api/v2/pokemon?limit=5 | jq ```

![pokemon api with jq](/images/pokemon-api-with-jq.png)


Now if you want to get count only from that API use bellow CMD
try ``` curl https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".count" ```

Now question here is why we are getting the selected part in our output
![jq unwanted output](/images/jq-unwanted-output.png)

To avoid that we can use "-sL" as shown in bellow
``` curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".count" ```

what if you want to pront all the results and names under it

try ``` curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".results[].name" ```

![pokemon api results and names under it](/images/pokemon-api-results-names.png)

now to print results and names under it without " as shown in before output use bellow CMD

try ``` curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".results[].name" -r ```
OR
try ``` curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".results[].name" | tr -d '"' ```




know about this:
ls -al && uname -a ==> here first it shell will run "ls -al" and then if it run successfully then only it will run "uname -a"

ls -al & uname -a ==> here first shell will run "ls -al" in backgroung then shell will run "uname -a"

ls -al || uname -a ==> here if "ls -al" run successfully then shell wont run "uname -a", If "ls -al" faild to run then shell will run "uname -a"

cat /etc/passwd | grep -i ubuntu ==> here what ever the output which we get from first command run the output will be passed to next command


How to enable debug in shell scripts
using "set -x"

about $?, $#, $$

difference between $@ vs $*

how do you pass 3 arguments and how do you pass unlimited arguments?


where did you see yourself in next 5 years??
As you know cloud and devops is an dynamic environment and there are changes happening a lot every day and
thinking of that my next 5 years there will be lots and lots of changess and I my self is an technical person and am pretty much in a technical person for next 5 years and after 5 years deppending upon that particular point of time based on my skill set after 5 years I will choose a best chooice what is available for me

