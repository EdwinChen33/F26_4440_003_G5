# Phase 3 — Messenger Setup and Analysis

**Student:** Yu Jin Chen  
**Group:** F26_4440_G5  
**Testing date:** 2026-11-29  
**Tool:** ALEAPP 2026.4.5

## 1. Research and Testing Goal
I tested Facebook Messenger as my second messaging app because I had problems verifying my Telegram test account. Then I tried to use ADB and ALEAPP to find Messenger messages and other Android app data. Therefore I can compare the results with my WhatsApp testing.

## 2. Test Setup
- Device: Android 13 (API 33) emulator
- Application: Facebook Messenger (`com.facebook.orca`)
- ADB root access: Success
- Test data: Messenger test chats, including a chat with myself and a separate-account conversation
- Additional tool: DB Browser

## 3. Screenshots
### November 29 — Messenger Testing
- 01~03 Messenger installation and test conversations
- 04~05 ADB database location and extraction
- 05~07 ALEAPP processing and HTML report
- 08 DB Browser for SQLite database checks


## 4. Testing Status

### November 29 — Messenger Setup and Data Extraction
- Installed Messenger and created test conversations.
- Used ADB to locate the databases and extracted 596 files.
- Ran ALEAPP to analyze the extracted data.

### November 29 — ALEAPP Analysis and Database Check
- ALEAPP found User ID and Contacts but no chat messages.
- Used DB Browser for SQLite to check the databases. The `messages` tables returned 0 records.
- Tested messaging between two accounts, but ALEAPP still could not find the chat messages.

### Testing Results

| Test | Result |
|---|---|
| ADB extraction | Success |
| Messenger databases found | Success |
| ALEAPP User ID | 1 record |
| ALEAPP Contacts | 1 record |
| ALEAPP Chats | No data found |
| SQLite `messages` table checks | 0 records |
| Separate-account chat test | Chats still not found |

### Commands Used

**Database location:**
`adb devices`
`adb root`
`adb shell id`
`adb shell`
`cd /data/data/com.facebook.orca/databases`
`ls | grep -i msys`
`ls | grep -i threads`
`exit`
**First extraction:**
`cd ~/CSIS4440/Messenger/Before`
`adb pull /data/data/com.facebook.orca .`
**SQLite check in DB Browser:**
`SELECT COUNT(*) FROM messages;`

### Current Status
Messenger app data was extracted successfully, but ALEAPP could not display the test chat messages. It was able to find basic account and contact information. The database checks and a second chat test did not solve the problem. I did not continue with a deletion comparison because the Before chat records could not be confirmed in ALEAPP. 

## 5. Next Steps
- Explain possible reasons for the Messenger parsing limitation in the final report without treating them as confirmed causes.
- Include the findings in the final report and compare with my teammate's research where possible.

## AI use
### ChatGPT (GPT-6, Plus)
- I used ChatGPT to organize the testing steps, explain ADB commands and SQLite checks, troubleshoot ALEAPP input paths.
