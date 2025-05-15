## Deliverables and Key Performance Indicators
For the project to be considered a success, the following Key Performance Indicators (KPIs) are to be met:

1. Authentication Success Rate (%)
    - Formula: `(Successful Authentications / Total Authentication Attempts) × 100`
    - Purpose: Measures reliability and efficiency of user authentication.

2. Tamper Detection Accuracy (%)
    - Formula: `(True Tamper Detections / Total Tamper Events) × 100`
    - Purpose: Evaluates the effectiveness of magnetometer and ultrasonic sensors in detecting real threats versus false positives.

4. Blockchain Logging Integrity (%)
    - Formula: `(Logged Events Verified / Total Events Triggered) × 100`
    - Purpose: Ensures that all events (access, tamper, etc.) are immutably recorded and retrievable.

5. Average Access Time (seconds)
    - Formula: `Total Time from Detection to Unlock / Number of Access Events`
    - Purpose: Measures the speed of the system from presence detection to door unlocking, impacting user experience.

6. Bluetooth Detection Latency (ms)
    - Formula: Average time from Bluetooth signal detection to initiation of passcode prompt
    - Purpose: Measures responsiveness of the system in recognizing authorized devices.

8. Image Capture Success Rate (%)
    - Formula: `(Successful Image Captures / Total Access Attempts) × 100`
    - Purpose: Assesses reliability of the camera node in documenting access events.

9. MQTT Communication Reliability (%)
    - Formula: `(Successful MQTT Transactions / Total MQTT Messages Sent) × 100`
    - Purpose: Evaluates the robustness of inter-node communication, critical for system coordination.

10. Credential Revocation Response Time (seconds)
    - Formula: Average time from revocation command to enforcement
    - Purpose: Measures how quickly the system can react to revoked access, affecting real-time security.

## Project Management