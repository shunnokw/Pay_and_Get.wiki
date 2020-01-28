![](https://file.shunnokw.com/Picture1.png)

System name: Pay and Get

## Overall System Design
![](https://file.shunnokw.com/Picture2.png)

## Functional components
* Application user interface (XCode storyboard)
* Login System (Using Firebase authentication)
* Database store the record and user information (Using Firebase realtime database)
* Location service to check the location, they should be near
* WiFi connection checking system
* RSA encryption system to sign QR code data
* QR code generation and scanning system
* Biometric authentication system with Touch ID or Face ID

## NFC
As my system is focused on range-limited payment, payment through NFC would be one of my concerns. According form the article "How secure is NFC tech?" (Chandler, 2012), which is related to near-field communication (NFC). Although NFC is not a new technology, it started being used in the last few years. The trend of NFC is led by the “cashless society” concept. In my FYP, cashless payment will be made. Therefore, NFC is one of my options and the security of it should be considered. According to this article, NFC is safe enough for my project (Haselsteiner, 2006). NFC requires a shot range contact. Also, the device needs to be in active state. It is hard for hackers to process a payment without user’s authorization. However, is this project, I am not going to use NFC since Apple did not open the API for public app developer to use their build in NFC in iPhone.

## QR Code
The main problem of my project is to make sure all kinds of payment are processed in limited range. In the article “QR Code” (Soon, 2008), many benefits of QR Code technology are discussed, which include another implementation for range-limited transaction beside NFC. Either QR code or NFC will be chosen. QR Code has some faults tolerant that make it a good choice. QR code is resistant to distorted symbols and it can still be read when it is attached to a curved surface or by the reader being tilted. Also, it provides data restoration functionality which can correct four different error levels (Narayanan, 2012). These functions made QR code a good implementation for my range-limited transaction since the payer can show the QR code to the shop to make quick payment as QR code provides All-Direction (360 degrees) High-Speed Reading. Also the implementation is easy. It only require a user to use camera and monitor.

## Swift
For developing iOS application, native language Objective-C and Swift are being. Swift will be used as the  programming language for the application. Swift have many user and the choice of API from other developer is more. (Apple Inc., 2018). Also, fingerprint and face recognition API can also be used so that we can have a high security and high speed transaction without the need of self-developing. Non-native language are not considering in this project (e.g. React Native) because after reviewing, although it saves time to develop it again on the Android system, (Facebook Inc., 2018), it is easy to have performance issue (Eskola, 2018) if the developer is not familiar enough with React Native. So, I choose to use swift and only develop on 1 platform.

## Location Services and Wifi AP Access
To limit the transaction in short range, the application used the location services from the device. By comparing the location, payer and payee should not be too far. If they are too far, the system will look for the wifi connection of two device and compare they. If it is same, the transaction can be still process. This can solve the problem if the location is not accuracy inside building. To compare the access point, BSSID is used instead of SSID. Since BSSID is unique to every devices and SSID maybe the same if mesh is used.

## RSA Encryption
To ensure the data is not being modify by anyone, the system will sign the data with the code generator private key. And along with the data, the QR code will contain data, a sign and a public key. If the QR code is modified and scanned by another device, the system will reject the transaction.

![](https://file.shunnokw.com/Picture3.png)

## Firebase Authentication
For login system, I used the Firebase Authentication. It provide web UI to manage user information. Also, the implementation is easy, it provide easy API to create login and signup. It also provide method to monitor user session so user do not need to login every time.

![](https://file.shunnokw.com/Picture4.png)

## Database
The database used in this project is the Firebase database. The data will be store in JSON format.
Since it will be easy to implement in XCode and Swift. And it also provided web management. It will be a good choice for small scale, small amount of data application. The picture on the left is the real time database web monitor page and the follow tables are the schema of my database design. My database contain 2 table. One for record all transaction and one for record all user data.

![](https://file.shunnokw.com/Picture5.png)
![](https://file.shunnokw.com/Picture6.png)
![](https://file.shunnokw.com/Picture7.png)

## Server
An Firebase server has been deployed. It is a services provided by Google. It provide real time database which is free if the amount of data is small enough. HTTPS connection using TLS certificate are implemented. We can make sure that all connection connected to the server are protected by TLS so that to increase the security of the system.
Also, it is easy to manage as I do not host the server myself. Google will ensure security issues and make sure all iOS devices can use my services. It is also easy to use as it can direct import the library to your XCode project and use the API. 

## iOS Application
iOS is being chose as my initial implementation choices, below are the reasons:
1. Experience on developing iOS
1. Secured System 
  * All application on App store will be verified before publish.
  * OS not open sources, Apple will keep on update the security.
1. Easy to test (limited type devices, easy to manage UI and UX)
1. Biometric authentication API provided
1. Platform with more developer, more API and library can found

The user interface will design inside XCode storyboard. Also, all coding be will done on XCode.

Biometric authentication is used as an alternative of password. The API from Swift will be used to enable Touch ID or Face ID of iPhone or iPad. The API will return whether the identification succeed or not. If succeed, the user can process the payment. If not, user can either enter their password or cancel the transaction.

## Use Case Diagram
![](https://file.shunnokw.com/Picture8.png)

Above is the use case diagram of my project. We can see that what and how class “payer” can access and what “payee” can access.