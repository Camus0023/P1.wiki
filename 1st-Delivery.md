# 1. Introduction
## 1.1 Purpose
The purpose of the proposed software is to enhance the management and control of receptions and security services in residential complexes. This system is designed to provide an efficient and secure platform for communication between residents and reception staff (gatekeepers). The software is being developed to:

1. Optimize the process of notification and authorization of visits and deliveries: Allow residents to notify the reception in advance about visits, package deliveries, or home services, reducing the need for phone calls and improving security by knowing in advance who is going to enter.

2. Improve security and access control: By integrating features such as QR code generation for frequent visitors and digital logging of entries and exits, the aim is to enhance security in the residential complex and maintain a detailed record of all access-related activities.

3. Facilitate internal communication: Create a direct communication channel between administrators and residents to share news, updates, and important notifications, thereby promoting greater cohesion and transparency within the community.

4. Efficiently manage common areas: Provide a tool for reserving common areas, which facilitates the organization of these spaces and ensures their equitable and orderly use.

The software is being developed to address these specific needs, improving the quality of life for residents and optimizing the operations of reception staff in residential complexes.

## 1.2 Scope
### 1.2.1 Software Product(s) to be Produced:*
- *Residential Reception Management System (RRMS):* This web-based software application will serve as a comprehensive tool for managing the reception services in residential communities. It will include multiple modules such as user authentication and management, visitor and delivery notifications, internal communication, common area management, and access control.

### 1.2.2 What the Software Product(s) Will Do:*
- *User Authentication and Management:* The system will allow residents, porters, and administrators to create, edit, and manage their profiles securely. It will include registration, login, and profile management functionalities.
- *Visitor and Delivery Notifications:* Residents will be able to notify reception about expected visitors or deliveries, generate QR codes for frequent visitors, and receive notifications when a visitor or package arrives.
- *Internal Communication:* The system will facilitate communication between residents and reception staff, as well as allow administrators to broadcast important announcements and updates to the entire community.
- *Common Area Management:* Residents will have the ability to reserve common areas like gyms, pools, or event spaces through an integrated calendar, ensuring fair and organized use of these facilities.
- *Access Control:* The system will maintain a digital log of all entries and exits, including visitors and vehicles, enhancing security and accountability within the residential complex.

### 1.2.3 Application of the Software:*
- *Relevant Benefits:*
  - *Enhanced Security:* By digitizing the entry and exit process and integrating QR code access, the system will provide a higher level of security and control over who enters the residential area.
  - *Improved Communication:* The software will streamline communication between residents and the reception, reducing the need for phone calls and physical interaction, and ensuring that all parties are well-informed.
  - *Efficient Management of Common Areas:* The booking system for common areas will reduce conflicts and ensure that these spaces are used efficiently and equitably.
  - *User-Friendly Interface:* The software will be designed with a minimalistic and intuitive interface, making it accessible even to users with limited technological proficiency, such as some porters.

- *Objectives and Goals:*
  - *To reduce the time and effort required for managing visitor access and deliveries.*
  - *To provide a centralized platform for communication between residents, porters, and administrators.*
  - *To increase the overall security and safety within the residential community.*
  - *To offer a convenient tool for residents to manage their access to common areas.*

### 1.2.4 Consistency with Higher-Level Specifications:*
- The software design aligns with the broader system requirements to create a secure, efficient, and user-friendly platform for residential management. The goals and functionalities are consistent with higher-level objectives, such as improving operational efficiency, enhancing security measures, and fostering better community communication.

## 1.3. Product Overview


### 1.3.1 Product Perspective

The *Residential Reception Management System (RRMS)* is part of a larger residential management ecosystem designed to streamline and secure various operational aspects of residential communities. The RRMS specifically focuses on the reception management segment, facilitating communication and access control between residents and porters.

- *System Interfaces*: 
  - *Residential Management System (RMS)*: The RRMS interfaces with the broader RMS, integrating with modules that handle resident databases, security logs, and community announcements. The system will share data like user profiles, visitor logs, and common area reservations with the RMS.
  - *External Services*: The RRMS will also interface with external services such as QR code generation APIs and potential integrations with smart home systems or security cameras.

- *User Interfaces*:
  - The RRMS provides a web-based interface accessible via browsers on desktops, tablets, and smartphones. The interface is designed with a focus on simplicity and ease of use, catering to users with varying levels of technical proficiency, including residents, porters, and administrators.

- *Hardware Interfaces*:
  - The RRMS may interface with hardware such as barcode/QR code scanners at the reception to verify visitor access.
  - It can also integrate with security systems like access control panels, cameras, and possibly intercom systems for seamless operation.

- *Software Interfaces*:
  - The system will communicate with databases for storing user data, logs, and other relevant information.
  - APIs will be used for generating and reading QR codes, sending notifications, and potentially integrating with other software systems like property management software.

- *Communications Interfaces*:
  - The RRMS will utilize HTTPS for secure communication over the internet.
  - It may also integrate with email servers or SMS gateways to send notifications to users.

- *Memory*:
  - The RRMS will require memory allocation on the server-side to handle databases, user sessions, and other application processes. It will be optimized to run efficiently on typical residential management system servers.

- *Operations*:
  - The RRMS will operate 24/7, ensuring continuous access for residents and reception staff. It will support operations like user login, visitor notifications, and access logging, with regular backups to prevent data loss.

- *Site Adaptation Requirements*:
  - The software can be customized to fit the specific needs of different residential communities, such as custom user roles, branding, or integration with local security systems.

### 1.3.2 Product Functions

The *Residential Reception Management System (RRMS)* will provide the following key functions:

- *User Authentication and Management*: Secure login, registration, and management of user profiles (residents, porters, administrators).
- *Visitor and Delivery Notifications*: Residents can notify reception of expected visitors and deliveries, generate QR codes for frequent visitors, and receive notifications when visitors or packages arrive.
- *Access Control*: Digital logging of all visitor and vehicle entries/exits, along with QR code scanning capabilities for streamlined access.
- *Internal Communication*: Messaging system between residents and porters, and broadcasting of announcements by administrators.
- *Common Area Management*: A module for reserving common areas, with a calendar view of availability and booking confirmations.

### 1.3.3 User Characteristics

The intended users of the RRMS include:

- *Residents*: A diverse group with varying levels of technical expertise. Some residents may be elderly or not very familiar with technology, so the interface is designed to be intuitive and user-friendly.
- *Porters (Reception Staff)*: Generally have basic to moderate technical skills. The system will be simple enough for porters to use without extensive training, focusing on ease of access and clear navigation.
- *Administrators*: Likely to be more familiar with technology, capable of handling system configurations, user management, and generating reports. They may also require training for more advanced features.

### 1.3.4 Limitations

The following limitations may impact the development and deployment of the RRMS:

- *Regulatory Policies*: The system must comply with local data protection regulations, such as GDPR or equivalent, especially concerning the storage and processing of resident and visitor information.
- *Hardware Limitations*: The system may need to adapt to existing infrastructure within residential complexes, such as older access control systems or limited internet connectivity in some areas.
- *Interfaces to Other Applications*: Integration with other software applications, like property management or security systems, may be limited by compatibility or API availability.
- *Parallel Operation*: The RRMS will need to operate alongside existing systems, requiring careful planning to avoid disruptions during implementation.
- *Audit Functions*: The system must maintain detailed logs of all activities, such as user access and modifications, for security and auditing purposes.
- *Quality Requirements*: The RRMS is critical for the security and operational efficiency of residential communities, necessitating high reliability, security, and minimal downtime.
- *Safety and Security Considerations*: The system must be secure against unauthorized access and potential breaches, with encrypted communication and data storage.
- *Physical/Mental Considerations*: The interface should be accessible to users with disabilities, with considerations for screen readers, font sizes, and contrast for visually impaired users.

## 1.4 Definitions
### 1.4.1 Acronyms and Abbreviations

- *API*: Application Programming Interface - A set of functions and procedures that allow the creation of applications which access the features or data of an operating system, application, or other service.
- *CSS*: Cascading Style Sheets - A language used to describe the presentation of a document written in HTML or XML, including colors, layout, and fonts.
- *DBMS*: Database Management System - Software that uses a database to store, retrieve, update, and manage data.
- *GDPR*: General Data Protection Regulation - A regulation in EU law on data protection and privacy in the European Union and the European Economic Area.
- *HTML*: HyperText Markup Language - The standard language for documents designed to be displayed in a web browser.
- *HTTPS*: Hypertext Transfer Protocol Secure - An extension of HTTP used for secure communication over a computer network.
- *QR Code*: Quick Response Code - A type of matrix barcode that is used to store information such as URLs, text, or other data that can be scanned with a QR code reader.
- *RMS*: Residential Management System - A broader system designed to manage various operational aspects of residential communities, such as property management, security, and communication.
- *RRMS*: Residential Reception Management System - The specific module of the RMS focused on managing the reception desk activities in residential communities.
- *SRS*: Software Requirements Specification - A document that describes what the software will do and how it will be expected to perform.

### 1.4.2 Definitions

- *Access Control*: The selective restriction of access to a place or other resource. In the context of RRMS, it refers to managing who is allowed to enter or leave the residential community.
- *Authentication*: The process of verifying the identity of a user or device. In the RRMS, this involves confirming the identity of residents, porters, and administrators before granting them access to the system.
- *Common Area*: Shared spaces within a residential community, such as parks, gyms, or swimming pools. The RRMS includes a module for reserving these areas.
- *Interface*: A shared boundary across which information is passed. In the RRMS, this refers to the way the system interacts with other software, hardware, or users.
- *Notification*: A message or alert generated by the system to inform users of an event, such as a visitor's arrival or a package delivery.
- *Porter*: A person responsible for managing the reception desk in a residential community, handling tasks like visitor verification and package management.
- *Resident*: An individual living in a residential community who uses the RRMS to manage visitors, deliveries, and communication with the administration.
- *Security Log*: A record of security-related events, such as entries and exits of visitors, which is maintained by the RRMS for auditing and monitoring purposes.
- *User Profile*: A collection of information associated with a specific user, such as their name, contact details, and role (resident, porter, administrator) within the RRMS.

# 2. References

This section provides additional supporting information relevant to the Software Requirements Specification (SRS). The following references are intended to offer context, background, and additional details necessary for understanding the scope and design of the Residential Reception Management System (RRMS).

## 2.1 Sample Input/Output Formats

- *Visitor Notification Input*: Residents input visitor details such as name, expected arrival time, and purpose of visit. This information is then sent to the porter's interface for verification.
- *Visitor Verification Output*: The porter's interface displays a list of expected visitors along with QR codes for frequent visitors, allowing for quick scanning and verification.
- *Package Delivery Notification Input*: The porter inputs package details, such as recipient name, package ID, and delivery time, which are then sent as notifications to the corresponding resident.
- *Package Collection Output*: Residents receive a notification with details about the package, including collection instructions, which are displayed in their user interface.

## 2.2 Supporting and Background Information

- *User Surveys*: Surveys conducted with residents and porters highlighted the need for a centralized system to manage visitor notifications, package deliveries, and communication within residential communities. The feedback indicated a preference for a user-friendly interface with minimal technological complexity to accommodate all users, including those less familiar with digital tools.
- *Cost Analysis Studies*: A study comparing the implementation of traditional security methods (physical intercoms, manual logs) with the RRMS indicated a potential reduction in operating costs by automating visitor management and communication, while also improving security and efficiency.
- *Background Information*: The RRMS is being developed in response to the growing need for streamlined and secure management of reception activities in residential communities. With increased concerns about safety, privacy, and convenience, the RRMS aims to offer a modern solution that addresses these challenges.

## 2.3 Description of the Problem to be Solved

- *Problem Statement*: Residential communities face challenges in managing visitor entry, package deliveries, and internal communication. Traditional methods, such as intercoms and manual logs, are inefficient, prone to errors, and do not provide the level of security and convenience required in modern living environments. These challenges include:
  - Frequent interruptions to residents and porters due to manual visitor verification processes.
  - Difficulty in tracking and managing package deliveries.
  - Lack of a centralized communication platform for residents and administrators.
  
- *Proposed Solution*: The RRMS addresses these issues by providing a web-based application that automates visitor notifications, streamlines package management, and enhances internal communication within residential communities. The system offers user-friendly interfaces for both residents and porters, with features such as QR code generation, real-time notifications, and reservation of common areas, all aimed at improving security, efficiency, and convenience.

## 2.4 Special Packaging Instructions

- *Security Requirements*: The RRMS code and media must be packaged in a secure format to prevent unauthorized access or tampering during deployment. Encryption should be used for sensitive data, and access to the source code should be limited to authorized personnel only.
- *Export Requirements*: The RRMS may be subject to export regulations depending on the geographic location of deployment. Compliance with local and international data protection laws, such as GDPR, must be ensured.
- *Initial Loading Instructions*: The initial deployment of the RRMS should include a secure setup process, with all necessary dependencies, configurations, and documentation provided. Instructions for initializing the database, setting up user accounts, and configuring security settings must be clearly documented.
- *Additional Considerations*: Any third-party libraries or software dependencies used in the RRMS must be packaged with the appropriate licenses and documentation to ensure legal compliance and ease of installation.

# 3. Specific Requirements

This section describes the specific requirements for the Residential Reception Management System (RRMS). Each requirement is identified with a unique code and detailed based on the previously mentioned features. The requirements are divided into Functional Requirements (FR) and Non-Functional Requirements (NFR).

## Functional Requirements
FR01: User Management

- Description: The system must allow for user registration and authentication (gatekeepers, residents), profile creation and management, and the registration of inhabitants in each house.
- Rationale: It is essential to identify users and manage access to the system.
- Criteria: The system must validate user identities and provide password recovery functionality.
- Dependencies: Requires a secure database to store user credentials.
- Priority: High
- Verifiability: Test account creation and authentication for different user profiles.

FR02: Visit and Delivery Notifications

- Description: The system must allow residents to notify the reception about visits and deliveries, and generate QR codes for frequent visitors.
- Rationale: Facilitates the management of entries and exits in the community.
- Criteria: Notifications must appear on the gatekeeper’s control panel and allow the generation of unique QR codes.
- Dependencies: Requires integration with the gatekeeper's interface and a QR code generator.
- Priority: High
- Verifiability: Test the notification sending and QR code functionality.

FR03: Internal Communication

- Description: The system must allow the administration to send news and updates to all residents, as well as internal messaging between gatekeepers and residents.
- Rationale: Improves communication within the community.
- Criteria: Communications must be accessible to all users and allow for quick responses.
- Dependencies: Requires a messaging interface and a notification system.
- Priority: Medium
- Verifiability: Test the functionality of sending and receiving messages.

FR04: Access Logging and Control

- Description: The system must log the entries and exits of visitors and vehicles, and maintain a database of frequent visitors.
- Rationale: Ensures proper control of people entering the community.
- Criteria: The log must include details such as entry and exit times and allow for quick queries.
- Dependencies: Requires a robust database to store the records.
- Priority: High
- Verifiability: Test access logging and database query functionality.

FR05: Common Areas Management

- Description: The system must allow the reservation of common areas such as lounges, pools, and gyms, displaying a reservation calendar and availability.
- Rationale: Facilitates efficient management of shared spaces within the community.
- Criteria: Reservations must be updated in real-time and reflect correct availability.
- Dependencies: Requires a calendar and reservation module.
- Priority: Medium
- Verifiability: Test reservation functionality and calendar updates.

FR06: Home Delivery Announcements

- Description: The system must allow residents to announce incoming deliveries, notifying the reception about them.
- Rationale: Improves coordination in the reception of deliveries.
- Criteria: Delivery notifications must be clear and precise, including order details.
- Dependencies: Requires integration with the gatekeeper’s notification system.
- Priority: Medium
- Verifiability: Test the announcement of deliveries and receipt of notifications.

## Non-Functional Requirements

NFR01: Security

- Description: The system must ensure user authentication through encrypted passwords and two-factor authentication, as well as encryption of sensitive -data.
- Rationale: Protects sensitive information and ensures user security.
- Criteria: All sensitive data must be encrypted, and access must be controlled by roles.
- Dependencies: Requires encryption algorithms and a secure authentication system.
- Priority: High
- Verifiability: Conduct security audits and penetration tests.

NFR02: Usability

- Description: The user interface must be intuitive and easy to use for people of all ages, with a responsive design for mobile devices and tablets.
- Rationale: Ensures that all users, regardless of their skill level, can use the system effectively.
- Criteria: The interface must be tested with users from different demographic groups.
- Dependencies: Requires effective UI/UX design practices.
- Priority: High
- Verifiability: Conduct usability tests and gather user feedback.

NFR03: Performance

- Description: The system must handle multiple concurrent users without performance degradation, responding to user actions within 2 seconds.
- Rationale: Ensures a smooth and efficient user experience.
- Criteria: Performance must be tested under simulated load conditions.
- Dependencies: Requires backend process optimization and database query tuning.
- Priority: High
- Verifiability: Conduct performance tests with simulated load.

NFR04: Availability

- Description: The system must have high availability and uptime (minimum 99.9% uptime), with critical functionalities available in case of partial system failures.
- Rationale: Ensures the system is available when users need it.
- Criteria: Availability must be continuously monitored and logged.
- Dependencies: Requires a robust and redundant infrastructure.
- Priority: High
- Verifiability: Conduct failure recovery tests and continuous system monitoring.

NFR05: Scalability

- Description: The system must be capable of horizontal scaling to support an increasing number of users and transactions, with a modular design that facilitates the addition of new functionalities.
- Rationale: Allows the system to grow with demand without compromising performance.
- Criteria: Scalability must be tested under simulated growth conditions.
- Dependencies: Requires a flexible and scalable software architecture.
- Priority: Medium
- Verifiability: Conduct scalability tests and evaluate the modularity of the design.

NFR06: Maintainability

- Description: The system’s code must be well-documented to facilitate maintenance and future improvements, with monitoring and error logging for quick - detection and resolution of issues.
- Rationale: Facilitates long-term system management.
- Criteria: Documentation and error logs must be regularly reviewed.
- Dependencies: Requires effective documentation and monitoring tools.
- Priority: Medium
- Verifiability: Review documentation and conduct error detection tests.

NFR07: Compatibility

- Description: The system must be compatible with major mobile operating systems (iOS and Android) and allow integration with external services such as push notifications and third-party APIs for QR generation.
- Rationale: Ensures the system works on multiple platforms and can interact with other services.
- Criteria: Compatibility must be tested on different devices and operating systems.
- Dependencies: Requires multi-platform support and well-designed APIs.
- Priority: Medium
- Verifiability: Conduct compatibility tests on multiple devices and operating systems.

## 3.1 External Interfaces

Este apartado define todas las interfaces externas del sistema, especificando los detalles de cada entrada y salida del sistema. 

### 3.1.1 User Authentication Interface

- Name of item: User Authentication Interface
- Description of purpose: Permite a los usuarios registrarse e iniciar sesión en el sistema de gestión de recepción residencial (RRMS).
- Source of input: Los usuarios (porteros, residentes).
- Valid range, accuracy, and/or tolerance: 
  - Contraseñas: 8-20 caracteres, incluye letras y números.
  - Correos electrónicos: Deben ser válidos según los estándares de formato de email.
- Units of measure: N/A
- Timing: El sistema debe procesar la autenticación en menos de 2 segundos.
- Relationships to other inputs/outputs*: Relacionado con el perfil de usuario y el módulo de roles y permisos.
- Screen formats/organization: Pantalla de inicio de sesión con campos para el email y la contraseña, botón de "Iniciar sesión" y opción de "Recuperar contraseña".
- Window formats/organization: Formato centrado, accesible desde la pantalla principal.
- Data formats: 
  - Email: texto alfanumérico en formato de email.
  - Contraseña: texto alfanumérico, encriptado antes de almacenarse.
- Command formats: Botón de "Iniciar sesión" envía la solicitud de autenticación.
- Endmessages: 
  - Mensaje de éxito: "Inicio de sesión exitoso."
  - Mensaje de error: "Credenciales incorrectas, por favor intente nuevamente."

### 3.1.2 Notification Interface

- Name of item: Notification Interface
- Description of purpose: Permite enviar notificaciones de visitas, entregas y mensajes internos entre residentes y porteros.
- Source of input: Usuarios (residentes, porteros).
- Valid range, accuracy, and/or tolerance: Mensajes de texto limitados a 250 caracteres.
- Units of measure: N/A
- Timing: Las notificaciones deben enviarse y recibirse en menos de 1 segundo.
- Relationships to other inputs/outputs*: Relacionado con los módulos de visitas, entregas y mensajería interna.
- Screen formats/organization: Interfaz de notificación con campos para seleccionar el destinatario y el mensaje, junto con un botón para enviar.
- Window formats/organization: Pantalla de notificaciones accesible desde el menú principal.
- Data formats: 
  - Mensaje: texto alfanumérico.
  - Destinatario: ID del usuario destino.
- Command formats: Botón de "Enviar" para despachar la notificación.
- Endmessages: 
  - Mensaje de éxito: "Notificación enviada con éxito."
  - Mensaje de error: "Error al enviar la notificación, por favor intente nuevamente."

### 3.1.3 Access Control Interface

- Name of item: Access Control Interface
- Description of purpose*: Gestiona el registro y control de accesos de visitantes y vehículos.
- Source of input: Porteros, sistema de escaneo de códigos QR.
- Valid range, accuracy, and/or tolerance: 
  - Códigos QR: válidos durante 24 horas.
  - Registros de acceso: almacenados hasta por 30 días.
- Units of measure: N/A
- Timing: El registro debe realizarse en menos de 2 segundos.
- Relationships to other inputs/outputs: Interrelacionado con la base de datos de visitantes frecuentes y el módulo de notificación.
- Screen formats/organization: Pantalla de registro de accesos con campos para introducir los datos del visitante o escanear un código QR.
- Window formats/organization: Interfaz accesible desde el panel principal del portero.
- Data formats: 
  - Códigos QR: cadena de caracteres alfanuméricos.
  - Datos del visitante: nombre, identificación, vehículo.
- Command formats: Botón de "Registrar" para registrar la entrada o salida.
- Endmessages: 
  - Mensaje de éxito: "Acceso registrado con éxito."
  - Mensaje de error: "Error al registrar el acceso, por favor intente nuevamente."

### 3.1.4. Common Areas Reservation Interface

- Name of item: Common Areas Reservation Interface
- Description of purpose: Permite a los residentes reservar áreas comunes como salones, piscinas y gimnasios.
- Source of input: Residentes.
- Valid range, accuracy, and/or tolerance: 
  - Fechas de reserva: hasta 30 días en el futuro.
  - Duración máxima de la reserva: 4 horas.
- Units of measure: Horas, minutos.
- Timing: La reserva debe confirmarse en menos de 2 segundos.
- Relationships to other inputs/outputs: Relacionado con el calendario de reservas y notificaciones.
- Screen formats/organization: Pantalla de reservas con un calendario interactivo y opciones para seleccionar la fecha y hora de la reserva.
- Window formats/organization: Calendario de reservas accesible desde el menú principal del residente.
- Data formats: 
  - Fecha: formato de fecha (DD/MM/AAAA).
  - Hora: formato de 24 horas (HH:MM).
- Command formats: Botón de "Reservar" para confirmar la reserva.
- Endmessages: 
  - Mensaje de éxito: "Reserva realizada con éxito."
  - Mensaje de error: "Error al realizar la reserva, por favor intente nuevamente."

Este apartado define las interfaces externas necesarias para que el sistema cumpla con sus funciones de manera efectiva, asegurando una interacción clara y precisa con el usuario final y otros sistemas relacionados.

## 3.2. Functions

The following details the functional requirements for the residential reception management system (RRMS). These requirements define the fundamental actions that the software must perform to accept, process inputs, and generate outputs.

### User Management
1. FR01 - User Registration: The system will allow the registration of new users (gatekeepers, residents) by entering personal information and access credentials.
2. FR02 - User Authentication: The system will verify users' credentials during login and grant them access to their profiles if authentication is successful.
3. FR03 - Profile Management: Users will be able to update and manage their profile information, such as name, address, and phone number.
4. FR04 - Household Registration: Residents will be able to register other people living in their household, assigning specific roles and permissions.
Visit and Delivery Notification
5. FR05 - Visit Notification: Residents will be able to notify the gatekeeper in advance of an incoming visitor, specifying details such as the visitor's name, arrival time, and type of vehicle.
6. FR06 - Delivery Notification: Residents will be able to announce incoming deliveries, allowing the gatekeeper to receive information about the package and the estimated delivery time.
7. FR07 - QR Code Generation: The system will allow residents to generate QR codes for frequent visitors, which can be scanned by the gatekeeper to authorize access.
8. FR08 - QR Code Scanning: The gatekeeper will be able to scan the generated QR codes for frequent visitors and verify their validity before granting access.

### Internal Communication

9. FR09 - News Broadcasting: The administration will be able to send news and updates to all residents through the system, ensuring that information is distributed uniformly.
10. FR10 - Internal Messaging System: The system will include an internal messaging module that allows gatekeepers and residents to communicate directly within the application.

### Access Logging and Control

11. FR11 - Access Logging: The system will log all entries and exits of visitors and vehicles in the database, including the entry time, exit time, and the responsible person.
12. FR12 - Frequent Visitor Database: The system will maintain a database of frequent visitors, including their access permissions and personal details, to streamline the entry process.
13. FR13 - Vehicle Control: The system will allow the logging and control of vehicles entering and exiting the premises, associating them with visitors or residents.

### Common Areas Management

14. FR14 - Common Areas Reservation: Residents will be able to reserve common areas such as lounges, pools, and gyms through the system, selecting the date and time of use.
15. FR15 - Reservation Calendar View: The system will display an interactive calendar where residents can view the availability of common areas and existing reservations.
16. FR16 - Reservation Confirmation: The system will send a confirmation notification once a common area reservation has been successfully made.
Home Delivery Announcements
17. FR17 - Home Delivery Announcement: Residents will be able to announce the arrival of a home delivery by specifying order details, such as the provider's name and estimated arrival time.
18 FR18 - Notification to Gatekeeper about Home Deliveries: Once a home delivery has been announced, the gatekeeper will receive a notification with the order details to be prepared to receive it.

### Security and Control

19. FR19 - Role-Based Access Control: The system will implement role-based access control, where different users (gatekeepers, residents, administration) will have access to different modules and functionalities according to their role.
20. FR20 - Encryption of Sensitive Data: The system will encrypt sensitive data such as passwords and access logs to protect user privacy.
These functional requirements are essential to ensure that the system meets its objectives and offers a secure, efficient, and user-friendly experience.

## 3.3. Usability Requirements
The following outlines the usability requirements for the Residential Reception Management System (RRMS). These requirements focus on user effectiveness, efficiency, and satisfaction in specific usage contexts.

### UR01 - Intuitive Interface:

- Description: The user interface must be intuitive, allowing users to perform common tasks without the need for additional training or guidance.
- Measurement Criterion: At least 95% of users should be able to complete basic tasks, such as sending a visit notification or reserving a common area, without requiring external help.

### UR02 - Response Time:

- Description: User actions, such as sending notifications or reserving common areas, should be completed with visible feedback in less than 2 seconds.
- Measurement Criterion: The average response time of the system for most operations should not exceed 2 seconds in 99% of cases.

### UR03 - Responsive Design:

- Description: The system must be fully functional and easy to use on mobile devices, tablets, and desktop computers, adapting the interface to different screen sizes.
- Measurement Criterion: 100% of the main functions must be accessible and usable without issues on all supported devices (iOS, Android, modern web browsers).

### UR04 - Accessibility:

- Description: The application must comply with accessibility standards, ensuring that people with disabilities can use the system without difficulty.
- Measurement Criterion: The system must meet at least the AA level of WCAG 2.1 accessibility guidelines, facilitating its use for individuals with visual, auditory, or motor impairments.

### UR05 - User Satisfaction:

- Description: Users should feel satisfied with the overall experience of using the system, including ease of use, efficiency in task completion, and design aesthetics.
- Measurement Criterion: At least 90% of users should rate their experience with the system as satisfactory or very satisfactory in usability surveys conducted post-launch.

These usability requirements will ensure that the system is not only functional but also easy and enjoyable to use, which is crucial for the successful adoption of the application by gatekeepers and residents.

## 3.4. Performance Requirements
The performance requirements define how well the Residential Reception Management System (RRMS) functions under various conditions. These quantitative requirements are essential for ensuring the system operates efficiently and meets user expectations. The performance requirements address both static and dynamic aspects of the system’s operation, and are verifiable individually.

### Static Numerical Requirements
#### PR01 - Number of Supported Terminals:

- Description: The system must support multiple terminals, including those used by gatekeepers, residents, and administrative staff.
- Requirement: The system must support at least 100 terminals concurrently, ensuring seamless interaction across different devices without degradation in performance.

#### PR02 - Simultaneous User Support:

- Description: The system should be able to handle multiple users accessing it at the same time.
- Requirement: The system must support at least 500 simultaneous users without experiencing slowdowns or interruptions, ensuring that residents and staff can access the system during peak times.

#### PR03 - Data Handling Capacity:

- Description: The system must efficiently handle and store information related to user profiles, visitor logs, notifications, and common area reservations.
- Requirement: The system must be capable of processing and storing at least 1TB of data, including text, images, and transactional records, while maintaining performance.

### Dynamic Numerical Requirements
#### PR04 - Transaction Processing Time:

- Description: The system must process user transactions, such as booking common areas or logging visitor information, within an acceptable timeframe to ensure a smooth user experience.
- Requirement: The system must process and complete 95% of transactions, such as visitor registrations or QR code verifications, within 1 second during normal conditions and within 2 seconds during peak usage periods.

#### PR05 - Notification Delivery Time:

- Description: Notifications sent through the system, including visit announcements and internal messages, must be delivered promptly to ensure timely communication.
- Requirement: The system must deliver 99% of notifications within 1 second under normal conditions and within 2 seconds during peak usage periods.

These performance requirements are designed to ensure that the RRMS operates reliably and efficiently, meeting the needs of residents, gatekeepers, and administrative staff under a variety of conditions.

## 3.5. Logical Database Requirements

The following are the logical database requirements for the Residential Reception Management System (RRMS). These requirements ensure that the system efficiently manages, stores, and retrieves data necessary for its operation, while maintaining data integrity and security.

#### LDR01 - Types of Information Used by Various Functions
- Description: The database must store various types of information required by the system’s functions, including user profiles, visitor logs, notifications, and reservations.
- Requirement: The database must support different data types, such as text, dates, times, binary data (e.g., images), and encrypted strings for sensitive information like passwords.

#### LDR02 - Frequency of Use
- Description: The database will be frequently accessed for reading and writing data, particularly during peak usage times when residents and gatekeepers are actively using the system.
- Requirement: The database must handle at least 10,000 read/write operations per minute during peak times without performance degradation.

#### LDR03 - Accessing Capabilities
- Description: Different users (residents, gatekeepers, administrators) must have varying levels of access to the database depending on their roles.
- Requirement: The database must implement role-based access control (RBAC) to ensure that users can only access the data necessary for their roles. For example, gatekeepers can access visitor logs but not resident personal information.

#### LDR04 - Data Entities and Their Relationships
- Description: The database must organize data into logical entities with defined relationships to ensure data consistency and to support complex queries.
- Requirement: The database must include entities such as Users, Visitors, Notifications, Reservations, and Vehicles. These entities should have well-defined relationships, such as one-to-many (e.g., one user can have many reservations) and many-to-many (e.g., visitors can be linked to multiple visits).

#### LDR05 - Integrity Constraints
- Description: To maintain data integrity, the database must enforce constraints that prevent invalid or inconsistent data entries.
- Requirement: The database must enforce primary keys for each entity, foreign key constraints to maintain relationships between entities, unique constraints for fields like email addresses, and validation rules (e.g., valid date ranges for reservations).

#### LDR06 - Data Retention Requirements
- Description: The database must retain data for a specified period to comply with legal requirements and to ensure the system’s historical data is available when needed.
- Requirement: Visitor logs and access records must be retained for a minimum of 12 months, while personal data (e.g., resident profiles) should be retained for the duration of the resident's stay plus an additional 6 months. After these periods, data should be archived or securely deleted.

These logical database requirements ensure that the RRMS manages data effectively, supports the system’s functional needs, and maintains data integrity and security across all operations.

## 3.6. Design Constraints

Design constraints are limitations imposed on the design of the Residential Reception Management System (RRMS) due to external factors, standards, regulations, or project-specific requirements. These constraints must be adhered to during the development and implementation of the system.

### DC01 - Compliance with Data Protection Regulations
- Description: The system must comply with applicable data protection laws and regulations, such as the General Data Protection Regulation (GDPR) or local privacy laws.
- Constraint: All personal data (e.g., resident information, visitor logs) must be stored, processed, and transmitted in accordance with GDPR principles, including data minimization, purpose limitation, and ensuring the rights of individuals to access, rectify, and delete their data.

### DC02 - Use of Cloud-Based Solutions
- Description: Due to the project's scope and the need for scalability, the system must be deployed on a cloud-based infrastructure.
- Constraint: The system must be designed to run on a cloud platform such as AWS, Azure, or Google Cloud, leveraging cloud-native technologies like microservices, containerization (e.g., Docker), and serverless computing where applicable.

### DC03 - Web Accessibility
- Description: The system must be accessible from web browsers, supporting a wide range of devices and operating systems.
- Constraint: The design must ensure that the user interface is responsive and optimized for various screen sizes, ensuring full functionality on  web platforms (Chrome, Safari, Firefox).

### DC04 - Performance Under High Load Conditions
- Description: The system must perform efficiently under high-load conditions, particularly during peak usage times when many users are accessing the system simultaneously.
- Constraint: The system architecture must include load balancing, caching, and database optimization techniques to handle up to 1,000 concurrent users without performance degradation.

### DC05 - Legacy System Compatibility
- Description: The residential complexes may have existing legacy systems for managing visitor logs and resident information.
- Constraint: The design must include data migration tools and APIs to enable the smooth transfer of data from these legacy systems into the new RRMS without data loss or corruption.

These design constraints define the boundaries within which the RRMS must be developed, ensuring that the system meets regulatory requirements, integrates with existing infrastructure, and provides a scalable, accessible, and user-friendly solution for managing residential receptions.

## 4. Video
[link](https://eafit-my.sharepoint.com/:v:/r/personal/asjimenezm_eafit_edu_co/Documents/Escritorio/Sebastian/EAFIT/Semestre%206/P1/Mockups/Pitch_Entrega1.mkv?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vu4MX6)

## 5. Proyect Management

### In process