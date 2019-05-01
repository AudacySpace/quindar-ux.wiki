## Quindar

This guide covers the basics of Quindar application. Quindar UI is a mission operations console to view and control the satellite. It contains widgets for visualizing data called Qwidgets

## Architecture

Quindar is built with the MEAN technology stack. There is lots of good introductory material on the [learn.mean.io](http://learn.mean.io/) website. The entire stack uses Javascript for both server side and client side elements.

MEAN is a framework for an easy starting point with MongoDB, Node.js, Express, and AngularJS based applications. It is designed to give you a quick and organized way to start developing MEAN based web apps with useful modules like Mongoose and Passport pre-bundled and configured. We mainly try to take care of the connection points between existing popular frameworks and solve common integration problems.

* **MongoDB** - Go through [MongoDB Official Website](https://www.mongodb.com/) and proceed to its Great Manual, which should help you understand NoSQL and MongoDB better.
* **Express** - The best way to understand express is through its [Official Website](http://expressjs.com/), particularly The Express Guide; you can also go through this [StackOverflow thread](http://stackoverflow.com/q/8144214/6115857) for more resources.
* **AngularJS** - Angular’s [Official Website](https://angular.io/guide/quickstart) is a great starting point. CodeSchool and google created a great [tutorial](https://www.codeschool.com/courses/shaping-up-with-angular-js) for beginners, and the angular videos by [Egghead](https://egghead.io/). Quantum uses AngularJS v1.6.
* **Node.js** - Start by going through Node.js [Official Website](https://nodejs.org/) and the documentation page as well as this [StackOverflow thread](http://stackoverflow.com/q/2353818/6115857), which should get you going with the Node.js platform in no time.

### Functional Components
Quindar is a dockerized application and the contains the following services/applications in its single Dockerfile.
* Nginx Server
* Netdata (System Health and Performance)
* Quindar MEAN stack application

## Quindar UI
Quindar UI consists of following components
1. [Dashboard](https://github.com/AudacySpace/quindar-ux/wiki/Dashboard)
2. [User Management](https://github.com/AudacySpace/quindar-ux/wiki/User-Management)
3. [Qwidget Management](https://github.com/AudacySpace/quindar-ux/wiki/Qwidget-Management)