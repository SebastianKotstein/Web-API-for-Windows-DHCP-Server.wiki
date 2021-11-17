Follow these steps in order to deploy the ASP.NET Web API for Windows DHCP Server:

## Prepare a Windows Host
Prepare a Windows-based machine (e.g. Windows Server 2016) and install IIS on this machine (detailed instructions for the installation of IIS under Windows Server 2016 can be found [here](https://www.rootusers.com/how-to-install-iis-in-windows-server-2016/). Make sure that the prepared host is in the same domain as the DHCP server(s) and can reach them via network.

## Create a Service Account with Required Permissions
For querying DHCP status information through Microsoft's native DHCP management API, a user account that has at least permission to read DHCP server settings, i.e. is member of the local group `DHCP Users`, is required. The following procedure describes the creation of this user account as well as the required steps of making the user member of `DHCP Users`. Depending on your enterprise setup, the following instructions might vary from the required steps in your setup.

### Create a Service Account
On your domain controller, open 'Active Directory Users and Computers' and create a domain user, e.g. `dhcpservice@mydomain.com`. Make sure that the password of this account never expires by enabling the respective checkbox.  

### Add Service Account to DHCP Users
Since `DHCP Users` is per default a local but not a domain group, we have to sign to the DHCP server host and open 'Computer Management' and then navigate to 'Local Users and Groups'. Open the 'Groups' folder and double click on 'DHCP Users'. Search for the created user account and add it as a group member to 'DHCP Users'. You may have to repeat these steps for all DHCP servers in your setup. Moreover, after adding the user account to the group 'DHCP Users', it might be necessary to sign in with this user account to a Windows machine in your domain such that these changes are applied.

## Deploy the Web API in IIS
Download this project and open it with Visual Studio. Right click on 'skotstein.net.dhcp.webapi' and then on 'Publish...'. Follow the instructions of the publishing process, which should generate the following files/directory under `bin\app.publish`:
- `bin`
- `Global.asax`
- `Web.config`

Copy the content of `bin\app.publish` to the prepared Windows host.

On the prepared Windows host, open 'Internet Information Services (IIS) Manager'. Select your host in the navigation pane and make a right click on 'Sites'. In the context menu, click on 'Add Website...'. Choose a 'Site name' as well as the 'physical path' where the Web API should be hosted. This directory must contain the content of `bin\app.publish`. Optionally, specify the user that should access this directory (make sure that this user has the permission to do so) by clicking on 'Connect as...' (if you do not specify a user, make sure that IIS has access to this directory). Choose the interface type (either `HTTP` or `HTTPS`) and specify the IP address and the TCP/IP port that should be bind to this application as well as the host name of your application (e.g. `dhcp-api.mydomain.com`). If you choose `HTTPS` you might have to install a SSL certificate (see [Link](https://www.ssl247.de/kb/ssl-certificates/install/iis10)).

### Configure ASP.NET Impersonation
After deploying the Web API in IIS, we have to enable ASP.NET Impersonation such that our application is executed with the identity of the created service account. In 'Internet Information Services (IIS) Manager' navigate to the registered website and double click on 'Authentication'. Right click on 'ASP.NET Impersonation' and click on 'Edit...'. Enable 'Specific user' and click on 'Set...' to enter the credentials of the created service account. Note that the entered credentials will be stored in plaintext in the `Web.config` file located in the hosting directory. Finally, enable ASP.NET Impersonation by clicking on 'Enable' in the context menu.