# Entities Overview


![image](https://github.com/user-attachments/assets/34afcfee-0610-4a07-9c4e-6ca998cc118c)

## Entities Overview
| Entity      | Description                                    |
|-------------|------------------------------------------------|
| **User**    | Information about platform users.             |
| **Company** | Organizations using the platform.             |
| **Event**   | Events organized by companies.                |
| **Engagement** | Interactions of users (quizzes, polls, Kahoot, etc.). |

---

## Entity Details

### 1.1 User

**Description:**  
Stores information about platform administrators, company representatives, and participants.

**Attributes:**
- **ID** (Mandatory): Unique identifier of the user.
- **Email** (Mandatory): Email for login.
- **Password** (Mandatory): Encrypted password.
- **Role** (Mandatory): User role (Admin, Company Representative, Participant).
- **Name** (Optional): User’s full name.
- **Nickname** (Optional): User’s nickname.
- **User Avatar** (Optional): The user's profile picture (avatar).
- **Date and Time of Registration** (Mandatory): Registration timestamp.
- **Company Field** (Optional): The company to which the user belongs.

---

### 1.2 Company

**Description:**  
Represents companies using the platform for events.

**Attributes:**
- **ID** (Mandatory): Unique identifier of the company.
- **Name** (Mandatory): Name of the company.
- **Logo** (Optional): Company logo.
- **Subscription Tier** (Mandatory): Subscription level (Basic, Advanced).
- **Address of the Company** (Mandatory): The physical address of the company.
- **NIP** (Optional): The company’s tax identification number.
- **Description** (Optional): Description of the company.

**Relationships:**
- Has multiple Users.
- Organizes multiple Events.

---

### 1.3 Event

**Description:**  
An event organized by a company to engage participants.

**Attributes:**
- **ID** (Mandatory): Unique identifier of the event.
- **Name** (Mandatory): Name of the event.
- **Date** (Mandatory): Includes the start and end date of the event.
- **Location** (Optional): Event location.
- **Type of Event** (Mandatory): The type or category of the event.
- **QR Code** (Mandatory): Code for accessing activities.
- **Company** (Mandatory): The company organizing the event.

**Relationships:**
- Organized by one Company.
- Has many Participants.

---

### 1.4 Engagement

**Description:**  
Participant interactions (quizzes, games, polls).

**Attributes:**
- **ID** (Mandatory): Unique identifier of the interaction.
- **Type** (Mandatory): Type of interaction (Quiz, Poll, AR Activity).
- **Timestamp** (Mandatory): Time of interaction.
- **User** (Mandatory): The user who performed the interaction.
- **Event** (Mandatory): The event with which the user interacted.

**Relationships:**
- Created for a specific Event.
- Used by one Participant.