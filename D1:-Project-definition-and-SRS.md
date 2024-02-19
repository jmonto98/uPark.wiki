
**Universidad EAFIT**

**Ingeniería de Sistemas**

**Proyecto Integrador 1**



**Deliverable 1: Project definition and Software Requirements Specification**
1. # **Introduction**
   1. ## **Purpose**
Create a system that generates an added value to the parking service offered by the University.
1. ## **Scope**
It is a service for the university community who must wait in long lines to recharge their ID card or buy a ticket to leave the parking lot. It is called uPark, and it is a web page that will allow the payment of the parking lot or the online recharge of the institutional card, optimizing the time of the university community, in addition to generating savings in ticket printing costs which, in turn, impacts the environment.
## **1.3. Product Overview**
### **1.3.1. Product perspective (Pending)**


Pending.

### **1.3.2. Product functions**

- Enable users to log in to their accounts securely.
- Provide a user-friendly interface for recharging their institutional ID cards or to pay for parking online.
- Allow users to specify a custom amount to recharge.
- Integrate secure payment gateways for transactions.
- Notify users of successful transactions and provide relevant details.
- Provide insights to administrators for decision-making and optimization of services.
- Generate reports on usage patterns, revenue generated, and environmental impact (e.g., reduction in paper ticket usage).


### **1.3.3. User characteristics**

**University Students:**

- **Educational Level:** Varied, ranging from undergraduate to postgraduate students.
- **Experience:** Diverse levels of experience with technology, ranging from digital natives to those less comfortable with online platforms.
- **Technical Expertise:** Generally proficient with smartphones and computers but may require intuitive interfaces for ease of use.
- **Disabilities:** Some students may have disabilities affecting their ability to interact with digital platforms, such as visual impairments or motor disabilities. Accessibility features such as screen reader compatibility and keyboard navigation are important.

**University Staff (Faculty and Administration):**

- **Educational Level:** Typically higher, with many holding advanced degrees.
- **Experience: Varied,** ranging from tech-savvy individuals to those less comfortable with digital tools.
- **Technical Expertise:** Generally comfortable with technology but may require clear instructions and support for using new platforms.
- **Disabilities:** Some staff members may have disabilities similar to students, requiring accessibility features for ease of use.

**Visitors and Guests:**

- **Educational Level:** Varied, depending on the purpose of their visit (e.g., prospective students, guest lecturers).
- **Experience:** Experience with technology may vary widely, from frequent users to those with limited exposure.
- **Technical Expertise:** May not be familiar with university systems and processes, so the platform should be intuitive and easy to navigate.
- **Disabilities:** Like students and staff, visitors may have disabilities that need to be accommodated for accessibility.

**Parking Attendants and Administrators:**

- **Educational Level:** Varied, depending on their roles within the university.
- **Experience:** Experience with parking management systems may vary, but they will need to understand the uPark system for administration purposes.
- **Technical Expertise:** Need to be proficient in using the backend administrative interface of uPark for managing transactions and permits.
- **Disabilities:** While less likely to have disabilities that impact digital interaction, accessibility features should still be available for inclusivity.

### **1.3.4. Limitations**

**a) Regulatory Policies:**

- Compliance with data protection regulations to ensure the privacy and security of user data.
- Adherence to financial regulations governing online transactions and payment processing.

**b) Hardware Limitations:**

- Compatibility with existing hardware infrastructure at the university (e.g., servers, network equipment).
- Signal timing requirements for communication with parking lot equipment or ID card readers.

**c) Interfaces to Other Applications:**

- Integration with university databases or student information systems for user authentication and account management.
- Compatibility with existing accounting or financial management software for transaction tracking and reporting.

**d) Parallel Operation:**

- Ensuring the uPark system can operate concurrently with other university systems without causing conflicts or performance issues.

**e) Audit Functions:**

- Implementation of logging and auditing mechanisms to track the activities of administrator users each time they modify the application's master tables.

**f) Control Functions:**

- Implementing access control measures to restrict system access based on user roles and permissions (e.g., administrators, students, employees).

**g) Signal Handshake Protocols:**

- Not applicable.

**h) Quality Requirements:**

- Meeting reliability and availability standards to ensure the system is operational when needed by users.
- Ensuring scalability to accommodate potential increases in user demand over time.

**i) Criticality of the Application:**

- Integration with the payment gateway (PSE).

**j) Safety and Security Considerations:**

- Implementation of security measures to protect user data, prevent unauthorized access, and mitigate risks such as fraud or cyber attacks.
- Ensuring the safety of users during payment transactions and interactions with the system.

**k) Physical/Mental Considerations:**

- Considering ergonomics and usability principles to ensure the system is intuitive and easy to use for all users, regardless of their physical or mental capabilities.
## **1.4. Definitions\* (Pending)**

- Parking Logic
- PSE
- Sofsin
- uPark


# **2. References \* (Pending)**

# **3. Specific requirements**
## **3.1. External interfaces**

**Inputs:**

1. **User Credentials**

- **Purpose:** To authenticate users and grant access to uPark services.
- **Source:** Provided by users during login.
- **Valid Range:** N/A
- **Accuracy:** N/A
- **Units:** N/A
- **Timing:** At the beginning of a user session.
- **Relationships:** Related to user authentication and access control.
- **Screen Format:** Username and password fields.
- **Data Format:** Text strings.
- **Command formats:** ?
- **End Messages:** Error message for invalid credentials.

1. **Recharge Amount**

- **Purpose:** Specify the amount to recharge an ID card.
- **Source:** Entered by the user during the recharge process.
- **Valid Range:** 1000 Colombian pesos minimum
- **Accuracy:** Entire values only.
- **Units:** COP
- **Timing:** During ID card recharge.
- **Relationships:** Directly impacts the user's account balance.
- **Screen Format:** Input field for entering the recharge amount.
- **Data Format:** int.
- **Command formats:** ?
- **End Messages:** Confirmation message upon successful recharge and final balance.

1. **Pay parking**

- **Purpose:** To buy a ticket to exit the parking lot.
- **Source:** Chosen by the user.
- **Valid range:** Determined by system restrictions according to vehicle types and parameterized rates. 
- **Accuracy:** Integer values only.
- **Units:** COP.
- **Timing:** During ticket purchase.
- **Relationships**: N/A.
- **Screen Format:** Command buttons.
- **Command formats:** ?
- **Data format:** int.
- **Final messages:** Purchase confirmation message and QR image for checkout.


**Outputs:**

1. **ID Card Balance**

- **Purpose:** Display the current balance of the user's ID card.
- **Destination:** Displayed to the user after logging in or recharging the ID card.
- **Valid Range:** Positive decimal values.
- **Accuracy:** Entire values only.
- **Units:** COP.
- **Timing:** Upon request or after relevant transactions.
- **Relationships:** Directly affected by recharge transactions.
- **Screen Format:** Text displaying the current balance.
- **Data Format:** Int.
- **End Messages:** ¡Great! Your new balance is XXXXXX

1. **QR Code**

- **Purpose:** To provide the user with his exit ticket.
- **Destination**: Sent to the user's email or displayed on-screen after completing a transaction...
- **Valid range:** N/A.
- **Accuracy:** N/A.
- **Units:** N/A.
- **Timing:** After request to buy a ticket.
- **Relationships**: N/A.
- **Screen Format**: Image.
- **Data format:** QR Code
- **Command formats:** ?
- **End** messages: This is your exit ticket valid for today only. Keep it!

1. **Transaction Receipt**

- **Purpose:** Provide a record of the transaction details.
- **Destination:** Sent to the user's email or displayed on-screen after completing a transaction.
- **Valid Range:** N/A
- **Accuracy:** Entire values only.
- **Units:** COP
- **Timing:** Immediately after transaction completion.
- **Relationships:** Linked to specific user transactions.
- **Screen Format:** Formatted text with transaction details.
- **Data Format:** Text and possibly PDF or HTML format.
- **End Messages:** N/A
## **3.2. Functions**
**FR01**. IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO create a vehicle type (idVehicle, type, rate).

**FR02**. AFTER creating a vehicle, THE system SHOULD PROVIDE the system administrator WITH THE ABILITY TO view the summary of the existing vehicles. (type, rate).

**FR03**. IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO update rates.

**FR04**. IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO access ALL THE reports\*.

**FR05**. IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO reload the student/employee card.

**FR06**. IF the user enters the administrator credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO pay for parking and generate a barcode ticket.

**FR07**. IF the user enters the student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO reload the student/employee card.

**FR08**. IF the user enters the student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY TO pay for parking and generate a barcode ticket.

**FR09**. AFTER login as a visitor, THE system SHOULD provide the user WITH THE ABILITY TO pay for parking and generate a barcode ticket.

**FR10**. IF the user enters student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY to view the current student/employee card balance.

**FR11**. IF the user enters the student or employee credentials, THEN THE system SHOULD provide the user WITH THE ABILITY to view the History of transactions made by the user.

**FR12**. IF the user enters his administrator credentials, THEN THE system SHOULD PROVIDE THE USER WITH THE POSSIBILITY TO GENERATE, flat file of the transactions for the accounting system.


## **3.3. Usability requirements**
**UR01**. The user SHOULD be able to easily navigate the system to find the information they need and make payment quickly and efficiently.

**UR02**. The system SHOULD have clear and easy to understand instructions when making the payment.

**UR03**. The system SHOULD be compatible with mobile devices.

**UR04**. The system SHOULD be secure and protect users' personal and financial information.

**UR05**. The system SHOULD provide confirmation messages after the transaction is completed, regardless of whether it is successful or unsuccessful.

## **3.4. Performance requirements**

**PR01**. THE reporting system COULD PROVIDE the system administrator WITH THE ABILITY TO download the reports in .xlsx format.

**PR02**. BEFORE paying for parking and generating a barcode ticket, the system MUST inform you that the ticket is only valid for the current day.

**PR03**. THE system COULD send the image of the barcode to the user's e-mail address.

**PR04**. AFTER recharging the card, the system MUST show the current balance to the user.

**PR05**. THE system SHOULD BE ABLE TO GENERATE reports on usage patterns, revenue generated, and revenue generated.

**PR06**. The system SHOULD be able to notify the user when the balance is less than the minimum amount allowed to make the parking payment.

## **3.5. Logical database requirements**

The data entities are Person, Pay, Card and Vehicle and their relationship:

Person <1\* … 1.1> Pay

Person <1.1 … 1.1> Card

Pay <1.1 … 1\*> Vehicle

Some integrity Constraints:

**User profiles:** Unique username or email constraints to prevent duplicate accounts.

**Parking transactions:** During an Id Card recharging, validation of payment amounts (Between 1.000 and 200.000 COP)

**ID card balances:** Ensuring consistency between recharge transactions and updated balances.

**System settings:** Enforcing valid parameter values and preventing unauthorized changes.
## **3.6. Design constraints**

As a design constraint we have established minimum and maximum amounts to recharge the cards. In our case they would be values between 1.000 and 200.000 COP.

# **4. Video**

[Call with Proyecto Integrador 1-20240218_200346-Meeting Recording.mp4](https://eafit-my.sharepoint.com/:v:/g/personal/jmonto98_eafit_edu_co/Ealh57euP65Gl-FcebdQ7L0BVvEF5DWkBNYObxwgc__0Fg?e=D3efIR&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**5. Project management**

For more information, please visit our GitHub repository.

[uPark Project](https://github.com/jmonto98/uPark)


|Universidad EAFIT||Página 3 / 5|
| :- | :-: | -: |