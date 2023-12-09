Software Requirements Specification
for
Online Banking System
Prepared by
Israt Jahan Eva (348)
Simita Biswas (350)
Sayma Akter Rupa (352)
Mangsura Kabir Oni (356)
Shifati Rabbi (371)
Department of Computer Science and Engineering, Jahanginagar University
Software Quality Assurance
Supervised by
Prof. Md Mushfiq Anwar
8th December, 2023
i
Contents
Revision History 1
1 Introduction 2
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2 Document Conventions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2.1 Typography . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2.2 Priority notation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2.3 Section headings: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2.4 Note formatting: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.2.5 Standardized terms: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.2.6 Cross-referencing: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.3 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.4 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.5 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
1.5.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
1.5.2 Benefits . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
1.5.3 Objectives . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
1.5.4 Goals . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
1.6 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
2 Overall Description 6
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
2.1.1 User class: General User . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
2.1.2 User class: Administrator . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
2.1.3 User class: Loaner . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
2.1.4 User class: Jakat-giver . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
2.1.5 User class: Jakat-taker . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
2.2.1 General User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
2.2.2 Administrator Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
ii
2.2.3 Loaner Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
2.2.4 Jakat-giver Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
2.2.5 Jakat-taker Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.3.1 Hardware Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.3.2 Software Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.3.3 Network Infrastructure . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.3.4 Security Measures . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.4.1 Regulatory Compliance . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.4.2 Security and Privacy Concerns . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.4.3 Technological Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.4.4 Usability and Accessibility . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.4.5 Resource Limitations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
2.5.1 User Internet Connectivity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
2.5.2 Device Compatibility . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
2.5.3 Security Awareness . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
2.5.4 Regulatory Compliance . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
2.5.5 System Maintenance . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
2.5.6 User Training . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
2.5.7 Data Accuracy . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
3 System Features 12
3.1 Loan management . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
3.2 Currency Conversion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
3.3 Bank account management . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
3.4 Money transfer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
3.5 Bill payment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
3.6 Customers feedback and survey . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
3.7 Account services . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
3.8 Reporting and Analytics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
3.9 Jakat calculation and manage . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
3.10 Multi user access . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
4 Requirements 14
4.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
4.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
Chapter 0: Contents iii
4.2.1 Performance Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
4.2.2 Safety requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
4.2.3 Security requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
4.2.4 Software quality attributes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19
4.2.5 Business rules . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19
Appendices 20
A Glossary 21
1
Revision History
Revision Date Author(s) Description
1.0 25.09.2016 A.Sandu Chapter 1 - Introduction
2.0 10.12.2015 Explaining different sortings
3.0 05.01.2016 Kleine Änderungen
4.0 10.01.2016 Finale Version
2
Chapter 1
Introduction
1.1 Purpose
The purpose of the "Online Banking System" project is to establish a secure, efficient, and user-friendly platform for customers to conduct various banking transactions and manage their accounts online. This project
aims to streamline banking operations, enhance customer experience, and improve overall service delivery
by leveraging technology. The System Requirement Specification (SRS) will define the functional and nonfunctional requirements necessary for the successful development and implementation of the online banking
system. Key aspects include user authentication, account management, account management, money transfer,
loan management, currency conversion, account services, reporting and analysis, bill payment, customer feedback and survey. zakat calculation and manage, multi user access. The SRS serves as a blueprint, ensuring
that the final system aligns with business objectives, meets customer needs, and adheres to industry standards
and regulations.
1.2 Document Conventions
1.2.1 Typography
Bold text: Used for section headings and to emphasize important terms.
Italic text: Used for citations, document titles, and to highlight specific points.
Monospace text: Used for code snippets, file paths, and technical terms.
1.2.2 Priority notation
Requirements priorities are denoted using the following scale:
High Priority (P1): Essential for the core functionality of the system.
Medium Priority (P2): Important but not critical for the core functionality.
Low Priority (P3): Desirable but can be deferred without affecting the core functionality.
1.2.3 Section headings:
Section headings are formatted using Title Case for major sections (e.g., "Introduction") and Sentence case
for sub-sections (e.g., "1.1 Document Purpose").
Chapter 1: Introduction 3
1.2.4 Note formatting:
Note: Important notes or additional information are presented in a block quote format.
1.2.5 Standardized terms:
"Must": Indicates a mandatory requirement.
"Should": Indicates a recommended but not mandatory requirement.
"May": Indicates an optional feature or capability.
1.2.6 Cross-referencing:
Requirements are cross-referenced using unique identifiers for easy traceability.
1.3 Intended Audience
The intended audience for the "Online Banking System" project includes project managers, development
teams, business analysts, quality assurance professionals, security analysts, compliance officers, and system
administrators. Each stakeholder plays a crucial role in the successful development, implementation, and
maintenance of the online banking system.
1.4 Intended Use
The "Online Banking System" project aims to develop a secure and user-friendly platform for customers and
financial institutions to conduct various banking activities electronically. This system will revolutionize the
banking experience by offering anytime, anywhere access to account information and transactions, making it
more convenient and efficient for both customers and banks.
Here are the specific intended uses of the "Online Banking System":
For Customers:
• Account Management: View account balances, transaction history, statements, and manage multiple
accounts.
• Fund Transfers: Transfer funds between accounts, send money to other individuals or businesses, and
schedule recurring payments.
• Bill Payments: Pay bills online directly to various service providers.
• Investments: Buy and sell investments, manage investment portfolios, and track investment performance.
• Loans and Credit Cards: Apply for loans and credit cards, manage existing loans and credit card
accounts, and make payments.
• Customer Support: Access online support resources, contact customer service representatives, and
report issues.
For Financial Institutions:
• Reduced Operational Costs: Automate manual tasks, improve efficiency, and reduce reliance on physical
branches.
Chapter 1: Introduction 4
• Increased Customer Engagement: Offer 24/7 access to banking services, attract new customers, and
improve customer satisfaction.
• Enhanced Security: Implement robust security measures to protect customer data and prevent fraud.
• Personalization: Tailor offerings and services to individual customer needs and preferences.
• Data Analytics: Gain valuable insights into customer behavior and use data to improve product development and marketing strategies.
1.5 Product Scope
The Online Banking System is a comprehensive software solution designed to facilitate seamless and secure
financial transactions and account management for users through digital channels. The primary objectives
and goals of the system are aligned with enhancing customer experience, improving operational efficiency, and
advancing the overall strategic objectives of the financial institution.
1.5.1 Purpose
The Online Banking System aims to provide customers with convenient access to a range of banking services
through web and mobile platforms. This includes features such as fund transfers, bill payments, account
balance inquiries, transaction history reviews, and account management functionalities.
1.5.2 Benefits
• Convenience: Enable customers to perform banking activities anytime, anywhere, reducing the need
for physical branch visits.
• Efficiency: Streamline and automate various banking processes, reducing manual efforts and improving
operational efficiency.
• Customer Satisfaction: Enhance overall customer satisfaction by offering a user-friendly interface,
quick access to information, and prompt transaction processing.
• Security: Implement robust security measures to safeguard customer data and financial transactions,
building trust in online banking services.
1.5.3 Objectives
• User Engagement: Increase customer engagement by providing a feature-rich and intuitive interface
that encourages regular usage of online banking services.
• Transaction Accuracy: Ensure the accuracy and reliability of financial transactions to build customer
confidence in the online banking platform.
• Security Measures: Implement multi-layered security protocols to protect against cyber threats and
unauthorized access.
• Operational Efficiency: Improve internal processes by automating routine tasks, reducing paperwork,
and minimizing the risk of errors.
Chapter 1: Introduction 5
1.5.4 Goals
The development and deployment of the Online Banking System directly contribute to the achievement of the
following corporate goals:
• +textbfDigital Transformation: Embrace technology to transform traditional banking methods, aligning
with the industry’s shift towards digital solutions.
• Customer-Centric Approach: Prioritize customer needs and preferences by providing a user-friendly
and accessible platform for financial interactions.
• Operational Excellence: Enhance operational efficiency by leveraging technology to streamline processes and reduce manual intervention.
• Risk Management: Mitigate security risks associated with online transactions through the implementation of state-of-the-art security measures.
In summary, the Online Banking System plays a crucial role in helping the organization to fulfill its
commitment to providing modern, secure, and convenient financial services, ultimately contributing to
the growth and success of the institution in the digital age.
1.6 Risk Definition
6
Chapter 2
Overall Description
2.1 User Classes and Characteristics
In this section we can see and understand all over the system’s class in online banking system and our user
are specified by General User, Administrator, loaner, Jakat-giver and Jakat-taker.
In this section, we explore the various user classes that interact with the online banking system, each characterized by specific roles and functionalities.
2.1.1 User class: General User
The General User represents individuals who use the online banking system for standard banking activities.
They have access to features such as account balance inquiries, fund transfers, transaction history, and account
management.
2.1.2 User class: Administrator
The Administrator is responsible for managing and maintaining the overall functionality of the online banking
system. They have privileged access to system settings, user accounts, and can perform administrative tasks
such as user account creation, deletion, and system configuration.
2.1.3 User class: Loaner
The Loaner class includes users who apply for and manage loans through the online banking system. They
can submit loan applications, view loan status, and manage loan repayments.
2.1.4 User class: Jakat-giver
Jakat-givers are users who participate in charitable activities through the online banking system. They can
make donations, contribute to charitable funds, and track their charitable transactions.
2.1.5 User class: Jakat-taker
Jakat-takers are individuals or entities that receive charitable contributions through the online banking system.
They can access funds donated to them, view transaction details, and manage their charitable activities.
Chapter 2: Overall Description 7
2.2 User Needs
In this section, we outline the specific needs and requirements of each user class in the online banking system
based on their roles and functionalities.
2.2.1 General User Needs
General Users require a user-friendly interface that facilitates seamless navigation for standard banking activities. Key needs include:
• Access to account balance information.
• Ability to perform fund transfers between accounts.
• View transaction history for accurate record-keeping.
• Efficient account management functionalities.
2.2.2 Administrator Needs
Administrators have distinct needs related to system management and configuration. Their requirements are:
• Privileged access to system settings and configurations.
• User account management, including creation and deletion.
• Oversight of system-wide functionalities and security measures.
2.2.3 Loaner Needs
Users in the Loaner class necessitate features to manage their loan-related activities. Their needs include:
• Submission and tracking of loan applications.
• Real-time updates on loan status.
• Convenient management of loan repayments.
2.2.4 Jakat-giver Needs
Jakat-givers engage in charitable activities through the online banking system. Their needs encompass:
• Secure and user-friendly donation processes.
• Contribution to specific charitable funds.
• Tracking and reporting of charitable transactions.
2.2.5 Jakat-taker Needs
Jakat-takers, entities receiving charitable contributions, have specific needs, including:
• Access to funds donated to them securely.
• Visibility into transaction details for transparency.
• Tools to manage and report on received charitable contributions.
Chapter 2: Overall Description 8
2.3 Operating Environment
The operating environment of the online banking system encompasses the hardware, software, and network
infrastructure required to ensure optimal functionality and performance. Additionally, security measures are
implemented to safeguard user data and maintain the integrity of transactions.
2.3.1 Hardware Requirements
The online banking system is designed to operate on standard computing hardware, including but not limited
to:
• Desktop computers
• Laptops
• Tablets
• Smartphones
Users, including General Users, Administrators, Loaners, Jakat-givers, and Jakat-takers, can access the system
from various devices with internet connectivity.
2.3.2 Software Requirements
To interact with the online banking system, users should have access to standard web browsers, including:
• Google Chrome
• Mozilla Firefox
• Microsoft Edge
Administrators responsible for system management may require additional software tools for system configuration and monitoring.
2.3.3 Network Infrastructure
The online banking system relies on a stable and secure network connection to ensure seamless communication
between users and the system components. Users can access the system through:
• Wired internet connections
• Wi-Fi networks
• Mobile data networks
Security protocols, including encryption and secure sockets layer (SSL) certificates, are implemented to protect
data during transmission over the network.
Chapter 2: Overall Description 9
2.3.4 Security Measures
Ensuring the security of user data and transactions is a top priority for the online banking system. The
following security measures are implemented:
• Data encryption protocols to protect sensitive information.
• Secure user authentication methods, including multi-factor authentication.
• Regular security audits and updates to address potential vulnerabilities.
• Access controls to restrict unauthorized access to system components.
2.4 Constraints
While designing and implementing the online banking system, several constraints and limitations need to be
considered to ensure the system’s stability, security, and compliance with regulatory standards.
2.4.1 Regulatory Compliance
The online banking system must adhere to regulatory guidelines and standards set forth by relevant financial
and data protection authorities. Compliance with laws such as GDPR, PCI DSS, and other regional financial
regulations is imperative to ensure the security and privacy of user data.
2.4.2 Security and Privacy Concerns
Due to the sensitive nature of financial transactions and personal information involved, the online banking
system must prioritize security and privacy. Constraints related to this include:
• Implementation of robust encryption mechanisms to protect user data.
• Strict access controls to prevent unauthorized access to sensitive information.
• Compliance with industry standards for secure coding practices.
2.4.3 Technological Constraints
The online banking system may be subject to technological constraints that could impact its performance and
compatibility. Considerations include:
• Compatibility with various web browsers and operating systems.
• System scalability to accommodate a growing user base and increasing transaction volumes.
• Dependence on third-party services, APIs, and integrations.
2.4.4 Usability and Accessibility
Ensuring a positive user experience is crucial for the success of the online banking system. Constraints related
to usability and accessibility include:
• Design considerations for users with disabilities to ensure accessibility.
• Regular user testing and feedback mechanisms to address usability issues.
Chapter 2: Overall Description 10
2.4.5 Resource Limitations
The online banking system may face constraints related to available resources, including:
• Budget limitations for system development, maintenance, and upgrades.
• Availability of skilled personnel for system administration and support.
2.5 Assumptions
In the development and implementation of the online banking system, certain assumptions have been made to
streamline the planning and design process. These assumptions serve as foundational principles for decisionmaking and resource allocation.
2.5.1 User Internet Connectivity
It is assumed that users interacting with the online banking system have stable and reliable internet connectivity. The system’s performance and responsiveness are optimized for users with standard internet access
through various devices such as desktop computers, laptops, tablets, and smartphones.
2.5.2 Device Compatibility
The online banking system assumes compatibility with commonly used web browsers, including but not limited
to:
• Google Chrome
• Mozilla Firefox
• Microsoft Edge
• Safari
Users are expected to access the system using up-to-date browser versions to ensure optimal functionality.
2.5.3 Security Awareness
Users are assumed to have a basic level of security awareness and understanding of safe online practices. This
includes safeguarding login credentials, recognizing phishing attempts, and adhering to recommended security
guidelines.
2.5.4 Regulatory Compliance
It is assumed that the online banking system will be deployed and operated in compliance with relevant
financial regulations, data protection laws, and industry standards. Regular updates and adjustments will be
made to ensure ongoing compliance with evolving regulatory requirements.
2.5.5 System Maintenance
Assumptions are made regarding regular system maintenance, updates, and patches. It is expected that routine
maintenance activities will be carried out during predefined maintenance windows to minimize disruptions to
users.
Chapter 2: Overall Description 11
2.5.6 User Training
Users are assumed to receive adequate training and support to effectively use the online banking system.
Training materials, tutorials, and customer support channels will be available to assist users in navigating the
system’s features and functionalities.
2.5.7 Data Accuracy
Assumptions are made regarding the accuracy of data entered by users into the online banking system. Users
are responsible for providing accurate and up-to-date information during transactions, account management,
and other system interactions.
Subsequent sections will detail specific features, implementation details, and testing strategies to ensure that
the online banking system aligns with these assumptions and meets user expectations.
12
Chapter 3
System Features
In this part, we understand the features for “Online Banking System”.
3.1 Loan management
The loan management feature is critical component of online banking system, that provide users with the
ability to apply for and manage loans seamlessly. User can initiate loan applications, track the status of their
requests, and access detailed information about their existing loans.
3.2 Currency Conversion
The Currency Conversion feature empowers users with the ability to conduct transactions in multiple currencies
within the Online Banking System. Users can seamlessly convert funds from one currency to another, leveraging
real-time exchange rates.
3.3 Bank account management
This section has many phases like :
• Users can view balances, transaction histories, and account details.
• Access to detailed transaction logs with filtering and search options.
• Download or view monthly/annual statements.
• Customizable alerts for transactions, low balances, etc.
3.4 Money transfer
• Internal Transfers: Transfer funds between the user’s own accounts.
• External Transfers: Send money to other accounts within the same bank or to accounts in other banks.
• Scheduled Transfers: Set up recurring transfers for bills or savings.
Chapter 3: System Features 13
3.5 Bill payment
• Online Bill Payment: Pay utility bills, credit card bills, loans, etc., directly from the online banking
platform.
• Scheduled Payments: Set up automatic bill payments on specific dates.
3.6 Customers feedback and survey
The Customer Feedback and Survey feature enriches the Online Banking System by fostering a direct line of
communication between users and the platform. Users are encouraged to share their experiences, suggestions,
and concerns through feedback forms and surveys.
3.7 Account services
• Credit Card Management: View credit card details, statements, and make credit card payments.
• Loan Applications: Apply for loans or view loan details.
• Investment Services: Access to investment portfolios, market updates, and investment account management.
3.8 Reporting and Analytics
• Spending Analysis: Tools to categorize and analyze spending patterns.
• Financial Planning: Budgeting tools, savings goals, and financial calculators.
3.9 Jakat calculation and manage
The Zakat Calculation and Management feature in the Online Banking System cater to users adhering to
Islamic financial principles. This functionality automates the calculation of Zakat, the mandatory charitable
contribution, based on eligible assets and income. Users can conveniently view their Zakat obligations, track
historical payments, and receive timely reminders for fulfilling this religious duty.
3.10 Multi user access
The Multi-User Access feature enhances the collaborative and shared functionality of the Online Banking
System by allowing multiple users to access a single account or set of accounts. This capability is particularly
valuable for joint account holders, businesses, and families. Each user is granted specific permissions and roles,
enabling secure and controlled access to financial information.
14
Chapter 4
Requirements
4.1 Functional Requirements
User Story for Currency Conversion:
As a customer, I want to convert an amount from one currency to another, so I can understand
its value in my local currency.
Success:
• The system displays the converted amount accurately.
• Updates the conversion rate automatically.
• The user receives accurate and complete information in the notifications.
Failure:
• The system displays an error message if the requested currency is not supported.
• The system displays an error message if the user enters a negative amount.
• The user receives inaccurate or incomplete information in the notifications.
User Story for Loan Management:
As a customer, I want to apply for a loan online, so I can easily and conveniently access financing
options without visiting branch.
Success:
• The system provides a user-friendly online loan application form.
• The user can choose from different loan types and compare interest rates and terms.
• The system allows uploading required documents securely.
• User receives a confirmation of application.
Chapter 4: Requirements 15
Failure:
• The online application process is complex.
• The user cannot find the loan type they are looking for.
• The page can’t load
• No internet connection.
User Story for Bank Account Management:
As a bank account holder, I want to check my account balance, So that I can monitor my financial transactions and account status.
Success:
• You can be able to check your account balance.
• You can be able to monitor your financial transactions and account status.
• You can also be able to view and download your monthly/annual statements.
Failure:
• Showing the message-“No account found”.
• No internet connection.
• The page can’t load.
User Story for Money Transfer:
As a busy professional, I want to be able to transfer money swiftly and securely through the
online banking system, So that I can manage my financial transactions efficiently.
Success:
• You can be able to transfer money between your own accounts.
• You can also be able to transfer money to other accounts within the same bank or to accounts in other
banks.
Failure:
• Insufficient amount of money in your account.
• Showing the message-“The recipient’s account number is invalid.”.
• Please connect to the internet.
Chapter 4: Requirements 16
User Story for Bill Payment:
As a bank account holder, I want to pay my bills online so that I can efficiently manage my
financial transactions.
Success:
• You can conveniently pay your bills online.
• You can efficiently manage your financial transactions.
• You receive a confirmation of successful bill payment.
Failure:
• Showing the message - "Payment unsuccessful, please try again."
• Insufficient funds in the account.
• Biller information is incorrect or inaccessible.
User Story for Customer Feedback and Survey:
As a customer, I want to provide feedback and participate in surveys, so that I can share my
opinions and help improve the services.
Success:
• You can easily provide feedback on the services.
• You have the option to participate in surveys to express your opinions.
• Your feedback is acknowledged, and improvements are made based on customer input.
Failure:
• Technical issues preventing submission of feedback.
• Survey completion is interrupted due to system errors.
• Lack of acknowledgment or response to submitted feedback.
User Story for Account Services:
As a banking customer, I want to add money in my savings and checking accounts effortlessly
through the online banking system.
Success:
• You can be able to add money in your accounts.
• You can be able to checking your accounts effortlessly.
Failure:
• Showing the message-"No account found".
• No internet connection.
• The page can’t load.
Chapter 4: Requirements 17
User Story for Reporting and Analytics:
As a user, I want to analyze my spending patterns using the Reporting and Analytics features
of the online banking system.
Success:
• The User can access the "Spending Analysis" section and choose a specific time period for the report.
• The system generates a visually appealing chart depicting spending categories and their respective proportions.
• The user can drill down into specific categories for more detailed information.
Failure:
• The If there is insufficient data for the selected time period, the system should display a message indicating a lack of data and suggest adjusting the time range.
• In case of a technical issue, the system should display an error message and provide guidance on what
steps the user can take or whom to contact for support.
User Story for Zakat Calculation and Management:
As a Muslim user of the online banking system, I want to calculate and manage my Zakat easily
and conveniently within the platform, So that I can fulfill my religious obligation accurately and
efficiently.
Success:
• Users can successfully calculate their Zakat using the provided information.
• The Zakat calculation is accurate and complies with Islamic Sharia principles.
• Users can easily review and understand the Zakat calculation details.
• Users can save their Zakat calculations and access them later.
• Users can schedule and pay Zakat directly through the platform.
• Users can track their Zakat donations and history.
Failure:
• Faces technical difficulties during Zakat calculation.
• The Zakat calculation is inaccurate due to errors in the system or user input.
• Users are unable to save their Zakat calculations or access them later.
• Scheduled Zakat payments fail to process properly.
Chapter 4: Requirements 18
User Story for Multi-user Access:
As a primary account holder of the online banking system, I want to enable collaborative
financial management by providing multiple users with access to the account. This includes
the ability for users to collaborate on transactions, view shared financial data, and maintain
individual profiles within the shared account.
Success:
• The primary account holder can be able to register multiple users, each with a distinct profile containing
personal information.
• Users with access to the shared account can be able to initiate and collaborate on transactions.
• Users can be able to customize their profile settings, including display names and notification preferences.
Failure:
• Users can be unable to log in due to authentication failures.
• In case of a technical issue, the system should display an error message and provide guidance on what
steps the user can take or whom to contact for support.
4.2 Non Functional Requirements
4.2.1 Performance Requirements
• Perform a Fund Transfer within 10 seconds.
• Generate Monthly Account Statements within 20 seconds.
• Initiate Loan Approval Process within 30 seconds.
• Retrieve Account Balance within 5 seconds.
• Complete Bill Payment Transactions within 15 seconds.
• Process Currency Conversion within 10 seconds.
• Process Zakat Calculation within 10 seconds
• Generate Year-End Tax Statements within 25 seconds.
4.2.2 Safety requirements
• Databases may get crushed at any certain time due to virus or operating system failure. Therefore it is
required to take the database backup so that the database is not lost.
• Implement multi-factor authentication for user login and high-risk transactions to enhance the security
of user accounts .
• Enforce strong password policies, including minimum length, complexity requirements, and regular password updates to prevent unauthorized access due to weak or compromised passwords.
4.2.3 Security requirements
• Secure Access: Use strong passwords and multiple checks for user logins.
• Prevent Fraud: Monitor transactions closely and educate users about security.
• Data Protection: Encrypt sensitive information during transmission and storage.
Chapter 4: Requirements 19
4.2.4 Software quality attributes
• Security: The system will ensure the confidentiality, integrity, and availability of user data and transactions.
• performance:The system will provide responsive and efficient performance, especially during peak usage
times.
• Reliability: The system will be highly reliable, minimizing downtime and ensuring consistent availability.
• Usability: The interface will be user-friendly, ensuring easy navigation and accessibility.
• Accuracy: Ensure accurate processing of financial transactions and account balances.
• Scalability:The system should be able to handle an increasing number of users and transactions without
performance degradation.
4.2.5 Business rules
• User Registration:Individuals must provide accurate and verifiable information during the registration
process.
• Login Credentials: Users must create and safeguard unique login credentials (username and password).
• Account Information Update:Users are responsible for keeping their account information up-to-date.
• Account Balances: Users can check their account balances at any time.
• Transaction Authorization:Users must authorize financial transactions using secure methods.
• Funds Transfer Limits:Set transaction limits based on user profiles and account types.
• Security Alerts: Notify users of any suspicious account activities or security breaches.
• Bill Payment Authorization: Users can authorize the system to make bill payments on their behalf.
• Transaction Cancellation:Users can cancel certain transactions within a specified time frame.
• Customer Support: Provide customer support for account-related queries and issue resolution.
• Data Privacy: Safeguard user data and adhere to data protection laws and regulations.
• Accessibility: Ensure that the online banking system is accessible to users with disabilities.
Appendices
20
21
Appendix A
Glossary