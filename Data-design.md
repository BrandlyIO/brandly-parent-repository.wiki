# Entities Overview


![image](https://github.com/user-attachments/assets/81642574-b7f0-4e65-9c08-63d7ba1dec44)

---

## Entity Details

## 1. User
Description:
Stores information about platform administrators, company representatives, and participants.

Attributes:

ID (Mandatory): Unique identifier of the user (int).
Email (Mandatory): Email for login (varchar(320)).
Password (Mandatory): Encrypted password (varchar(100)).
Role (Mandatory): User role (Admin, Company Representative, Participant) (varchar(20)).
Name (Mandatory): User’s full name (varchar(20)).
Nickname (Optional): User’s nickname (varchar(20)).
Avatar (Optional): The user's profile picture (text).
Registration Date (Mandatory): Date and time of user registration (timestamp).
Company ID (Mandatory): The ID of the company to which the user belongs (int).

 ## 2. Company
Description:
Represents companies using the platform for events.
Attributes:

ID (Mandatory): Unique identifier of the company (int).
Name (Mandatory): Name of the company (varchar(50)).
Logo (Optional): Company logo (text).
Subscription Tier (Mandatory): Subscription level (e.g., Basic, Advanced) (enum).
Company Address (Mandatory): The physical address of the company (varchar(100)).
TIN (Optional): Tax identification number (varchar(20)).
Description (Optional): Description of the company (varchar(300)).
Relationships:

Has multiple Users.
Organizes multiple Events.

## 3. Event
Description:
Represents an event organized by a company to engage participants.

Attributes:

ID (Mandatory): Unique identifier of the event (int).
Name (Mandatory): Name of the event (varchar(20)).
Start Date and End Date (Mandatory): Timestamps indicating the duration of the event (timestamp).
Location (Optional): Event location (varchar(100)).
Event Type (Mandatory): The type or category of the event (varchar(30)).
QR Code (Mandatory): Code for accessing activities (text).
Company ID (Mandatory): The ID of the company organizing the event (int).
Relationships:

Organized by one Company.
Has multiple Engagements.

## 4. Engagement
Description:
Represents participant interactions (quizzes, games, polls).

Attributes:

ID (Mandatory): Unique identifier of the interaction (int).
User ID (Mandatory): The user who performed the interaction (int).
Event ID (Mandatory): The event with which the user interacted (int).
Description (Optional): Details of the interaction (varchar(255)).
Timestamp (Mandatory): Time of the interaction (timestamp).
Type (Mandatory): Type of interaction (e.g., Quiz, Poll, AR Activity) (enum).
Status (Optional): Status of the interaction (e.g., Completed, Pending) (enum).
Relationships:

Created for a specific Event.
Performed by one User.
