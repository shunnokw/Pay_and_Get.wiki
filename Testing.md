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