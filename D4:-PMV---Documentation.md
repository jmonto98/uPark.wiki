# 1. Project requirements
| **Requirement  <br>identifier** | **Requirement** | **Developed (Yes / No)** |
| --- | --- | --- |
| **FR01.** | IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO create a vehicle type (idVehicle, type, rate). | Yes |
| **FR02.** | AFTER creating a vehicle, THE system SHOULD PROVIDE the system administrator WITH THE ABILITY TO view the summary of the existing vehicles. (type, rate). | Yes |
| **FR03.** | IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO update rates. | Yes |
| **FR04.** | IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO access ALL THE reports\*. | Yes |
| **FR05.** | IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO modify the balance of the student/employee card. | Yes |
| **FR06.** | THE system SHOULD provide the user WITH THE ABILITY TO pay for parking and generate a barcode ticket. | Yes |
| **~~FR07.~~** | IF the user enters the student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO reload the student/employee card. | No  |
| **~~FR08.~~** | IF the user enters the student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO pay for parking and generate a barcode ticket. | No  |
| **~~FR09.~~** | AFTER login as a visitor, THE system SHOULD provide the user WITH THE ABILITY TO pay for parking and generate a barcode ticket. | No  |
| **FR10.** | IF the user enters student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY to view the current student/employee card balance. | Yes |
| **FR11.** | IF the user enters the student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY to view the History of transactions made by the user. | Yes |
| **FR12.** | IF the user enters his administrator credentials, THEN THE system SHOULD PROVIDE THE USER WITH THE POSSIBILITY TO GENERATE, flat file of the transactions for the accounting system. | Yes |
| **FR13.** | IF the user chooses the option to recharge the card, THE system SHOULD ask for authentication. | Yes |
| **FR14.** | THE system COULD PROVIDE the user WITH THE ABILITY TO download the image of the barcode. | Yes |
| **FR15.** | IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO create a user (idPerson, firstName, lastName, phone, mail, dateOfBirth, personType, password). | Yes |
| **FR16.** | AS SOON AS a user is created THE SYSTEM SHOULD encrypt the password. | Yes |
| **FR17.** | THE system COULD PROVIDE the administrator WITH THE ABILITY TO assign a new card. | Yes |
| **FR18.** | THE system COULD PROVIDE the administrator WITH THE ABILITY TO move the balance to a new card. | Yes |

# 2. Infographic
![Infographic](https://github.com/jmonto98/uPark/blob/99b28d0d7f0fbc439b643e4799843369facc7dc5/uPark/media/Project/Infographic.png)

# 3. System design
## 3.1 Deployment View
![Deployment Diagram](https://app.genmymodel.com/api/projects/_TXbDgPnlEe6Ymv3tLTnf8Q/diagrams/_TXbDg_nlEe6Ymv3tLTnf8Q/svg)

## 3.2 Implementation View
![Component Diagram](https://app.genmymodel.com/api/projects/_b1nH0P93Ee6Ymv3tLTnf8Q/diagrams/_b1nH0_93Ee6Ymv3tLTnf8Q/svg)

## 3.3 Data Model
![Data Model](https://app.genmymodel.com/api/projects/_wZcucPnIEe6Ymv3tLTnf8Q/diagrams/_wZcucvnIEe6Ymv3tLTnf8Q/svg)
<br>

# 4. Usability analysis
| **Comment / Observation** | **Possible improvement action** | **Improvement implementation**<br><br>**(Yes / No)** |
| --- | --- | --- |
| When the application is opened from the cell phone, the page should fit the screen. | Improve the design of the page in general | No  |
| The selected font is not very legible | Change the selected font | No  |
| It should not be necessary to use authentication to recharge the card. | Implement reloading with the user or Id card. | No  |
| If the user has a problem, what do you do? | Implement a means of contacting application support via WhatsApp. | No  |
| The indicators on the main screen are not clear. | Record a summary of what the indicators on the initial screen refer to. | No  |

# 5. Future work
* Improve the design of the page in general.
* Change the selected font.
* Implement reloading with the user or ID card.
* Implement a means of contacting application support via WhatsApp.
* Record a summary of what the indicators on the initial screen refer to.
* Implement flay pass technology.

# 6. Video

* [Video](https://eafit-my.sharepoint.com/personal/oquicen2_eafit_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Foquicen2%5Feafit%5Fedu%5Fco%2FDocuments%2FPower%20Platfom%2FPowerApps%2FCurso%20de%20power%20apps%2FGrabacionesPower%20apps%2FLlamada%20con%20Proyecto%20Integrador%201%2D20240519%5F145409%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E8ff5dc2f%2D0f74%2D42aa%2D9a32%2D7e9045c6313b)

* [Users' Perceptions ](https://eafit-my.sharepoint.com/personal/oquicen2_eafit_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Foquicen2%5Feafit%5Fedu%5Fco%2FDocuments%2FArchivos%20de%20chat%20de%20Microsoft%20Teams%2FVideo%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E1879e472%2D8be5%2D43e5%2Dbf2e%2D0d77ea805d4c&ga=1)

# 7. Retrospective
**What should we continue to do (best practices)?**
> _Think critically and put forward ideas, no matter how "crazy" they may be, to improve the system._

**What should we start doing (process improvements)?** 
> _Perform more tests on the implemented modules._

**What should we stop doing (process problems and bottlenecks)?**
> _Finish performing the assigned tasks and then start the others, sometimes it happened that we did not finish the tasks, and we were starting to do others._
