# Software Requirement Specification for Electronic Warfare Repository Website



# Table of Contents
## 1. [Introduction](Introduction)
#### 1.1 [Purpose](Introduction-purpose)
#### 1.2 [Document Conventions](#Subtitle-of-my-topic)
#### 1.3 [Intended Auidence and Reading Suggestions](#Subtitle-of-my-topic)
#### 1.4 [Product Scope](#Subtitle-of-my-topic)
#### 1.5 [Definitions and Acronyms](#Subtitle-of-my-topic)

## 2. [Overall Description](#Title-of-my-document)
#### 2.1 [Product Perspective](#Subtitle-of-my-topic)
#### 2.2 [Product Functions](#Subtitle-of-my-topic)
#### 2.3 [User Classes and Characteristics](#Subtitle-of-my-topic)
#### 2.4 [Operating Environment](#Subtitle-of-my-topic)
#### 2.5 [Design and Implementation Constraints](#Subtitle-of-my-topic)
#### 2.6 [User Documentation](#Subtitle-of-my-topic)
#### 2.7 [Assumptions and Dependencies](#Subtitle-of-my-topic)

## 3. [External Interface Requirements](#Title-of-my-document)
#### 3.1 [User Interfaces](#Subtitle-of-my-topic)
#### 3.2 [Hardware Interfaces](#Subtitle-of-my-topic)
#### 3.3 [Software Interfaces](#Subtitle-of-my-topic)
#### 3.4 [Communication Interfaces](#Subtitle-of-my-topic)

## 4. [System Features](#Title-of-my-document)
#### 4.1 [System Feature 1](#Subtitle-of-my-topic)
#### 4.2 [System Feature 2](#Subtitle-of-my-topic)




## 5. [Other Nonfunctional Requirements](#Title-of-my-document)
#### 5.1 [Performance Requirements](#Subtitle-of-my-topic)
#### 5.2 [Safety Requirements](#Subtitle-of-my-topic)
#### 5.3 [Security Requirements](#Subtitle-of-my-topic)
#### 5.4 [Software Quality Attributes](#Subtitle-of-my-topic)
#### 5.5 [Business Rules](#Subtitle-of-my-topic)

## 6. [Other Requirements](#Title-of-my-document)
#### [**Appendix A: Glossary**](#Subtitle-of-my-topic)
#### [**Appendix B: Analysis Models**](#Subtitle-of-my-topic)
#### [**Appendix C: To Be Determined List**](#Subtitle-of-my-topic)

## 1. [Introduction](#Title-of-my-document)

#### 1.1 [Purpose](#Subtitle-of-my-topic)
The purpose of this document is to build an app to manage tables of engineers involved in electronic warfare company but also to store large amount of information about users of this app.
#### 1.2 [Document Conventions](#Subtitle-of-my-topic)
This template was taken from https://web.cs.dal.ca/~hawkey/3130/srs_template-ieee.doc.

Since requirements are subject to certain priorities, the numbers to which these requirements are relevant are shown in incremental order to highlight the importance of order.

#### 1.3 [Intended Auidence and Reading Suggestions](#Subtitle-of-my-topic)
This document is intended for developers and users of this app. It can be read with default sequence that it has been prepared.
#### 1.4 [Product Scope](#Subtitle-of-my-topic)
The purpose of the app is to ease the job of electronic warfare engineers by allowing them to manage tables of systems which are related to them. The app is based on a database which collects and store the information of both users and tables which they update/change. With the help of this website the engineers will earn time by managing tables of the systems which might have significant impact on a project. 

#### 1.5[Definitions and Acronyms](#Subtitle-of-my-topic)
|Acronym|Definition|
--|--
|DB|Database|
|UML|Unified Modeling Language|
|ER|Entity Relationship|

## 2. [Overall Description](#Title-of-my-document)
#### [2.1 Product Perspective](#Subtitle-of-my-topic)
App is developed for certain users that works on electronic warfare industry. Also access to this app will be limited to them.  It can be used on windows, linux and Mac.
#### [2.2 Product Functions](#Subtitle-of-my-topic)
* Create new user
* Create new role
* Add new radar
* Delete radar
* Update radar
* Add new laser
* Delete laser
* Update laser

A class UML diagram describes the functionality can be seen as:
![](https://github.com/catdalf/software-documentation/blob/main/classdiagram.jpg)



#### [2.3 User Classes and Characteristics](#Subtitle-of-my-topic)
* Advanced users that are engineers of electronic warfare industry.
* System administrator
#### [2.4 Operating Environment](#Subtitle-of-my-topic)
* Windows 10
* Mac OS X
* Linux
#### [2.5 Design and Implementation Constraints](#Subtitle-of-my-topic)
The app is developed in C# and .NET. These are especially chosen for collaboration of front-end and back-end of this app.
#### [2.6 Assumptions and Dependencies](#Subtitle-of-my-topic)
In order to use the app, setup and internet connection is necessary. Moreover, this internet connection needs to be private that the electronic warfare company uses just for declared users.

# 3. [External Interface Requirements](#Title-of-my-document)

## 3.1 [User Interfaces](#Subtitle-of-my-topic)
## 3.2 [Hardware Interfaces](#Subtitle-of-my-topic)
App requires 256 megabytes of RAM and 700 megaHertz CPU.
## 3.3 [Software Interfaces](#Subtitle-of-my-topic)

## 3.4 [Communication Interfaces](#Subtitle-of-my-topic)
Requires internet connection that is only available for the users of electronic warfare company.






