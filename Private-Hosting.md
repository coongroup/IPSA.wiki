# Overview
The documents and code used to run IPSA can easily be ported over to a private server instance. This section of the wiki is meant to guide the user through the process of uploading the source code, configuring the database, and updating configuration files. 

# Contents

- [Server Configuration](#server-configuration)
    - [Minimum Hardware & Software Requirements](#minimum-hardware-&-software-requirements)
    - [Suggested Hardware & Software Requirements](#suggested-hardware-&-software-requirements)

- [Database Configuration](#database-configuration)

- [Uploading Modifications](#uploading-modifications)

# Instructions

## Server Configuration
IPSA was developed and tested on a [XAMPP server](https://www.apachefriends.org/index.html) and is currently hosted on a server running a LAMP stack. XAMPP is an acronym for:

**X** - Cross-operating system, i.e. Windows, Linux, ect.<br/>
**A** - Apache HTTP web server<br/>
**M** - MySQL database<br/>
**P** - PHP<br/>
**P** - Perl (not utilized in IPSA)<br/>

### Minimum Hardware & Software Requirements
* **OS** Windows or Linux
* **CPU** - 2 cores, 2.4 Ghz
* **RAM** - 2 GB 
* **Storage** - 150 GB
* **Apache** - Version 2.3 or later. 
* **PHP environment** - Version 5.2 or higher. Required for *PHP Data Object* support.
* *Note - IPSA runs on a 1 vCPU, 1 GB RAM virtual machine. However, it didn't behave nicely under heavy use. May be fine for an individual user.*

### Suggested Hardware & Software Requirements
* **CPU** - 4 cores, 2.4 Ghz
* **RAM** - 4 GB 
* **Storage** - 500 GB
* **Apache** - Version 2.4 or greater. 
* **PHP environment** - Version 7.0+.

## Implementing Source Code


## Database Configuration