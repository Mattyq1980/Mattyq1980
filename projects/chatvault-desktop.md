[← Matthew’s portfolio](../README.md)

# ChatVault Desktop

**[Download ChatVault Desktop for Chrome](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/ChatVault-Desktop.zip)**

Keep a readable text copy of one ChatGPT conversation on your computer. You choose when to read the chat and where to save the file. No native helper or separate account is needed.

## Install once

1. Extract the ZIP into a folder you’ll keep.
2. Open `chrome://extensions` in desktop Chrome 116 or later.
3. Enable **Developer mode**, choose **Load unpacked** and select the extracted folder containing `manifest.json`.
4. Pin ChatVault Desktop in Chrome’s Extensions menu for easy access.

## Save a conversation

1. Open the saved conversation and select the branch you want to keep.
2. Click the **ChatVault Desktop** toolbar icon in that tab, then **Read this conversation**. Keep the tab open while the extension scrolls back through the messages.
3. Check the message count and any warnings. A file marked **CHECK** may have gaps.
4. Click **Save text to Desktop…**. Check the destination in the save window and choose **Save**. If Chrome uses a normal download instead, move the text file from Downloads.

The extension reads the displayed branch. It can miss messages the page doesn’t load. Other branches and attachment contents are outside the export. Keep the original until you have checked the first and last messages and any important passages in the file.

## Privacy and testing

The extension requests temporary access to the selected tab, script execution and a side panel. It has no upload service. A text file can include sensitive material, and your Desktop may be synced by another app. Choose a location you trust.

The capture and text export were exercised on a simulated 600-message conversation. The test used a simulated save dialog. Live page changes can affect the result.

This independent utility is free for personal use and is unaffiliated with OpenAI.

## What changed for the desktop edition

The original archiver used a separate Windows program to store and look up conversations. This version saves one text file at a time through Chrome. You can open it in any text editor.
