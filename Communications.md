This document discusses using the -r | --remote mode of operation.

This for accessing a Collection or backing-up a data library over a LAN or
the Internet using two computers both running ELS. All data traffic is encrypted.

Communication follows the publisher/subscriber paradigm. In this scenario the
Subscriber is the server-side and the Navigator or Publisher is the client-side.
Therefore the Subscriber Listener must be up and running before the Publisher-side
is started.

## Option Handling

### Authentication and Authorization

The Publisher and Subscriber perform a complex automated "handshake"
when a new connection is initiated so no manual "login" is required.

Authentication is Publisher/Subscriber specific unless a Subscriber Listener
is running with the ``-A|--auth-keys [file]`` option. With that authentication
is matched against the authentication keys file. So a single Subscriber Listener
can connect to one or more remote ELS instances concurrently. The current limit
is 100 connections.

The ``-A|--auth-keys [file]`` option is required for a Hint Server. Create the
authentication.keys file using Navigator, System, Authentication Keys.


When using the built-in manual terminal to access more
sensitive commands manual authorization is required. The interactive command:
```auth "[password]"``` is used where the password is the one specified by the
listener with the ``-a | --authorize password`` option.

### Remote Modes

```
  -r P = remote-publish     // Navigator or Publisher for -r S
  -r L = pub-listener       // Publish Listener for -r T
  -r M = pub-manual         // Publisher stty manual terminal for -r S

  -r S = sub-listener       // Subscriber Listener for -r P|M
  -r T = sub-terminal       // Subscriber stty manual terminal for -r L

  The mode letter is case-insensitive.
```

### Behavior Changes With -r P|S Option

 1. For the Publisher (-r P):
    1. -p causes the publisher to scan for the latest data
    2. -P the publisher will import a local collection file
    3. -s causes the publisher to import a local subscriber file
       for site-related data then request the subscriber's data
    4. -S the publisher will import a local subscriber collection file
    5. -t causes the publisher to request the subscriber's targets
    6. -T the publisher will import a local subscriber targets file


 2. For the Subscriber (-r S):
    1. -p and -P are equivalent; only site-related data is used
    2. -s causes the subscriber to scan for the latest data
    3. -S the subscriber will import a local collection file
       and will FORCE the publisher to take that data
       when a connection is made
    4. -t the subscriber will import a local subscriber targets file
    5. -T causes the subscriber to FORCE the publisher to take the 
       subscriber's targets file

## Configuration

Some items are required in the JSON Library file to support 
communications. Some are optional. 

 1. Host : The hostname:port to connect to for outgoing connections,
    e.g. mybox.home.local:29900. If a port is not specified 50271 is
    used as the BASE port number. An IP address may be used instead
    of a hostname.    


 2. Listen : Optional. If specified the hostname:port to listen for
    incoming connections as a listener, e.g. mybox.home.local:30000.
    If a port is not specified 50271 is used as the BASE port number.
    An IP address may be used instead of a hostname. If not specified
    the "host" value will be used.


 3. Flavor : The flavor of operating system: windows, linux or apple (only)


 4. Terminal allowed : true or false (only). If an interactive manual
    terminal connection is allowed


Caution: Be sure DNS resolves the hostname correctly to ensure the correct
IP address is used for both outgoing connections and incoming listeners.
For example, be sure a listener is not listening on localhost 127.0.0.1
when a LAN or Internet connection is desired - the connection will fail.

### Port Numbers and Servers

Two servers are started for each back-up session, one for commands using STTY
and one for transferring files using SFTP. For the Navigator a second SFTP
session is started for passing metadata while a transfer is active. For the
-r L + -r T options a second set of servers is started on the subscriber end.

The port numbers are sequential starting with the port specified in the
"host" and "listen" parameters. For example if the site is mybox.home.com:30000 that
port is used for STTY and 30001 is used for SFTP.

If it is the Navigator or a -r L + -r T session the extra
STTY and SFTP sessions increment the port + 1.

### Network Address Translation (NAT)

The optional "Listen" parameter supports using NAT or port forwarding
from an Internet router or gateway to a computer on its LAN.

The "Host" parameter would be defined as the outside Internet IP address
or DNS name that routes incoming requests from a publisher to the computer
defined by the "listen" parameters where ELS is running.

If the "Listen" parameter is not defined "Host" is used.

### Firewall Rules

ELS publishers and subscribers use up to 4 ports. Starting with the Host
or Listen port. For example: 30000, 30001, 30002, 30003.

The Hint Server uses 2 ports and must be different than the Subscriber. 

All port numbers must be > 1024, and > 20000 is recommended. The
maximum port number is 65532 with the +1 increments.

## Manual Terminal

### Interactive Sessions

The publisher (-p M) and subscriber (-p T) command-line options have
commands for interacting with the ELS STTY server manually using the
built-in terminal.

### Commands

Manual terminal commands:

 1. auth [password] : Access authorized commands
 2. collection : Get collection data from remote
 3. space [location] : Get the free space of location on remote
 4. targets : Get targets file from remote
 5. help
 6. bye : Disconnection session, leave listener running
 7. logout : Exit current authorized level
 8. exit, quit : Disconnect and inform the subscriber listener to exit

Manual terminal to subscriber (-r S and -r M) "authorized" commands:
 1. status = server and console status information
 2. (more on the way)

Manual terminal to publisher (-r L and -r T) "authorized" commands:
 1. status : Display server and console status information
 2. find [text] : Search collection for all matching text, use the
 'collection' command to refresh the data
 3. get [text] : Like find but offers the option to copy the
 listed items in overwrite mode

### Remote Desktop (RDP) Access to Linux Systems

If you are accessing a Linux data system with RDP there have been 
issues with the manual terminal GUI displaying correctly on some systems. This 
is due to the RDP color depth and it not caused by Java or ELS. 

Solution: In RDP go to the Options, then the Display tab. Change the color
depth to 16-bit instead of 32-bit.

### Look 'n Feel

The Java Look 'n Feel used by default depends on the operating system
Java is installed on, Windows, Linux or Macintosh.

The default Look 'n Feel can be overridden by adding an argument to
the Java command line to -D define the desired value.

Valid values, depending on the operating system, are:
 * Linux : -Dswing.defaultlaf=com.sun.java.swing.plaf.gtk.GTKLookAndFeel
 * Windows : -Dswing.defaultlaf=com.sun.java.swing.plaf.windows.WindowsLookAndFeel
 * Any : -Dswing.defaultlaf=com.sun.java.swing.plaf.motif.MotifLookAndFeel
 * Any : -Dswing.defaultlaf=com.sun.java.swing.plaf.metal.MetalLookAndFeel

Using this technique requires executing ELS directly with Java and **not** using
the provided launcher application.

<br/><br/>
