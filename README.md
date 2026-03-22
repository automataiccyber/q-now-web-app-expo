# Q-Now - Web App Dashboard

A comprehensive queue management system designed for healthcare and service-oriented environments. It helps administrators and staff manage patient flow, monitor real-time queues, and provide instant updates via Firestore-based push notifications.

## 📱 App Overview

Q-Now is a web-based administrative dashboard that provides a real-time interface for managing establishments and their respective service counters. It features a robust queue lifecycle management system—from patient check-in via RFID/PIN to service completion and multi-step "chain" queues. The app integrates with Firebase Firestore for real-time synchronization and supports hardware-based arrival verification via ESP32.

## ✨ Key Features

### 📊 Real-time Queue Management
- **Live Queue Monitoring**: Instant visibility into patient status (waiting, in service, completed).
- **Admit & Process**: Staff can admit the next patient, handle rejections, or move patients to the next counter in a chain.
- **Dynamic Updates**: Real-time synchronization across all admin and staff interfaces.

### 🔔 Firestore Notifications
- **Instant Alerts**: Patients receive real-time push notifications on their mobile devices for every queue status change.
- **Lifecycle Tracking**: Notifications for `awaiting_arrival`, `waiting`, `in_service`, `completed`, and `rejected`.
- **Custom Messaging**: Contextual messages and status updates sent directly to the patient's inbox.

### 🔐 Admin & Establishment Control
- **Establishment Management**: Comprehensive tools to add, edit, and manage healthcare facilities.
- **Counter Configuration**: Create and customize service counters within each establishment.
- **Access Control**: Secure login and management interface for authorized personnel.

### 🔌 Hardware & Patient Integration
- **RFID Arrival Verification**: Support for ESP32 hardware to verify patient credentials via RFID scans.
- **PIN Check-in**: Alternative check-in method for patients without RFID tags.
- **Credential Management**: Mapping of RFID UIDs to patient IDs for secure verification.

### 📈 Analytics & Insights
- **Performance Tracking**: Monitor queue efficiency and service times.
- **Data Visualization**: Real-time analytics dashboard for facility performance.

## 🛠️ Technical Stack

### Core Technologies
- **Language**: JavaScript (ES6+).
- **Frontend**: HTML5, CSS3.
- **Backend/Database**: Firebase Firestore & Realtime Database.
- **Hardware Integration**: ESP32 (RFID/PIN Check-in).

### Key Dependencies
- **Firebase SDK**: Authentication, Firestore, and Realtime Database.
- **Vercel**: Deployment and hosting.

### Architecture
- **Admin Portal**: Main management interface ([Q-Now.html](file:///c:/Users/Darren%20Fajutagana/Downloads/q-now-web-app-expo-main/q-now-web-app-expo-main/Q-Now.html)).
- **Staff Counter**: Queue processing interface ([Counter.html](file:///c:/Users/Darren%20Fajutagana/Downloads/q-now-web-app-expo-main/q-now-web-app-expo-main/Counter.html)).
- **Live Monitoring**: Real-time queue visibility ([Live_Queue.html](file:///c:/Users/Darren%20Fajutagana/Downloads/q-now-web-app-expo-main/q-now-web-app-expo-main/Live_Queue.html)).
- **Analytics View**: Performance dashboard ([Analytics.html](file:///c:/Users/Darren%20Fajutagana/Downloads/q-now-web-app-expo-main/q-now-web-app-expo-main/Analytics.html)).

## 📁 Project Structure

```
q-now-web-app-expo-main/
├── Q-Now.html          # Admin Dashboard Main Page
├── Counter.html        # Staff Counter Management
├── Live_Queue.html     # Real-time Queue Monitoring
├── Establishment.html  # Establishment Management
├── Analytics.html      # Analytics & Performance Dashboard
├── Login.html          # Authentication Page
├── Appointments.html   # Appointment Management
├── Search.html         # Patient & Record Search
├── Patient_Detail.html # Detailed Patient Information
└── vercel.json         # Vercel Deployment Configuration
```

## 🚀 Getting Started

### Prerequisites
- Modern Web Browser (Chrome/Firefox/Edge).
- Firebase Project with Firestore and Realtime Database enabled.
- ESP32 Development Board (Optional, for RFID/Hardware check-in).

### Installation

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd q-now-web-app-expo-main
   ```

2. **Set up Firebase**
   - Create a new Firebase project in the Console.
   - Enable Firestore and Realtime Database.
   - Configure the Web SDK in the HTML files.

3. **Deployment**
   - The project is configured for Vercel deployment.
   - Connect your repository to Vercel for automatic hosting.

### Configuration

#### Firebase Firestore Setup
Ensure the following collections are present in your Firestore:
- `patients`: Patient profiles and inboxes.
- `establishments`: Facility details.
- `counters`: Service counter configurations.
- `arrivals`: Real-time arrival records from hardware.

#### Hardware Integration
The ESP32 should be configured to write to the `arrivals/` node in the Realtime Database or Firestore, mapping RFID UIDs to patient IDs as defined in the `credentials/` node.

## 🔧 Features in Detail

### Queue Lifecycle Flow
1. **Request**: Patient submits a service request.
2. **Acceptance**: Staff accepts the request (`awaiting_arrival`).
3. **Arrival**: Patient scans RFID/PIN at the facility (`waiting`).
4. **Admission**: Staff admits the patient (`in_service`).
5. **Completion**: Service is finalized (`completed`) or moved to the next step.

### Real-time Sync
The application uses Firebase listeners to ensure that every change made by staff is instantly reflected in the patient's app and the live monitoring dashboard.

## 📱 Screenshots

<img width="1864" height="920" alt="image" src="https://github.com/user-attachments/assets/f8244fcd-7528-4f09-bc19-377980f412bc" />

<img width="1863" height="925" alt="image" src="https://github.com/user-attachments/assets/895992c9-d97c-4174-9a0f-2984e663286a" />

<img width="1865" height="922" alt="image" src="https://github.com/user-attachments/assets/53cac935-ccb2-4594-a8fc-343fd5391182" />

<img width="1863" height="922" alt="image" src="https://github.com/user-attachments/assets/c008fb75-bc61-4639-8473-376445735c55" />

<img width="1864" height="922" alt="image" src="https://github.com/user-attachments/assets/3179d2cf-4105-4c50-92f2-42ab1aecde43" />

<img width="1864" height="922" alt="image" src="https://github.com/user-attachments/assets/4ced8c58-1603-4e37-9bdd-c0e03a345c74" />

## 📄 License

This project is proprietary software. All rights reserved.

## 📞 Contact

For support or inquiries:
- **Email**: lieldarrenfajutagana@gmail.com
- **Developer**: Liel Darren Fajutagana

---

**Q-Now** - Your interactive solution for real-time queue management and service optimization.
