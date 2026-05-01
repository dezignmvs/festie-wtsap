# WhatsApp Judge Notifier Setup

This backend service allows you to send WhatsApp notifications to judges when schedules are updated.

## Prerequisites
1. **Node.js** installed on your system.
2. A **Firebase Service Account Key**:
   - Go to [Firebase Console](https://console.firebase.google.com/).
   - Select your project.
   - Click the gear icon (Project Settings) -> **Service Accounts**.
   - Click **Generate new private key**.
   - Save the downloaded file as `serviceAccountKey.json` inside this `/whatsapp` folder.

## Installation
1. Open a terminal in this folder (`/whatsapp`).
2. Run the following command to install dependencies:
   ```bash
   npm install
   ```

## Running the Server
1. Start the server:
   ```bash
   npm start
   ```
2. A **QR Code** will appear in the terminal.
3. Open WhatsApp on your phone -> Settings -> Linked Devices -> **Link a Device**.
4. Scan the QR Code in the terminal.
5. Once it says `WhatsApp Client is READY!`, the system is active.

## Integration with Schedules UI
- The `allSchedules.html` page is pre-configured to communicate with this server at `http://localhost:3500`.
- When you update a program's time or judges in the UI, it resets the alert status.
- Use the **"Send Judge Alerts"** button in the dashboard to trigger notifications.
