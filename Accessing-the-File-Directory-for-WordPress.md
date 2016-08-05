**Point Person: Dana Haugh, Web Services Librarian, dana.haugh@stonybrook.edu**

This document will walk you through accessing the file directory for WordPress using FTPs or through the command line.  _WEBFORGE is the name of the server we're running our library's WordPress development site._


***
#Accessing the directory  
There are a few ways you can access the website directories. The following instructions will offer guidance for [FTP](https://github.com/danahaugh/web/wiki/Accessing-the-File-Directory-for-WordPress#ftp-client) and [command line](https://github.com/danahaugh/web/wiki/Accessing-the-File-Directory-for-WordPress#using-the-command-line) entrance.  
## FTP client

If you already have an FTP client installed on your computer, skip to the [next step](https://github.com/danahaugh/web/wiki/Accessing-the-File-Directory-for-WordPress#using-the-ftp). If you don't:

Download WinSCP (Windows) <https://winscp.net/eng/download.php> or FileZilla (any operating system) <https://filezilla-project.org/> or whichever client you prefer.   
Follow the instructions to ensure the client is properly installed on your computer.

## Using the FTP
Open the client.  
Select “SFTP” for the File Protocol.  
The host name should reflect the file directory you are attempting to access (development site(s) or live site).

###For the Live Site

**Host name:** http://library.stonybrook.edu/  
**Port:** 22  
**Username:** (what you use to login to WP)  
**Password:**  

###For the Development Site (webforge)  
**Host name:** http://webforge.library.stonybrook.edu  
**Port:** 80  
**Username:** (what you use to login into WP)  
**Password:**  

Once you have logged in, follow the path to locate and edit files. (Skip to Path Structures)

  
  
##Using the Command Line

_For Windows_:  
Command Prompt

_For Mac_:  
Terminal

Open your command-line interface. Type the following structure in order to access the directory you desire:  

**For webforge**  
    
     ssh [username]@webforge.library.stonybrook.edu 
 

**For live site**  
   
     ssh [username]@library.stonybrook.edu  
   

Press enter. You will then be prompted to enter your password.  
Depending on the access you have, you may need to login as 'root' in order to make changes to files. To switch to root access, type the following:  

    sudo su root  

You should now see 'root@webforge' or 'root@library' depending on the directory you are working on.

#Path Structures

