 ## KALI TOOLS:

### 1: INFORMATION GATHERING


_1.1: NMAP_

Nmap (“Network Mapper”) is an open source tool for network exploration and security auditing. It is designed to rapidly scan large networks, although it works fine against single hosts.

N-map uses raw IP packets in novel ways to determine what hosts are available on the network, what services (application name and version) those hosts are offering, what operating systems (and OS versions) they are running, what type of packet filters/firewalls are in use, and dozens of other characteristics.


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/dc63ed13-367e-456f-9846-f9e45553b947)

_**-sV: This flag represents version, flag which will put forward the version of the software running in the specific port.**_


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/eb4af3c4-c248-4e06-a4ec-1ff9edc9c6d0)

_**-p: Displays the actual version of a specific port.**_




### _1.2: Maltego_

Maltego is a data visualization tool used for link analysis and data mining. It helps in mapping relationships between entities on the internet.
Maltego does the following operations:

•	Visualizes relationships between people, groups, websites, etc.


•	Gathers information from various sources and APIs.


•	Provides an intuitive interface for data representation.






_**1.2.1: Starting an investigation**_

* The easiest way to start a new investigation is by using Machines in Maltego. These Machines are automated sequences of Transforms in Maltego that allow users to run multiple queries or operations with a single click.

* Transforms in Maltego are operations or functions that retrieve, manipulate, or query data from various sources or APIs to create visual representations within the Maltego interface.


* To begin, click on the “Machines” tab at the top of the Maltego window.


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/bb71b44e-7e90-48dc-9049-dd81005fae29)


_Next, select “Run Machine” to select the Machine you want to run._

![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/4bf904e6-d71b-4227-b52c-adb424ce47ed)


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/51ef7349-7bc0-4356-8078-b7d5bc9bbb41)

Choose “Company Stalker” and click “Next.” 

This Machine aims to locate email addresses associated with a domain, map these to corresponding social media profiles, and finally, attempt to retrieve or analyze any related metadata.


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/89b6e73e-d9e5-4680-9891-6863f3ec4420)

![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/adc9a2f9-82c9-4da2-8245-d3fd4351131d)




_1.3 LEGION:_


* It is a comprehensive security toolset specifically developed for pentesting purposes.


* Legion is not only a single tool but rather a collection of various security tools and scripts that are packaged together to facilitate penetration testing, vulnerability analysis, and security assessments.


* It's often used by security professionals and ethical hackers to identify weaknesses in systems and networks, helping organizations improve their security posture by addressing these vulnerabilities.


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/6ca30319-9f2f-493a-9d8c-b44a49584366)

Enter the ip of the the vulnerable machine in the field. And make sure the connection b/w the device and the vulnerable device is active.


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/6b28acc6-d5ef-4c64-8afc-5d2241b903e4)


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/59a9dffd-4ca6-4dbb-b59e-943c9cc1857b)


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/ae37fa09-9b1d-4fc9-8fe8-5cb0ae4c6948)


_In the above screenshot the active ports and protocols associated with the ports are displayed._


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/97a9200a-cc37-43a6-8c00-6528b334aa51)


_The result section (script) contains the exploit associated with the port which can be viewed in the screenshot._



### **2 : Vulnerability Scanning**

_**2.1 Nikto Tool:**_

Nikto is a popular open-source web server scanner that helps identify potential security vulnerabilities on web servers. It's designed to perform comprehensive tests on web servers to discover common issues and misconfigurations that could be exploited by attackers.


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/0e4b77af-d228-44be-b3fb-0cabb1fa8bd5)


_To test the https secure website, we need to add the flag -ssl and to export the scan result we need to add -o flag._

![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/5ad925ef-3a1d-47ce-b5f9-43da8c6dae61)


### **2.2 Nmap Scripting Engine (NSE):**

* The Nmap Scripting Engine (NSE) is a powerful component of the Nmap (Network Mapper) tool that allows users to automate a variety of tasks during network exploration and security scanning. 

* NSE is designed to extend the functionality of Nmap by enabling users to run scripts to perform tasks beyond traditional port scanning. These scripts can be used to gather additional information about target systems, detect vulnerabilities, or even automate exploitation. 


_Nmap script scan can be done by adding -sC flag to the nmap command._


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/352f167a-30a5-4ba9-80b2-a0413350442a)

_We Can check specify scripts for the service by adding flag --script <script-name>_


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/0961dc9f-0625-4b9e-9115-892c6dd20da2)


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/bfbb230a-9407-4a63-9a71-fb15f1e3ed54)



### **3.Web Application Analysis:**

**3.1 Gobuster: Web Crawler and Directory Enumeration**

* Gobuster is an open-source tool designed for scanning web applications to discover hidden files and directories. 

* It is commonly used in penetration testing and ethical hacking activities to identify potential vulnerabilities in web servers. 

* Gobuster works by sending HTTP requests to a target server and analyzing the responses to determine the existence of directories or files that may not be directly accessible through the web interface.


_gobuster command format: gobuster dir -u <target-machine-ip> -w <wordlist-location>_


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/6159c623-e612-4287-bb13-640629c94103)


**3.2 Burpsuite:**

Burp Suite is an integrated platform for performing security testing of web applications. Its various tools work seamlessly together to support the entire testing process, from initial mapping and analysis of an application’s attack surface, through to finding and exploiting security vulnerabilities.


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/4889eb09-1f42-4b90-a4c4-2caef5cd08d3)


![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/843c9a6b-5c97-410c-939f-e5b52f178526)

_Make sure to enable proxy_

**_And we can see that the email and password is displayed in the burpsuite window_**




_**3.3 Whatweb:**_

WhatWeb identifies websites. It recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices.

![image](https://github.com/adithya-9801/Cyberlab/assets/103358857/affcc77a-ca6a-450f-8b19-28c2322bd0cc)























