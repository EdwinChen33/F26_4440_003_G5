# ALEAPP – Android Forensics

**Project:** CSIS 4440 Group 5 — Lost Data Recovery and Suspicious Application Behavior Analysis  
**Group:** F26_4440_G5  
**Student:** Yu Jin Chen  
**Tool:** ALEAPP 2026.4.5  
**Applications:** WhatsApp, Messenger, and Instagram (Blind Test)

## Project Goal

My goal was to use ALEAPP to analyze Android application data and find out what information may remain after messages or images are deleted. I also wanted to understand the capabilities and limitations of ALEAPP when analyzing different applications.

## Project Progress

### Phase 1 – Setup and Initial Testing
- Installed ALEAPP 2026.4.5 and set up an Android 13 emulator.
- Connected to the emulator using ADB and confirmed root access.
- Installed WhatsApp and Telegram for initial testing.
- Encountered Telegram account verification issues and later replaced it with Messenger.

### Phase 2 – WhatsApp Analysis
- Created four test items, including text messages and an image.
- Collected databases and media files before and after deletion using ADB.
- Used ALEAPP to compare the results.
- Found that the deleted messages were no longer displayed in the report, but the original image file remained in the media folder.
- The deleted text message could not be recovered during this test.

### Phase 3 – Messenger Analysis
- Extracted Messenger application data using ADB.
- Analyzed the files using ALEAPP and DB Browser for SQLite.
- ALEAPP identified some account information but could not display chat messages.
- The inspected message tables contained no records.

### Phase 4 – Instagram Blind Test
- Received Instagram database files from my teammate without knowing their contents.
- Used ALEAPP to analyze the data independently.
- Found four text messages, one media record, one action log, and one conversation thread.
- Compared the findings with my teammate's original data and confirmed the results.

## Results and Limitations

ALEAPP successfully analyzed WhatsApp and Instagram data, but the Messenger test showed limitations in accessing or interpreting chat records. The WhatsApp test also showed that deleting a chat message does not necessarily remove its related media file.

These tests helped me understand that forensic results depend on the application, the available data, and the tool's ability to analyze it.

## Documentation

Detailed testing steps, screenshots, and results are available in the [ALEAPP project folder](https://github.com/EdwinChen33/F26_4440_003_G5/tree/main/ALEAPP), including the Phase 1–4 reports.

## References

- [ALEAPP GitHub Repository](https://github.com/abrignoni/ALEAPP)
- [ALEAPP Releases](https://github.com/abrignoni/ALEAPP/releases)
