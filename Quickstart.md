### **Quick Start**

Open a bash terminal and fire up the installation script:

```
$ ./setup.sh -s 
```

**That's it!** You can now navigate to your host to check your Nano Node Monitor Dashboard.

![Screenshot](https://github.com/lephleg/nano-node-monitor-docker-stack/blob/master/screenshot.png)

#### Available command flags/arguments:

```
-s : Prints the unecrypted seed of the node wallet during the setup (in some cases you may want to avoid this for security purposes)

-f : Enables fast-syncing by fetching the latest ledger and placing it into /root/Raiblocks/.

-d <mydomain.com> : Sets the domain name to be used. Required for SSL-enabled setups.

-e <email@email.com> : Sets your email for Let's Encrypt certificate notifications. Optional for SSL-enabled setups.

-q : Quiet mode. Hides any output