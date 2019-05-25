# DRAFT - Najaf Mall Requirements - Phase 1

This document describes the requirements for the first phase only of the Najaf Mall system. 

Future phases will include the following work
1. iOS
1. Administrator Portal
1. Layout Enhancements to Customer/Seller Apps.

## User Types
1. Customer
1. Seller
1. Administrator

## Apps and Sub Systems

In the first phase, there are 3 sub-systems that the different type of users will interact with:
1. Customer App
1. Seller App
1. Firebase (to be used by Administrator) in Phase 1.

In the first phase, the two apps are Android based only. Also, initially Administrators will only use Firebase to interact with the system. Future phases will have a separate application for the Administrator.

![Systems](https://user-images.githubusercontent.com/513204/58060711-9d60c900-7b40-11e9-806e-95a79548e2ad.jpg)

## Use Cases

1. As a Customer, I can register myself in the Customer App (using Phone number)
1. As a Customer, I can display my own QR code to the Seller
1. As a Customer, I can see my points
1. As a Seller, I can login to the Seller App
1. As a Seller, I can enter a transaction by reading customer’s QR code
1. As a Seller, I can view all transactions that I entered today
1. As an administrator, I can view all transactions
1. As an administrator, I can push a notification to all customers using the Customer App

![](https://user-images.githubusercontent.com/513204/58060499-a1d8b200-7b3f-11e9-8241-2a8949f953d6.jpg)

### As a Customer, I can register myself in the Customer App

Precondition: Customer App is installed in Customer phone (Android)

Steps:
1. Customer select to register.
1. Customer enters phone number and name, and clicks Register.
1. In the App, the Customer is presented with a page requiring verification number.
1. In the Phone, Customer receives a notification on his/her phone with a validation number.
1. Customer enters the received validation number in the verification page.
1. If validation number is correct, the Customer is registered and logged in.

### As a Customer, I can display my own QR code to the Seller

Precondition: Customer is logged in.

Steps:
1. In the Customer App, Customer selects "QR Code"
1. In the Customer App, QR is displayed
1. Customer can show the QR Code to the seller to be scanned.

### As a Seller, I can login to the Seller App

Precondition: Seller is registered.

In the Seller App:
1. Seller selects "Login"
1. Seller enters username and password????
1. If the credentials are correct, the Seller is taken to the Seller App Home Page.

### As a Seller, I can enter a transaction by reading customer’s QR code

Precondition: Seller is logged in to the Seller App.

In the Seller App:
1. In the Seller App, the Seller selects "New Transaction"
1. The Seller scans the QR Code displayed by the Customer in the Customer App.
1. The Seller enters: Transaction Num, Amount, and submit.

### As a Seller, I can view all transactions that I entered today

Precondition: Seller is logged in to the Seller App.

In the Seller App:
1. The Seller selects "Today's Transactions"
1. The Seller sees a list of transactions processed today.

### As an administrator, I can view all transactions

Precondition: None

In Firebase:
1. The Administrator logs in.
1. The Administrator can see a list of transactions from all stores in any time period.
1. ??? more details required here.

### As an administrator, I can push a notification to all customers using the Customer App

Precondition: Administrator is logged in to Firebase
1. ??? Provide details here ???



