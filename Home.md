# Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
## COMMAND : loginctl
**Description:**

It may be used to introspect and control the state of the **systemd(1)** login manager **systemd-logind.service(8).**
## Command Options : 
## 1.loginctl  -s
**Description:**

-s, --signal=

When used with **kill-session** or **kill-user** ,choose which signal to send to selected processes.Must be one of the well known signal specifiers,such as **SIGTURM**,**SIGINT** or **SIGSTOP**.If omitted, defaults to **SIGTURM**.
## 2.loginctl  -l
## 3.loginctl  -n
**Description:**

-n, --lines=

When used with **user-status** and **session-status**, controls the number of journal lines to show, counting from the most recent ones.Takes a positive integer argument.Defaults to 10.
## 4.loginctl  -o
**Description**

-o, --output=

When used with **user-status** and **session-status**, controls the formating


