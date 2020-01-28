Testing will be done when all coding of the application is finished. In the following, I will talk about the procedures and the setup of the test. Also, test cases will be included here.

## Testing Procedures
In this project, the testing stage will perform after all coding finished. And the testing will follow all test cases design before. Approximately, the system will be tested 3 times. After each test, a debug stage will be conducted to fix all the problem found on the test. There may be chance that test is performed more than 3 times. But it will still follow the testing->debugging procedure.

## Experiment Setup
The application will be test on both real devices and virtual machine. Due to limited budget of the project, for real devices, only iPhone SE and iPad Pro 11” will be used to test. Other supported devices will be tested in XCode virtual machine. The iOS version will be 12.1. For network environment, test will be performed in 2 case: same network and different network. CityU Wi-Fi and Smartone data plan will be used and serval payment will be processed.


## Test Result
Every test succeed at the last test. Detail result are in the test case below. 

### Test Case Design

| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 002 | **Test Designed date:** Feb-2018 |
| **Test Priority (Low/Medium/High):** High |
| **Module Name:** QR code | **Test Execution date:** Apr-2019 |
| **Test Title:** QR code reading |
| **Description:** Get the information (user id, payment detail, location, time) from generated QR code |
| **Pre-condition:** already login to system, mobile devices camera usage right |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Click pay button on main page | Apr-2019 | Camera will on and ready to scan | Same as expected | Pass |   |
| 2 | Scan the QR code generated | Apr-2019 | QR code detected with green frame | Same as expected | Pass |   |
| 3 | Click pay to process the payment | Apr-2019 | Payment detail will be shown. | Same as expected | Pass |   |
| 4 | Click pay again and enter passcode | Apr-2019 | Payment finished | Same as expected | Pass |   |

| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 001 | **Test Designed date:** Feb-2019 |
| **Test Priority (Low/Medium/High):** High |
| **Module Name:** QR code | **Test Execution date:** Apr-2019 |
| **Test Title:** QR code generation |
| **Description:** Generated a usable QR code |
| **Pre-condition:** already login to system |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Click the request icon in main page | Apr-2019 | Page &quot;required money&quot; shown | Same as expected | Pass |   |
| 2 | Fill in the required amount | Apr-2019 | System will save the data for further process | Same as expected | Pass |   |
| 3 | Click &quot;Request&quot; button | Apr-2019 | QR code will be generate | Same as expected | Pass |   |

 Test CaseDesign



| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 001 | **Test Designed date:** Feb-2019 |
| **Test Priority (Low/Medium/High):** High |
| **Module Name:** QR code | **Test Execution date:** Apr-2019 |
| **Test Title:** QR code generation |
| **Description:** Generated a usable QR code |
| **Pre-condition:** already login to system |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Click the request icon in main page | Apr-2019 | Page &quot;required money&quot; shown | Same as expected | Pass |   |
| 2 | Fill in the required amount | Apr-2019 | System will save the data for further process | Same as expected | Pass |   |
| 3 | Click &quot;Request&quot; button | Apr-2019 | QR code will be generate | Same as expected | Pass |   |

 Test CaseDesign


 Test CaseDesign



| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 003 | **Test Designed date:** Feb-2019 |
| **Test Priority (Low/Medium/High):** High |
| **Module Name:** Location Service | **Test Execution date:** Apr-2019 |
| **Test Title:** Block payment if location services turned off |
| **Description:** The app requires location services turned on. If they do not turn on location services, the payment should be blocked. |
| **Pre-condition:** Already login, location services turned off. Location services usage right granted. |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Click pay button on main page | Apr-2019 | Camera will on and ready to scan | Same as expected | Pass |   |
| 2 | Scan the QR code generated | Apr-2019 | QR code detected with green frame | Same as expected | Pass |   |
| 3 | Click pay to process the payment | Apr-2019 | Payment detail will be shown. | Same as expected | Pass |   |
| 4 | Click pay | Apr-2019 | A &quot;Location services required&quot; alert shown and stop the payment | Same as expected | Pass |   |

| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 004 | **Test Designed date:** Feb-2018 |
| **Test Priority (Low/Medium/High):** High |
| **Module Name:** Location Service | **Test Execution date:** Apr-2019 |
| **Test Title:** Process payment out of range |
| **Description:** The app requires location of payer and payee are nearby. The payment should be blocked if they are too far to each other. |
| **Pre-condition:** Location services turned on on both payer and payee&#39;s devices. Two devices are out of process range (10m radius) |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Click &quot;Scan to Pay&quot; on main page | Apr-2019 | Camera turned on to scan | Same as expected | Pass |   |
| 2 | Scan a QR code generated by an out of range device | Apr-2019 | A &quot;Location Error&quot; alert shown and stop the payment | Same as expected | Pass |   |

| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 005 | **Test Designed date:** Feb-2018 |
| **Test Priority (Low/Medium/High):** High |
| **Module Name:** QR Code | **Test Execution date:** Apr-2019 |
| **Test Title:** Scan a QR code generated larger than 60 seconds ago |
| **Description:** Payment should not be process if the QR code is generated a long time ago (60 sec) |
| **Pre-condition:** Already login. Location services on. |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Generate a QR code | Apr-2019 | A QR code is generated | Same as expected | Pass |   |
| 2 | After 60 seconds, scan the QR code on another devices | Apr-2019 | Payment Fail.Time limit error. | Same as expected | Pass |   |

| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 006 | **Test Designed date:** Feb-2018 |
| **Test Priority (Low/Medium/High):** High |
| **Module Name:** Login System | **Test Execution date:** Apr-2019 |
| **Test Title:** Login an account |
| **Description:** Login to a registered account |
| **Pre-condition:** Already have an account. |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Enter account name | Apr-2019 | Account shown | Same as expected | Pass |   |
| 2 | Enter password | Apr-2019 | Password shown | Same as expected | Pass |   |
| 3 | Login | Apr-2019 | Login Success | Same as expected | Pass |   |


| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 007 | **Test Designed date:** Feb-2018 |
| **Test Priority (Low/Medium/High):** |
| **Module Name:** Register System | **Test Execution date:** Apr-2019 |
| **Test Title:** Register an account |
| **Description:** Register an account in the system/server |
| **Pre-condition:** N/A |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Click sign up on login page | Apr-2019 | Require user to fill in information | Same as expected | Pass |   |
| 2 | Fill in required information | Apr-2019 | / | Same as expected | Pass |   |
| 3 | Register | Apr-2019 | Registration success | Same as expected | Pass |   |

| **Project Name:** Peer-to-peer mobile payment system |
| --- |
| **Test Case ID:** 008 | **Test Designed date:** Feb-2018 |
| **Test Priority (Low/Medium/High):** |
| **Module Name:** Biometric Authentication | **Test Execution date:** Apr-2019 |
| **Test Title:** Process payment with Face ID and Touch ID |
| **Description:** User biometric authentication to process the payment |
| **Pre-condition:** Login to system |
| **Step** | **Test Steps** | **Test Date** | **Expected**** Result **|** Actual ****Result** | **Status**** (Pass/Fail) **|** Notes** |
| 1 | Scan QR code | Apr-2019 | Payment detail shown | Same as expected | Pass |   |
| 2 | Confirm payment detail | Apr-2019 | Require password or biometric authentication | Same as expected | Pass |   |
| 3 | Authorize through biometric method | Apr-2019 | Payment success | Same as expected | Pass |   |