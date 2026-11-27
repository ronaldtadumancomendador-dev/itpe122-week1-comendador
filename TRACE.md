# Part A — Trace a URL

## A1. DNS Lookup

Command used:
nslookup www.dorsu.edu.ph

Output: Server:  UnKnown
Address:  fe80::1

Non-authoritative answer:
Name:    www.dorsu.edu.ph
Addresses:  2606:4700:3036::6815:1e68
          2606:4700:3036::ac43:acbf
          104.21.30.104
          172.67.172.191

          ## A3. URL Journey Diagram

![My URL trace diagram](images/trace-diagram.png)

## A4. Understanding the Web

### 1. What is the difference between a client computer and a server computer?
A client computer is the device used to access a website, while a server computer is the computer that stores and provides the website's information

### 2. What will happen if DNS fails when you try to visit a website?
If DNS fails, the browser will not be able to find the website's IP address. Because of this, the website may not load, and an error message may appear.

### 3. What is the difference between HTTP status codes 200, 301, and 404?
An example of a 404 error is when I click a link to a webpage that no longer exists or has been removed.