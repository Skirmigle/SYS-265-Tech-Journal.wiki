## Summary:

The assignments this week involved messing with file shares and group policies in windows server to configure certain users and devices to have unique permissions and configurations. Specifically, we created new Organizational units in both windows server and PowerShell and then used that organizational unit to facilitate a group policy on an unprivileged user and the wks01 device. This involved learning the PowerShell scripts to create and move organizational units and their contents as well as learning how to configure a Group policy. The configuration we used this to achieve was making the group policy automatically install PuTTY onto any devices or accounts it was applied to.

## Assignments:

### AD GPO + SW:

This was the only assignment this week, it entailed most of the concepts covered in the summary and instructed how to create, delete, and edit Organizational Units and Group policy to allow them to facilitate each other and the device that we learned to put inside them. Specifically, allowing for the installation of software on the designated devices upon the next policy update (this was used to install PuTTY). Additionally, this lab entailed checking event and system logs to see the actions being taken by the Group policy to achieve the new configuration.

## Research References:

- Troubleshooting Software Installations via GPO:
https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/troubleshoot-software-installations-debug-logging

- Troubleshooting Group Policy Using Event Logs:
https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-vista/cc749336

## Important concepts and tools:

- ProxMox: ProxMox provides a suite of tools for virtualization as well as other functions which helps to enhance server management.

- ViewPortal: ViewPortal allows the networks of VMs, which would otherwise be inaccessible, to be access remotely via a simulated VM run on the Champlain server.

- Windows Server: Windows server is a application which allows for the easy management of a network of devices, it is primarily used to manage DNS and DHCP servers but additionally serves several more niche purposes.

## Important URLs:

ProxMox: https://prox01.cyber.local

ViewPortal: https://viewportal.champlain.edu/portal/webclient/#/desktop