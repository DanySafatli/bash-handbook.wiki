* Determine and configure Hardware Settings Objective
* `# lsmod`
* list modules that are running in memory including kernel modules related to drivers or peripherals on the machine
* To make changes to files, it is required to be root
* `# lsmod|less`
* Use the less pipe to bring up sections starting with the top first
* `# lsmod | grep cdrom`
* Command that will search and display results with cdrom module
`# modprobe -r cdrom`
* -r switch removes loaded modules from memory

