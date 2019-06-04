# DRAFT - Najaf Mall Requirements - Phase 1

This document describes the requirements for the first phase only of the Najaf Mall system. 

Future phases will include the following work
1. iOS
1. Administrator Portal
1. Layout Enhancements to Customer/Seller Apps.

## User Types
1. Customer
1. Seller
1. Customer Service
1. Administrator

## Apps and Sub Systems

In the first phase, there are 4 sub-systems that different type of users will interact with:
1. Customer App
1. Seller App
1. Customer Service App
1. Firebase (to be used by Administrator) in Phase 1.

In the first phase, the three apps are Android based only. Also, initially Administrators will only use Firebase to interact with the system. Future phases will have a separate application for the Administrator.


![2019-05-26_16-15-20](https://user-images.githubusercontent.com/513204/58386716-9f5bd980-7fd1-11e9-8be9-1f98fabfd32b.jpg)

`![Use Cases](http://www.plantuml.com/plantuml/png/RO_FJiCm3CRlUGhVM0zz0uGs2bSqki7TIjmsKffKiIiqeRqxDIFJndQqzVtvVMiMp3AFmGJg12H1zlqWu7mcApv5OmnQIHcQcIMDbF_E7OLmFZPkzAfK3yO-47mmDSZ4y6sA4Uhw2LOjzPw5SlNl_-dfQ-d8cQB0CmQCbY1ri4q-2bV6d1IR462VCJB-qd45ZtLT-fTmHpIUKOjPDGNu5BDF3WyFV1jLP1TJfZdR0PcMAG1mJVtYUGfuWFSMckIeKiLgPp7g1wE3roYKeILBVX9jA0N7wmeUD5xDjBYsUhybyPstg70NCsyXTD4TYrOSpPgYcyVm0m00)`

## Use Cases

### As a Customer, I can register myself in the Customer App

Precondition: Customer App is installed in Customer phone (Android)

Steps:
1. Customer enters _phone number_ and _name_, and clicks Register.
1. In the App, the Customer is presented with a page requiring _verification number_.
1. Customer receives a notification on his/her phone with a _verification number_.
1. The Customer App receives the _verification number_ and logs in the Customer and redirect to the main page which has the QR code.

### As a Customer, I can display my own QR code to the Seller

Precondition: Customer is registered.

Steps:
1. The Customer opens the App.
1. The Customer App displays the QR Code.
1. The Customer shows the QR Code to the seller to be scanned.

### As a Customer, I can view my current accumulated points.

Precondition: Customer is registered.

Steps:
1. The Customer opens the App.
1. The Customer App displays the current balance in the main page.

### As a Seller, I can enter a transaction by reading customer’s QR code

Precondition: Seller is logged in to the Seller App.

Steps:
1. In the Seller App goes to the main page (Scanner Page).
1. The Seller scans the QR Code displayed by the Customer in the Customer App.
1. The Seller enters: Transaction Num, Amount.
1. The Seller clicks "Submit"

### As a Seller, I can view all transactions that I entered today

Precondition: Seller is logged in to the Seller App.

Steps:
1. The Seller selects "Today's Transactions"
1. The Seller sees a list of transactions processed today.

### As an administrator, I can view all transactions

Precondition: None

Steps, using Firebase:
1. The Administrator logs in.
1. The Administrator can see a list of transactions from all stores in any time period.
1. The information may not be presented in the best way for reading. The Administrator portal will address this issue in future phases.

### As an Administrator, I can push a notification to all customers using the Customer App

Precondition: Administrator is logged in to Firebase

Steps, using Firebase:
1. Administrator goes to "Cloud Message"
1. Administrator enters the notification text.
1. Administrator selects the time and the frequency for sending the notification.
1. Administrator can't select specific number to send notification.

### As a Customer Service, I can redeem a specific Customer points.

Precondition: Customer Service is logged in to Customer Service

Steps:
1. Customer Service scans the QR Code displayed by the Customer in the Customer App.
1. Customer Service clicks "Submit"
1. (Outside this system) Customer Service gives a receipt to the customer indicating the redeemed amount.

## Data Flow

![2019-05-25_14-04-44](https://user-images.githubusercontent.com/513204/58373106-84686700-7ef6-11e9-8e8d-da1128e08b2f.jpg)

## Wireframes

![2019-05-25_14-05-02](https://user-images.githubusercontent.com/513204/58373105-84686700-7ef6-11e9-8a8a-e90bc61b2a8e.jpg)

![2019-05-25_14-05-43](https://user-images.githubusercontent.com/513204/58373104-84686700-7ef6-11e9-975e-85a818a7a1ed.jpg)

![2019-05-25_14-07-09](https://user-images.githubusercontent.com/513204/58373102-84686700-7ef6-11e9-8a52-d98b0d7bca06.jpg)

