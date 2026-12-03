# ALEAPP – Android Forensics

**Project:** CSIS 4440 Group 5 — Lost Data Recovery and Suspicious Application Behavior Analysis  
**Group:** F26_4440_G5  
**Student:** Yu Jin Chen  
**Tool:** ALEAPP 2026.4.5  
**Applications:** WhatsApp, Messenger, and Instagram

## Project Goal

My goal was to use ALEAPP to analyze Android application data, investigate what information may remain after deletion, and understand the tool's capabilities and limitations.

## Project Progress and Documentation

### Phase 1 – Setup and Initial Testing

Installed ALEAPP, configured an Android 13 emulator, and verified ADB and root access. I initially selected WhatsApp and Telegram, but Telegram account verification prevented further testing.

[View Phase 1 – Setup and Testing](https://github.com/EdwinChen33/F26_4440_003_G5/blob/main/ALEAPP/Phase1_Setup_and_Testing.md)

### Phase 2 – WhatsApp Before and After Deletion

Created test messages and an image, collected data before and after deletion, and compared the ALEAPP reports. The deleted messages were no longer displayed, but the related image file remained in the media folder.

[View Phase 2 – WhatsApp Analysis](https://github.com/EdwinChen33/F26_4440_003_G5/blob/main/ALEAPP/Phase2_WhatsApp_Before_After_Analysis.md)

### Phase 3 – Messenger Analysis

Replaced Telegram with Messenger and examined its databases using ALEAPP and DB Browser for SQLite. Some account information was identified, but no chat messages were found in the analysis.

[View Phase 3 – Messenger Analysis](https://github.com/EdwinChen33/F26_4440_003_G5/blob/main/ALEAPP/Phase3_Messenger_Analysis.md)

### Phase 4 – Instagram Blind Testing

Analyzed Instagram database files provided by my teammate without knowing their contents. ALEAPP identified messages, media, and a conversation thread. The results were later checked against the original test data.

[View Phase 4 – Instagram Blind Testing](https://github.com/EdwinChen33/F26_4440_003_G5/blob/main/ALEAPP/Phase4_Instagram_Blind_Testing.md)

## Supporting Documentation

- [Individual Progress Report](https://github.com/EdwinChen33/F26_4440_003_G5/tree/main/ALEAPP/Report)
- [Screenshots and Evidence](https://github.com/EdwinChen33/F26_4440_003_G5/tree/main/ALEAPP/screenshots)

Detailed commands, testing steps, problems encountered, and results are documented in the four phase reports linked above.

## Conclusion

ALEAPP was useful for analyzing WhatsApp and Instagram data, while Messenger showed some limitations. The WhatsApp test also showed that deleting a chat message does not always remove its related media file. These tests helped me understand the importance of checking forensic results against the available evidence.

## References

- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP)
- [ALEAPP Releases](https://github.com/abrignoni/ALEAPP/releases)
