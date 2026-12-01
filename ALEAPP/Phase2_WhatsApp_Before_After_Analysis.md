# Phase 2 — WhatsApp Before and After Testing

**Student:** Yu Jin Chen  
**Group:** F26_4440_G5  
**Testing completed:** 2026-11-26 to 2026-11-27  
**Tool:** ALEAPP 2026.4.5

## 1. Research and Testing Goal
I used ALEAPP to check what WhatsApp messages and images could be found before and after deletion. So I wanted to compare the results and see whether any data remained on the Android device.

## 2. Test Setup
- Device: Android 13 (API 33) emulator
- Application: WhatsApp (`com.whatsapp`)
- ADB root access: Success
- Test data: Four items in a WhatsApp chat with myself

| Test ID | Test data | Action |
|---|---|---|
| W01 | CSIS4440 Messenger Test 01 - Keep | Keep |
| W02 | CSIS4440 Messenger Deleted 02 | Delete |
| W03 | Test Image 03 | Delete the chat message |
| W04 | CSIS4440 Messenger Test 04 - Keep | Keep |

## 3. Screenshots
### November 26 — Before Testing
- 01~03 Root, WhatsApp test messages and image
- 04~05 ADB database and media extraction
- 06~07 ALEAPP Before analysis and message results

### November 27 — After Testing
- 01~03 ALEAPP Before analysis and message results
- 04 WhatsApp messages after deletions
- 05~07 ADB After extraction
- 08~10 ALEAPP After analysis and message results
- 11 Terminal check for the remaining image file

## 4. Testing Status
### November 26 — WhatsApp Before Analysis
- Created four test items in WhatsApp.
- Used ADB to copy database files and the media folder to my Mac.
- The first ALEAPP analysis did not work because the database folder structure was not recognized.
- I checked the folder structure and prepared the `com.whatsapp/databases` folder structure so ALEAPP could find the database.
- Ran ALEAPP and checked the HTML report.
- ALEAPP found all four test items in **One To One Messages**.
- The report showed 6 message records, 16 contacts, and 2 system events.

### November 27 — WhatsApp After Analysis
- Deleted W02 and W03 using **Delete for me**, but kept W01 and W04.
- Did not select the option to delete the image from device media.
- Copied the database and media files again into a separate After folder.
- Ran ALEAPP again and compared the results.
- W01 and W04 were still shown, but W02 and W03 were no longer shown in the message report.
- The After report still showed 6 message records because it also contained system messages.
- I found `IMG-20261126-WA0001.jpg` in the extracted After media folder.

### Testing Results

| Test item | Before | After |
|---|---|---|
| W01 — Keep | Found | Found |
| W02 — Delete text | Found | Not shown |
| W03 — Delete image message | Found | Chat entry not shown; image file remained |
| W04 — Keep | Found | Found |

### Commands Used

**Before extraction:**

`adb pull /data/data/com.whatsapp/databases WhatsApp_Before_db`
`adb pull /sdcard/Android/media/com.whatsapp WhatsApp_Before_Media`

**After extraction:**

`adb pull /data/data/com.whatsapp/databases WhatsApp_After_db`
`adb pull /sdcard/Android/media/com.whatsapp WhatsApp_After_Media`

I also used `mkdir -p` and `cp -R` to organize a copy of each database extraction into the `com.whatsapp/databases` structure for ALEAPP.

### Current Status
The WhatsApp Before and After tests were completed. ALEAPP could read the test messages before deletion and showed changes after deletion. The image file was still present because I did not remove it from device media. This was remaining data, not recovery of a deleted image file. The deleted W02 text was not recovered in the ALEAPP report.

## 5. Next Steps
- Try to check whether any deleted WhatsApp data can be recovered using other available evidence.
- Compare the WhatsApp results with the Messenger testing results.
- Include a more detailed discussion of the findings and limitations in the final report.
- Compare relevant results with my teammate's JADX research where possible.

## AI use
### ChatGPT (GPT-6, Plus)
- I used ChatGPT to organize the testing steps, explain ADB commands, troubleshoot ALEAPP input paths.
