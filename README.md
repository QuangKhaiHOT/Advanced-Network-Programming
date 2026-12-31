# Secure Client-Server Subdomain Scanner
 
A console-based client-server application that scans the subdomains of a domain over a secured connection. It is a project for the Advanced Network Programming course.
 
## Features
 
- TLS-encrypted connection between client and server
- Request authentication with SHA256withRSA digital signatures
- The client's public key is sent encrypted with AES-128-CBC
- Each client is identified by a UUID, with its own AES key and IV
- Subdomain scanning by DNS lookup, using the word list in `subdomains.txt`
 
## How It Works
 
1. The client connects to the server over TLS.
2. It signs the domain name with its private key and sends the request.
3. The server decrypts the client's public key and verifies the signature.
4. If the signature is valid, the server scans the domain and returns the subdomains it finds.
 
## MySQL Setup
 
### 1. Install MySQL Server and Workbench
 
```powershell
winget install Oracle.MySQL
winget install Oracle.MySQLWorkbench
```
 
### 2. Configure the MySQL service
 
Installing the server does not create the Windows service. Run the configurator in PowerShell as Administrator:
 
```powershell
& "C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql_configurator.exe"
```
 
1. Keep the default data directory and port `3306`.
2. Set a password `123456` for the `root` account.
3. Keep **Windows Service** enabled, with the name `MySQL84`.
4. Go to **Apply Configuration** and click **Execute**.
 
Check that the service is running:
 
```powershell
Get-Service *mysql*
```
 
If it is stopped, start it with `Start-Service MySQL84`.
 
### 3. Connect with MySQL Workbench
 
1. Click **+** next to **Database Connections**.
2. Enter: Caption `Local`, Host `localhost`, Port `3306`, User Name `root`.
3. Click **Test Connection**, enter the `root` password, then click **OK**.
4. Open the connection and run:
   ```sql
   CREATE DATABASE IF NOT EXISTS dbserver;
   ```
 
The application creates its table automatically on first run.
 
## How to Run
 
**Requirements:** JDK 21, VS Code with the Extension Pack for Java, and MySQL Server 8.
 
1. Run `FinalReportApplication.java` and wait for `Server started on port 8888`.
2. Keep the server running, then run `Client/Client.java`.
3. Enter `1`, then type a domain, for example `google.com`.
 
Run both programs from the project root folder. A full scan can take a long time because the word list is large.
 
## Note
 
The keys and certificate are for demonstration only. Generate your own with the commands in `lenhkhoitao.txt`, and do not commit private keys.
 