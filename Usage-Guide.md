## Overview
Quindar includes two main components:

### Mega Proxy - Centralized server responsible for data transport, routing from all sources, plus de-duplication and data de/encryption.
### Quindar UI - The main mission operations console to view and control the satellite. It contains widgets for visualizing data called Qwidgets
**Quindar receives data from data sources which can either be a real spacecraft or a simulator.**

All components of Quindar are maintained in a public GitHub repository, under the organization name Quindar. The organization has a team for Audacy employees. To join:

  * Create a GitHub account (unless you have one already)
  * Ask an existing contributor for an invitation to the Audacy Space Organization
  * Login to Github and join the Audacy team. 

### Architecture
Quindar is built with the MEAN technology stack. There is lots of good introductory material on the learn.mean.io website. The entire stack uses Javascript for both server side and client side elements, 

MEAN is a framework for an easy starting point with MongoDB, Node.js, Express, and AngularJS based applications. It is designed to give you a quick and organized way to start developing MEAN based web apps with useful modules like Mongoose and Passport pre-bundled and configured. We mainly try to take care of the connection points between existing popular frameworks and solve common integration problems.

* MongoDB Go through [MongoDB Official Website](https://www.mongodb.com/) and proceed to its Great Manual, which should help you understand NoSQL and MongoDB better.
* Express The best way to understand express is through its [Official Website](http://expressjs.com/), particularly The [Express Guide](http://expressjs.com/); you can also go through this StackOverflow thread for more resources.
* AngularJS Angular’s Official Website is a great starting point. CodeSchool and google created a [great tutorial for beginners](https://www.pluralsight.com/codeschool), and the angular videos by [Egghead](https://egghead.io/).
* Node.js Start by going through [Node.js Official Website](https://nodejs.org/en/) and the documentation page as well as this [StackOverflow thread](https://stackoverflow.com/questions/2353818/how-do-i-get-started-with-node-js), which should get you going with the Node.js platform in no time.
* Quindar (Quindar UI and Mega Proxy) is deployed as a docker container on an AWS EC2 server.


### Components of the Functional Block Diagram include - 

**Quindar UI - All the below services/applications are dockerized**
* Nginx Server
* Netdata (System Health and Performance)
* Filebeat(for sharing the logs with ELK on devops)
* Quindar GUI application
* Test Quindar GUI docker container(which is created on each commit, and deleted after the test cases pass)

**Mega Proxy - All the below services/applications are dockerized**
* Nginx Server
* Netdata (System Health and Status)
* Filebeat(for sharing the logs with ELK on devops)
* Mega Proxy application
* Test Mega Proxy docker container(which is created on each commit, and deleted after the test cases pass)

**Database Server - It resides on AWS and follows this architecture**

**DevOps Server - Only ELK is dockerized in this server**
* Nginx Server
* Netdata (System Health and Status)
* Webmin (System configuration tool)
* Jenkins (CI/CD tool for automated deployment)
* ELK (For centralized logs from Mega Proxy and Quindar UI applications)

