# Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
## COMMAND : loginctl
**Description:**

It may be used to introspect and control the state of the **systemd(1)**  login manager **systemd-logind.service(8)** .
## Command Options : 
## 1.loginctl  -s
**Description:**

-s, --signal=

When used with **kill-session** or **kill-user** , choose which signal to send to selected processes. Must be one of the well known signal specifiers, such as **SIGTURM**, **SIGINT** or **SIGSTOP**. If omitted, defaults to **SIGTURM**.

![s](https://user-images.githubusercontent.com/43164739/45917552-5a5a3300-be97-11e8-82fc-7cffa72f3418.png)

## 2.loginctl -H
**Description**

-H, --host=

Execute the operation remotely. Specify a hostname , or a username and hostname separated by "@", to connect to .The hostname may optionally be suffixed by container name, separated by ":", which connects directly to a specific container on the specified host. This will use SSH to talk to the remote machine manager instance. Container names may be 


![h](https://user-images.githubusercontent.com/43164739/45737193-c2e0b000-bc0a-11e8-87e9-c00009342674.png)

The connection refused has two main reasons 

1.Nothing is listening on the IP: Port you are trying to connect to.

2.The port is blocked by firewall.

## 3.loginctl  -n
**Description:**

-n, --lines=

When used with **user-status** and **session-status**, controls the number of journal lines to show, counting from the most recent ones. Takes a positive integer argument. Defaults to 10.

![n](https://user-images.githubusercontent.com/43164739/45917611-482cc480-be98-11e8-9277-aa85c4fb6078.png)

## 4.loginctl  -o
**Description**

-o, --output=

When used with **user-status** and **session-status**, controls the formating of the journal entries that are shown. For the available choices, see **journalctl(1)**. Defaults to "short".

![ou](https://user-images.githubusercontent.com/43164739/45917670-b5d8f080-be98-11e8-94ea-f2c52d06b2f0.png)


## 5.loginctl  -l

**Description**

-l ,--full=

Do not ellipsize process tree entries .

![ll](https://user-images.githubusercontent.com/43164739/45917580-df454c80-be97-11e8-8988-aa208caafc41.png)

