# 02. SRE/DevOps B01: Shell Scripting Interview Questions (Part 1)

> **How to read:** Normal text is from my class notes. Blocks marked **➕ Added** are extra points for revision.

## Table of Contents

1. [Tools to Install](#1-tools-to-install)
2. [Linux Troubleshooting](#2-linux-troubleshooting)
3. [Check and Start Nginx](#3-interview-question-check-and-start-nginx)
4. [Check Multiple Ports](#4-follow-up-check-multiple-ports)
5. [API Parsing with curl and jq](#5-interview-question-api-parsing-with-curl-and-jq)
6. [Command Operators](#6-command-operators)
7. [Debugging and Special Variables](#7-debugging-and-special-variables)
8. [HR Question](#8-hr-question-where-do-you-see-yourself-in-5-years)
9. [Quick Revision](#9-quick-revision)

---

## 1. Tools to Install

**Q: What are the tools that need to be installed in your system?**

- **VSCode** for Shell, Python, Terraform, Dockerfiles, K8s Manifests and Ansible Playbooks.
- Log parsing using RegEx in VSCode.
- Try to use **Windows WSL Ubuntu** in order to create a new EC2 for an interview.

![Shell Format extension installation](./images/shell-format-vs-code-extention.png)

---

## 2. Linux Troubleshooting?

> **➕ Added:** A simple order to follow when asked "A server or app has a problem. What do you check?"

| Area | Commands |
|---|---|
| Load and CPU | `uptime`, `top` |
| Memory | `free -h` |
| Disk | `df -h`, `df -i`, `du -sh /var/*` |
| Service | `systemctl status <service>` |
| Logs | `journalctl -u <service> -n 50`, `tail -f /var/log/...` |
| Network and ports | `ss -nltp`, `curl -I http://localhost` |

---

## 3. Interview Question: Check and Start Nginx

1. Write a shell script to check if the nginx webserver is running or not.
2. If it is not running, make sure you start it and let the user know it is started.

### 3.1 Attempt 1: Using `service nginx status`

Let us try to check whether nginx is running or not using `service nginx status`.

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

**Do you think this script works?** Not really. The condition only checks whether the **last command** ran successfully. Here the last command is `echo $status`.

If we comment out `echo $status`, then the previous command is `status=$(service nginx status)`, so the condition checks whether that command ran successfully and moves to the condition.

> **➕ Added:** Because `echo` almost always succeeds, the script above says "Running" even when nginx is stopped. A cleaner fix is to test the command directly:
>
> ```bash
> #!/bin/bash
> if systemctl is-active --quiet nginx; then
>     echo "Nginx Is Running"
> elif sudo systemctl start nginx; then
>     echo "Nginx was not running. It is started now."
> else
>     echo "Failed to start Nginx" >&2
>     exit 1
> fi
> ```

### 3.2 Approach 2: Check the Port Number

To fix this we can take a different approach, like checking through the port number. Since nginx runs on port **80**, we can check whether it is running or not and then build the script.

**Step 1: List listening ports**

Nginx runs on `:80`. To check that, use `netstat -nltp`. Run this command as the **root** user, otherwise you won't see program names. We use `p` in netstat to see the program names.

> **➕ Added:** `n` = numeric, `l` = listening, `t` = TCP, `p` = program. Install with `sudo apt install net-tools`. The modern replacement is `ss -nltp`.

**Step 2: Search for tcp**

```bash
netstat -nltp | grep -i tcp
```

If we run this we can see `tcp6` as well.

**Step 3: Get only `tcp` exactly**

```bash
netstat -nltp | grep -i -w tcp
```

**Step 4: What if the interviewer asks for the reverse (everything without `tcp`)?**

```bash
netstat -nltp | grep -i -w -v tcp
```

![about grep](./images/about-grep.png)

| grep option | Meaning |
|---|---|
| `-i` | Ignore case |
| `-w` | Match whole word |
| `-v` | Invert match |

**Step 5: Search for nginx**

```bash
netstat -nltp | grep -i -w tcp | grep -i -w nginx
```

![finds only nginx](./images/find-nginx.png)

**Step 6: Get IP and port**

```bash
netstat -nltp | grep -i -w tcp | grep -i -w nginx | awk -F" " '{print $4}'
```

**Step 7: Get only the port using `cut`**

```bash
netstat -nltp | grep -i -w tcp | grep -i -w nginx | awk -F" " '{print $4}' | cut -d ":" -f2
```

![get nginx port number only](./images/get-nginx-port-only.png)

### 3.3 Final Script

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

> **➕ Added:**
> - Run this script with `sudo`.
> - If nginx listens on more than one port (for example 80 and 443), `PORT` holds several lines and the comparison fails.
> - For a numeric comparison use `-eq` instead of `==`.

### 3.4 Another Way: Using `nc`

![using nc cmd to check nginx port is running or not](./images/using-nc-to-check-port-is-running-or-not.png)

| Option | Meaning |
|---|---|
| `-z` | Zero-I/O mode (used for scanning) |
| `-v` | Verbose |

Use `nc -help` to know more.

> **➕ Added:** An open port does not prove that **nginx** is the program using it. Apache on port 80 would also pass this check.

---

## 4. Follow-up: Check Multiple Ports

**Q: Here we are only checking for nginx. What if I want to check for 1+ services?**

We can create a script where the user enters ports while running the script, and the script checks whether those ports are running or not.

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
```

**Input example:** `22 80 443` (separated by spaces)

### Output Redirection Notes

```bash
command > /dev/null     # Hide normal output
command 2> /dev/null    # Hide error output
command &> /dev/null    # Hide both normal and error output
```

---

## 5. Interview Question: API Parsing with curl and jq

**API:** `https://pokeapi.co/api/v2/pokemon?limit=100&offset=0`

To check only a few values, modify the URL like this: `https://pokeapi.co/api/v2/pokemon?limit=5&offset=0`

### 5.1 Install jq

```bash
sudo snap install jq
```

> **➕ Added:** On WSL, if `snap` does not work, use `sudo apt install jq -y`.

### 5.2 Call the API

This will **not** work as expected because of `&offset=0` in the URL:

```bash
curl https://pokeapi.co/api/v2/pokemon?limit=5&offset=0
```

Try:

```bash
curl https://pokeapi.co/api/v2/pokemon?limit=5 | jq
```

![pokemon api with jq](./images/pokemon-api-with-jq.png)

> **➕ Added:** The shell treats an unquoted `&` as "run in background". To keep `offset`, put the URL in quotes:
>
> ```bash
> curl -s "https://pokeapi.co/api/v2/pokemon?limit=5&offset=0" | jq
> ```

### 5.3 Get Only the Count

```bash
curl https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".count"
```

**Q: Why are we getting the selected part in our output?**

![jq unwanted output](./images/jq-unwanted-output.png)

To avoid that we can use `-sL`:

```bash
curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".count"
```

> **➕ Added:** The extra lines are curl's progress meter. `-s` (silent) hides it. `-L` follows redirects.

### 5.4 Print All Result Names

```bash
curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".results[].name"
```

![pokemon api results and names under it](./images/pokemon-api-results-names.png)

### 5.5 Print Names Without Quotes (`"`)

```bash
curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".results[].name" -r
```

OR

```bash
curl -sL https://pokeapi.co/api/v2/pokemon?limit=5 | jq ".results[].name" | tr -d '"'
```

---

## 6. Command Operators

| Command | What happens |
|---|---|
| `ls -al && uname -a` | Runs `ls -al` first. Only if it succeeds, runs `uname -a`. |
| `ls -al & uname -a` | Runs `ls -al` in the background, then runs `uname -a`. |
| `ls -al \|\| uname -a` | If `ls -al` succeeds, `uname -a` does not run. If it fails, `uname -a` runs. |
| `cat /etc/passwd \| grep -i ubuntu` | Output of the first command is passed to the next command. |

---

## 7. Debugging and Special Variables

### 7.1 How to Enable Debug in Shell Scripts

Use `set -x`.

> **➕ Added:** `set +x` turns it off. You can also run `bash -x script.sh`. A common safety line is `set -euo pipefail`.

### 7.2 About `$?`, `$#`, `$$`

> **➕ Added:**

| Variable | Meaning |
|---|---|
| `$?` | Exit status of the last command (`0` = success) |
| `$#` | Number of arguments passed |
| `$$` | Process ID (PID) of the current shell |
| `$0` | Script name |
| `$1`, `$2` | First and second argument |
| `$!` | PID of the last background process |

### 7.3 Difference Between `$@` and `$*`

> **➕ Added:** Both mean "all arguments". The difference shows when they are **inside double quotes**.

- `"$@"` keeps each argument separate: `"$1" "$2" "$3"`
- `"$*"` joins all into one string: `"$1 $2 $3"`

```bash
#!/bin/bash
for a in "$@"; do echo "[$a]"; done   # one line per argument
for a in "$*"; do echo "[$a]"; done   # one line in total
```

### 7.4 Passing 3 Arguments vs Unlimited Arguments

> **➕ Added:**

**3 arguments:**

```bash
#!/bin/bash
# Run: ./script.sh dev qa prod
echo "$1 $2 $3"
```

**Unlimited arguments:**

```bash
#!/bin/bash
# Run: ./script.sh 22 80 443 8080
echo "Total: $#"
for arg in "$@"; do
    echo "$arg"
done
```

**10th argument onwards: use braces `{ }`**

Without braces, Bash reads only **one digit** after `$`. So `$10` is read as `$1` followed by the character `0`.

```bash
#!/bin/bash
# Run: ./script.sh a b c d e f g h i j

echo "$10"     # Output: a0   ($1 is "a", then 0 is added)
echo "${10}"   # Output: j    (the 10th argument)
```

`$1` to `$9` work without braces, but from `${10}` onwards they are required.

**Interview one-liner:** "`$10` expands to `$1` followed by `0`, so I use `${10}` to get the tenth argument."

---

## 8. HR Question: Where Do You See Yourself in 5 Years?

**My answer:**

> As you know, Cloud and DevOps is a dynamic environment and there are a lot of changes happening every day. Thinking of that, in the next 5 years there will be lots and lots of changes. I myself am a technical person, and I see myself as a technical person for the next 5 years. After 5 years, depending upon that particular point of time and based on my skill set, I will choose the best choice that is available for me.

> **➕ Added (shorter version to practise):**
> "Cloud and DevOps change very quickly, so for the next five years I want to stay hands-on and grow as a technical person. I want to get strong in automation and reliability, and take ownership of bigger systems. After that, I will choose the best path based on my skills and the opportunities available."

---

## 9. Quick Revision

> **➕ Added:**

- `$?` checks only the **last** command.
- `systemctl is-active --quiet nginx` is the cleanest service check.
- `netstat -nltp` or `ss -nltp` shows listening ports.
- `nc -zv localhost 80` tests a port.
- Always **quote URLs** that contain `&`.
- `curl -s` hides progress, `jq -r` removes quotes.
- `&&` runs on success, `||` runs on failure, `&` runs in background.
