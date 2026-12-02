# Phase 4 — Instagram Blind Testing

**Student:** Yu Jin Chen  
**Group:** F26_4440_G5  
**Test date:** 2026-11-30 
**Tool:** ALEAPP 2026.4.5

## 1. Purpose
I wanted to test whether ALEAPP could identify Instagram messages without knowing the original test data. My teammate prepared the data and did not tell me what it contained before the analysis.

## 2. Test Setup
- Received extracted Instagram database files from my teammate.
- Found `direct.db` and organized the files under `com.instagram.android/databases` for ALEAPP.
- Ran the Instagram modules in ALEAPP and opened the HTML report.

### Commands Used
```bash
cd ~/CSIS4440
ls instagram_database | grep direct
mkdir -p Instagram_Blind/com.instagram.android/databases
cp -R instagram_database/. Instagram_Blind/com.instagram.android/databases/
ls Instagram_Blind/com.instagram.android/databases | grep direct
```

## 3. Testing Results
- ALEAPP found 6 Direct Message records: 4 text messages, 1 image message, and 1 action log.
- It also found 1 Direct Thread and 29 Time In App records.
- After the analysis, my teammate confirmed that all 4 text messages, the image, and the chat thread matched his test data.

## 4. Screenshots
- 01 WhatsApp recovery search
- 02 Created the correct folder structure for ALEAPP to read the extracted data
- 04~05 Instagram ALEAPP processing results
- 06 Instagram Direct Messages
- 07 Instagram message metadata (with account identifiers hidden)

## 5. Conclusion
The blind test was successful. ALEAPP identified the test messages and image without knowing their contents in advance. This also helped us combine our work as a team.

## AI Use
- I used ChatGPT to organize the testing steps, explain ADB commands.