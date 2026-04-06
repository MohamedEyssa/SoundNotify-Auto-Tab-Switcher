# Privacy Policy for SoundNotify

**Last Updated:** April 2026

Your privacy is critically important. This Privacy Policy outlines how the SoundNotify - Auto Tab Switcher Chrome Extension handles data and permissions. 

## 1. Data Collection and Usage
SoundNotify is designed to respect your privacy. **The Extension does not collect, store, or transmit any personal data, telemetry, or browsing history to the developer or any third-party servers.** 

All processing happens strictly locally on your device.

* **Website URLs:** The Extension reads the URLs of your open tabs solely to match them against your custom tab-switching rules. This data is processed in real-time within your browser and is never tracked, logged remotely, or shared.
* **Activity Logs:** The Extension maintains a short, temporary activity log (e.g., "Switched to tab," "Blocked by DND") so you can see recent actions. This log is stored entirely locally on your machine and can be cleared by you at any time.

## 2. Data Storage
Your user preferences, domain rules, saved profiles, and settings are stored using Chrome's built-in `chrome.storage` API. 

* **Local & Session Storage:** Temporary data (like cooldown timers and activity logs) and permanent domain rules/profiles are kept strictly local to your device.
* **Sync Storage:** Lightweight user preferences (like your default cooldown and Do Not Disturb state) are synced using your Google Account's Chrome Sync feature. This allows basic settings to transfer between your own devices. The developer has zero access to this synced data.

## 3. Required Permissions
To function correctly, SoundNotify requests the following browser permissions, which are used solely for the core functionality of the extension:

* **`tabs` & `activeTab`:** To detect which background tabs are playing audio and read their domain to apply your rules.
* **`storage`:** To save your custom rules, schedules, profiles, and Do Not Disturb settings.
* **`notifications`:** To display native desktop alerts when a "Notify Only" rule or Focus Session is triggered.
* **`alarms`:** To run background timers for Do Not Disturb and Focus Sessions efficiently without draining system resources.

## 4. Third-Party Services
The Extension does not use any third-party analytics, tracking scripts, ads, or external APIs. 

## 5. Changes to This Policy
If the Extension's data practices change in future updates, this Privacy Policy will be updated accordingly.

## 6. Contact
* If you have any questions or concerns regarding this Privacy Policy
* Email: mohamedeyssa89@gmail.com
