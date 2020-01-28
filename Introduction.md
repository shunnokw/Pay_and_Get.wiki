# Background Information
In recent year, peer-to-peer (P2P) mobile payment system become a big trend in the world, especially in Asia as every country are trying to become a cashless society. In this trend, peer-to-peer mobile payment system become an important role. Under this big trend over the world, Hong Kong, as an international finance center, have many companies such as bank are developing P2P mobile payment system, for example, PayMe by HSBC, O! ePay by Octopus. These are some big brand P2P payment system widely adopted in Hong Kong.

In this project, I am going to develop a P2P mobile payment system. It will be on iOS platform. Payment will be process on physical channel and in a secure way. For physical channel. The application will apply location-limited channel. The properties of this method are the location of the user is recorded by the system and the system will check whether the payer and payee are close to each other or not so that it can encounter the security issues. It limited the user in short range transaction, and it will be difficult to eavesdrop/modify data or relay attack. Also RSA encryption will be adopted to ensure the data are not being modified. 

The main target of this project is to provide a convenient way for small merchants in Hong Kong to accept electronic payment. Since many existing payment methods, e.g. credit card, need to have special hardware or even need to pay administration fee. With this application, shop only need to have a mobile phone and they can accept payment.

This application can make use of mobile platform to make contactless payments at a merchant’s point-of-sale terminal. It will be useful for small merchants that can accepts payments with only mobile phone or tablet. The app can use physical location-limited interaction (e.g. WIFI, location services etc.) between devices to facilitate a secure payment

# Problem Aims and Objectives
The largest technical problem I need to solve is the security issue and connection problem. As this application involve money trading, all information should be processed carefully. It is easy to build an application that contain payment functions, but the most difficult part is to ensure a secured platform so that user can have confident to use it.

To encounter the problem, A physical channel – a location limited channel and QR code are used. User need to turn on the location service on their mobile device. The application will check whether they are in the limited distance or not. After confirming they are nearby, the receiver’s (shop) device will show a QR code and payer (customers) can use the camera in the application to scan the QR code to initial the payment. The QR code will refresh every 60 seconds to make sure payment are process within time limit. Also, RSA encryption are used to make sure the data are not being adjust by any other people.

Objective:
* 1. Simple and fast user interface
* 1. Support both tablet and phone on iOS platform
* 1. A QR code scan and generation system to process the payment
* 1. RSA secured data
* 1. Location service to make sure payment are processed nearby
* 1. WIFI signal check if location services failed
* 1. Biometric authentication (Touch ID/Face ID) to process payment faster

For QR code transaction, PayMe’s System will be use as reference. And for Location limited channel, Ofo Bike’s system will be use as reference. They will be mentioned with more detail in literature review part.
