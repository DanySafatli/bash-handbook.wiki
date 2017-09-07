### Determine and configure Hardware Settings Objective
***
* `# lsmod` 
* list modules that are running in memory including kernel modules related to drivers or peripherals on the machine
* To make changes to files, it is required to be root
* `# lsmod|less` 
* Use the less pipe to bring up sections starting with the top first
* `# lsmod | grep cdrom`
* Command that will search and display results with cdrom module
* `# modprobe -r iptables`
* -r switch removes loaded modules from memory. This is removed until the system kernel is refreshed or restarted
* `# vi /etc/modprobe.d/ip_tables.conf`
* `blacklist ip_tables`
* To prevent the module from ever loading, create a configuration file for the iptables module in modprobe.d directory use "blacklist" and add the name of the module.
* `# vi /etc/modprobe.d/blacklist.conf`
* `install ip_tables /bin/false`
* This file when saved, will prohibit anyone from setting the module manually

