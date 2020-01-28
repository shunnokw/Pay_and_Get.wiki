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
