# Terms and Conditions - NotyAlert

**Last updated**: December 13, 2026  
**Application**: NotyAlert (Android)  
**Developer**: Mario Lira (<mario.alberto.lira.zamora@gmail.com>)

---

### 1. Acceptance of Terms & Contract Formation
By downloading, installing, accessing, or using the **NotyAlert** mobile application, you represent that you are of legal age or possess legal capacity, and expressly and irrevocably agree to be bound by these Terms and Conditions, our Privacy Policy, and the End User License Agreement (EULA), all governed under the federal laws of the **United Mexican States**. If you do not agree with any part of these terms, you must not install or use the application and must immediately uninstall it.

### 2. Nature of Service: Local Reminders & Scheduling
- **Technical Operation via Local Timers and Notifications**: NotyAlert is a personal productivity and everyday reminder software utility. Its technical operation consists of scheduling events in the Android operating system scheduler (`AlarmManager`) and triggering standard local visual, audible, and haptic notifications (`POST_NOTIFICATIONS`), including user-configured persistent repetition cycles (*Nagging Mode*).
- **Distinction from Emergency Systems**: You acknowledge that NotyAlert **is NOT an emergency continuous hardware alarm, a mission-critical alarm clock, or an industrial life-safety notification tool**. Audible and visual delivery depends entirely on device settings (notification volume, silent/vibrate mode, "Do Not Disturb" focus modes, and Android notification channel priorities).
- **Free Distribution (No Cost & Ad-Free)**: NotyAlert is distributed completely free of charge (*freeware*) via Google Play Store, free of purchase prices, recurring subscriptions, in-app purchases, hidden fees, or embedded advertisements.

### 3. Absolute Exclusion of High-Risk Activities (Not for Medication or Health) ⚠️
> **EXPRESS WARNING & STRICT USE RESTRICTION (*HIGH-RISK ACTIVITIES*)**:  
> NotyAlert is intended exclusively for low-criticality everyday personal tasks (household chores, informational notes, personal scheduling).  
> 
> 1. **Strict Prohibition on Medical & Health Use**: NotyAlert is **NOT designed, validated, certified, or intended for reminding you to take prescription medications**, pharmaceutical dosing, insulin administration, critical medical appointments, life support, or any health intervention where a delayed or missed alert could endanger human life or health.
> 2. **Prohibition in Mission-Critical Contexts**: Using the application in connection with operating vehicles, dangerous machinery, aviation, mass transit, facility security, or disaster alerting is strictly forbidden.
> 3. **Prohibition for Peremptory Legal or Financial Deadlines**: The application must not be relied upon to safeguard judicial statutes of limitations, strict tax filing deadlines, financial exchange trading windows, or commercial deadlines subject to significant default penalties.
> 4. **Sole & Absolute Assumption of Risk**: Any use of NotyAlert for any prohibited high-risk purpose is undertaken at your sole and absolute risk and liability. You unconditionally release the developer from any and all legal, medical, administrative, or financial liability.

### 4. Technical Dependence on Android OS, Battery & External Factors
You understand and agree that timely reminder delivery on Android is subject to technical conditions beyond the developer's control:
- **Aggressive OEM Battery Optimizers**: Multiple device manufacturers (including Xiaomi/HyperOS/MIUI, Samsung/One UI, Huawei/EMUI, Oppo/ColorOS, Vivo/Funtouch, and others) implement proprietary power-management task killers that kill background processes, preventing `AlarmManager` alerts from ringing while the screen is locked. To ensure timely delivery, you must manually grant battery optimization exemptions and autostart permissions in your device settings.
- **Doze & App Standby Modes**: Android temporarily defers standard alarms during deep sleep (*Doze mode*).
- **Exact Alarm Permissions**: On modern Android versions (Android 12+), exact delivery requires the special `SCHEDULE_EXACT_ALARM` permission. If you or the OS revoke this permission, reminder delivery times may be deferred by the system.
- **Powered-Off Device or Depleted Battery**: If the phone is powered off or battery is drained at the scheduled alert time, Android cannot physically execute the alert. Upon powering back on, NotyAlert reschedules future reminders via `RECEIVE_BOOT_COMPLETED`, but alerts that elapsed while the device was off will not ring retroactively.
- **Notification Channel Adjustments**: If you mute, minimize, disable NotyAlert's notification channel in Android system settings, or enable "Do Not Disturb" without exception rules, alert sounds will be suppressed by the operating system.

### 5. Disclaimer of Warranties ("AS IS") & Monetary Cap on Liability
- **Provided "AS IS"**: NotyAlert is provided on an "AS IS" and "AS AVAILABLE" basis, without warranties of any kind, whether express, implied, or statutory, including without limitation warranties of merchantability, fitness for a particular purpose, uninterrupted operation, or error-free performance.
- **Exclusion of Consequential Damages**: To the maximum extent permitted by applicable law, the developer shall not be liable to you or any third party for any indirect, incidental, special, punitive, or consequential damages, loss of profits, loss of revenue, business interruption, health complications, or loss of local data arising from the use or inability to use the software, or from missed or delayed notifications.
- **Monetary Cap on Liability**: Because NotyAlert is provided completely free of charge without monetary consideration, in jurisdictions where absolute liability exclusions are restricted, the developer's total aggregate liability arising out of or related to this agreement or the software **shall be strictly limited to the actual amount paid by you for the application (zero / 0.00)**, or the minimum non-waivable statutory amount required by mandatory applicable law.

### 6. Free Access, Official Distribution & No In-App Purchases
- **Free-of-Charge Distribution**: Downloading, installing, and using NotyAlert through **Google Play Store (Google LLC)** is completely free. The developer does not charge for the application, does not collect or access financial accounts, payment instruments, or credit card data, and does not process commercial transactions within the app.
- **No In-App Purchases or Refunds**: Because there are no fees, subscriptions, or in-app purchases, recurring charges, billing, and refund procedures do not apply. Any copy obtained outside the official Google Play Store is unauthorized.

### 7. Updates, Severability, Governing Law & Jurisdiction
- **Updates**: The developer reserves the right to release updates, feature improvements, or bug fixes via Google Play Store, and to amend these Terms. Continued use of the app constitutes acceptance of any modified terms.
- **Severability**: If any provision of these Terms is found to be invalid or unenforceable, the remaining provisions will continue in full force and effect.
- **Governing Law & Jurisdiction**: These Terms are governed by and construed in accordance with the federal laws of the **United Mexican States** (including the Federal Civil Code and Commercial Code). Any dispute or claim arising hereunder shall be subject to the exclusive jurisdiction of the competent courts of the United Mexican States, waiving any other jurisdiction by reason of domicile, without prejudice to non-waivable statutory rights granted to consumers under the mandatory laws of their home jurisdiction.
