Welcome to the 327-project wiki! This is the SRS of a e commerce site: 





Software Requirements Specification for E commerce Website
Prepared by
Md. Ahasanul Hoq(1521687042)
Ariful Islam Shanto (1711976042
Nusrat Jahan(1711582042)
Mushfiq Uddin Ahmed(1711141642)

Created: 19 February 2020 
i
Contents

Revision History
1
1
Introduction
2
	1.1
Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
2
	1.2
Intended Audience  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
2
	1.3
Intended Use  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
2
	1.4
Product Scope  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
2
	1.5
Risk Definition  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
3
2
Overall Description
4
	2.1
User Classes and Characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4
	2.2
User Needs  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4
	2.3
Operating Environment  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4
	2.4
Constraints  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4
	2.5
Assumptions  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4
3
Requirements
5
	3.1
Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
5
	3.2
Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
6
Appendices
7
A
Glossary
8
 
1

Revision History

Revision	Date	Author(s)		Description
1.0	18.02.2020	Mushfiq	Uddin	Chapter 1 - Introduction
		Ahmed		
2.0	18.02.2020	Nusrat Jahan	Overall Description
3.0	18.02.2020	Ariful Islam Shanto	Overall Description
4.0	18.02.2020	Md. Ahasanul Hoq	Requirements
5.0	19.02.2020	Md. Ahasanul Hoq	Final Version
 
2

Chapter 1


Introduction

1.1	Purpose

An e-commerce website is any type of business that involves the use of the internet and selling a product or service. The first thing that comes to mind is an online store, like Amazon, that sells goods that are then shipped to a customer. The purpose of this website is

•	Sell the best product and items as per customers needs.

•	For getting higher revenue

•	Give product as per the latest technology

•	Mobile ready design

•	Giving best user experience while purchasing

•	Re marketing past visitor


1.2	Intended Audience

The whole website is for all class of people. People can find their necessary items or goods from here and received as early as possible. Diﬀerent varieties of product will be introducing here to grab their attention. Reader will have the option to set his/her priorities accordingly.


1.3	Intended Use

Our intended users are, who is are interested to shop online. Who has at least one bank account in any bank account and University students.


1.4	Product Scope

There will be lots of products according to customer’s choice. The main purpose of this website is to serve the best product ensuring the quality. One can purchase an item as like other websites like amazon, Alibaba. But our service will provide some better outlook view of user choice. There will more convention rate, there will be more sales revenue.
 
Chapter 1: Introduction	3


1.5	Risk Definition

To prevent unregistered users to bypass the registration interface to trade directly into the application system, the Web shop system uses Session object to register verification. In a Web shop system whose source code will not be passed to the client browser, thus avoiding the abbreviation of the source of plagiarism by others to enhance the security of the program. In addition, the people who operate the computer are one of the biggest potential threat to information security. That is to say, the administrator can’t give out or reset password, change any data without verifying who the information is for, it would let anyone easily to get access to the system.
 
4

Chapter 2

Overall Description

2.1	User Classes and Characteristics

User of this website should be familiar with the process of purchase. They can search for items as their need. They can add items in their cart. They can also cancel the order and update items for purchase. They can cancel the order. But the cancelation must be done within a specified time such as 24 hours.


2.2	User Needs

Allow customers to quickly find what they are looking for. Keep customers from having “decision paralysis”.

Increase conversions by naturally limiting the number of clicks to checkout.


2.3	Operating Environment

A full internet connection is required. It will run in any Operating system and browser like Mozilla Firefox, Internet Explorer, chrome etc.


2.4	Constraints

Users must have an internet connection. Users should have java script enabled on their browser. Users must be registered to use the main functionality of the software. Only the admin can access the whole system.


2.5	Assumptions

The details related to the product, customer, payment and service transaction provided manually. Adminis-trator is created in the system already. Roles and tasks are predefined.
 
5

Chapter 3

Requirements

3.1	Functional Requirements

(a)	User Registration: Everyone can view the products but only the members can checkout it become control by administrator. For being member of website, the customer needs to register for membership.

(b)	User Profile: The User Profile page is area that given user maintains his /her own information. The user can only change his/her password required. The user can browse and search the item and add to shopping cart and can checkout and also the user can edit profile that include change shipping address and details. For other information to be changed, the super admin and admin privilege is required.

(c)	Order History: User must be able to view his/her orders history. Each customer must be able to view placed order status. Customer should be able to validate and confirm their invoice.

(d)	User Friendly Interface: The User will be given a web interface which allows easy browsing through the diﬀerent rooms. Basically the items in the shop are well Organized and well-presented so that a user can find his enquired item easily.

(e)	Push Notification: The admin should send any news to all members.

(f)	Administrator Control Domain: Web Portal Administration- The admin can edit the catalog details, and also can add new items can delete items, can change price can see feedback. The system can push no-tification to every member of online store. User Administration- This includes registration processing, user deactivation, user suspicious and required password change. Website Statistics- This includes number of users, usage reports, upload reports, download reports, and performance metrics.

(g)	Administrative: Administrative must be able to add/modify customer. System must be able to ac-cept orders from the customer via email or online form. System must generate perform and customer invoice against an order, system must be able to view order history of a customer. system must be able to validate and manage customers order against payments.

(h)	Online Payment System: System should give the privilege to the users to pay their payments thorough online payments like visa master cards and bkash, rocket.

(i)	Online Shopping System Security: One of the most important point in web base systems is the security specially for Online Shopping and the protection of the asset from hackers and attackers.
 
Chapter 3: Requirements	6


3.2	Non Functional Requirements

Backup: Backup is useful in recovering your data in the event of an electronic disaster like hardware failure or a break-in that changes or otherwise damages your data. It copies of all the important computer files kept in another location. So if the database is quite large that has to extract file first. That means, storage is the base of a backup system. System shall automatically make backups after every 4 months. This can be tuned according to company needs too.

Performance:

-	Fast Response Time for User Login The average response time for user login after entering user name and password should be no more than 3 sec and the maximum response time should be 10 seconds.
-	Fast Average Time for Rendering a Page After clicking on any link the result should be rendered within no more than 1 second in average and it should not take more than 10 seconds in maximum.

-	Minimum number of concurrent users The application should be able to address at least 600 users concur-rently.
Data security: User data is very important, because users provide their payment information like card or bank or bkash rocket information. If this data are not secured enough it will decrease users

Appendices
 
7
 
8


Appendix A


Glossary

We don’t need any glossary for the document.

