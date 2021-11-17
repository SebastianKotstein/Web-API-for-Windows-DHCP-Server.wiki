Follow these steps in order to deploy the ASP.NET Web API for Windows DHCP Server:

## Prepare a Windows Host
Prepare a Windows-based machine (e.g. Windows Server 2016) and install IIS on this machine (detailed instructions for the installation of IIS under Windows Server 2016 can be found [here](https://www.rootusers.com/how-to-install-iis-in-windows-server-2016/). Make sure that the prepared host is in the same domain as the DHCP server(s) and can reach them via network.

## Create a Service Account with Required Permissions
For querying DHCP status information through Microsoft's native DHCP management API, a user account that has at least permission to read DHCP server settings, i.e. is member of the local group `DHCP Users`, is required. The following procedure describes the creation of this user account as well as the required steps of making the user member of `DHCP Users`. Depending on your enterprise setup, the following instructions might vary from the required steps in your setup.

### Create a Service Account
On your domain controller, open 'Active Directory Users and Computers' and create a domain user, e.g. `dhcpservice@mydomain.com`. Make sure that the password of this account never expires by enabling the respective checkbox.  

### Add Service Account to DHCP Users
Since `DHCP Users` is per default a local but not a domain group, we have to sign to the DHCP server host and open 'Computer Management' and then navigate to 'Local Users and Groups'. Open the 'Groups' folder and double click on 'DHCP Users'. Search for the created user account and add it as a group member to 'DHCP Users'. You may have to repeat these steps for all DHCP servers in your setup. Moreover, after adding the user account to the group 'DHCP Users', it might be necessary to sign in with this user account to a Windows machine in your domain such that these changes are applied.