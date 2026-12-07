1- Network Fundamentals: IP Addresses and Domain Name System

Purpose of an IP Address:

An Internet Protocol address functions as a unique numerical identifier assigned to every device connected to a computer network that uses the Internet Protocol for communication. Similar to a physical street address or shipping destination, an IP address enables network routers and switches to accurately direct data packets from a source device to a specific target host across local networks and the internet.

Purpose of the Domain Name System (DNS):

While networking hardware relies on numerical IP addresses to route traffic, human users find text-based domain names far easier to remember. The Domain Name System operates as a distributed directory service for the internet, performing automated resolution between human-readable domain names and their corresponding numerical IP addresses. When a user inputs a domain name into a web browser, DNS queries retrieve the associated IP address so the client application can initiate a connection to the correct web server.



2- Linux Core Commands Reference

 2.1 File and Directory Navigation

Managing the Linux file system hierarchy relies on terminal utilities designed to navigate, create, copy, move, and remove files and directories.

 ls: Displays the contents of the current working directory or a specified directory path, including files and subdirectories.
 
 cd: Changes the current shell working directory to a specified target directory path.
 
 pwd: Prints the absolute path of the current working directory to the terminal output.
 
 mkdir: Creates one or more new directories within the target path.
 
 rmdir: Removes empty directories from the file system.
 
 rm: Deletes specified files or non-empty directory trees when executed with recursive options.
 
 cp: Copies files or directories from a source location to a destination path.
 
 mv: Relocates files and directories to a new path or renames them within the current directory.
 
 ln: Creates hard or symbolic links pointing to a target file or directory.
 
 find: Searches the directory tree for files matching specific search criteria such as name, size, or modification date.

 2.2 File Inspection, Editing, and Data Manipulation

Examining document contents, searching text patterns, sorting dataset lines, and modifying configuration files are primary tasks in Linux system administration.

 cat: Concatenates and displays the full text content of one or more files directly to the terminal output.
 head: Displays the initial lines of a specified text file.
 
 tail: Outputs the final lines of a text file, frequently used for monitoring active log entries.
 
 less: Displays file contents in an interactive, paginated viewer allowing forward and backward navigation.
 
 grep: Searches files or piped standard input for lines matching a specified regular expression or text string.

 sort: Arranges lines of text files in alphabetical or numerical order.
 
 uniq: Filters out adjacent duplicate lines from a sorted text file or standard input.
 
 stat: Displays detailed status metadata for a file or file system, including file size, permissions, and timestamp attributes.
 
 nano: Launches a user-friendly, terminal-based text editor for inspecting and editing text documents.

 2.3 System, Process, and User Administration

Monitoring system resources, managing active execution processes, and maintaining user account credentials are essential administrative functions.

 ps: Reports a snapshot of currently running system processes and their associated process identifiers.
 
 kill: Sends a termination signal to a specified running process identifier to stop its execution.
 
 lsof: Lists open files across the system along with the active processes that opened them.
 
 whoami: Prints the effective username of the currently logged-in user shell.
 
 passwd: Updates or changes user account passwords in the system authentication database.

 2.4 Basic Network Diagnostics

Diagnosing network connectivity and monitoring active socket interfaces require lightweight terminal diagnostic tools.


 ping: Sends ICMP echo request packets to a remote host to test network connectivity and round-trip latency.

 netstat: Displays active network socket connections, listening ports, and network interface statistics.
 
 ifconfig: Configures or displays network interface settings, including assigned IP addresses and hardware MAC addresses.

