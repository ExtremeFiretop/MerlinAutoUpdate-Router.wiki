## Frequently Asked Questions (FAQ) for MerlinAutoUpdate (MerlinAU)

### Question 1: Does MerlinAU back up JFFs, Swap file, NVRAM, etc.?
**Answer 1:** No, MerlinAU itself does not perform backups. It saves the firmware update file on the USB before flashing. For comprehensive backup solutions, we recommend using BACKUPMON. MerlinAU integrates with BACKUPMON to ensure data is backed up before any firmware update.

### Question 2: Does it upgrade to the same firmware version I have on ROG models, or does it default to the non-ROG version?
**Answer 2:** MerlinAU offers a choice between ROG or Pure versions upon the first interactive flash attempt for ROG models. If not configured initially, it defaults to the Pure version, which can be changed later.

### Question 3: Is there an option to check for MerlinAU updates?
**Answer 3:** Yes, MerlinAU includes a built-in self-update function.

### Question 4: Can MerlinAU send email notifications? How do I setup email credentials?
**Answer 4:** Email notifications can be configured via the "em" option in AMTM, called "email settings." MerlinAU sends notifications for new firmware availability, start and completion of flashing, firmware mismatches, and when high-risk phrases are found in change logs.

### Question 5: How does the tool handle manual reboots required by some upgrades?
**Answer 5:** MerlinAU manages manual reboots, including a 3-minute wait for the firmware upload and flash auto-reboot, and initiates a reboot if the router hasn't restarted within the last 3 minutes.

### Question 6: Has RMerlin reviewed this project?
**Answer 6:** Yes, RMerlin has reviewed the project and approved the use of the curl method.

### Question 7: Does using alpha/beta firmware releases affect MerlinAU's functionality?
**Answer 7:** MerlinAU treats alpha/beta releases as lower priority, updating to official releases when available, but allows manual control over this feature.

### Question 8: Can mesh nodes with Merlin and AMTM use MerlinAU?
**Answer 8:** Yes, each node requires MerlinAU installed individually for updates.

### Question 9: Is there a feature to schedule firmware updates to avoid interruptions?
**Answer 9:** MerlinAU includes Update Schedule and Postponement days options to avoid updates during inconvenient times. Users can fine-tune the update schedule using the cron setting found under advanced options.

### Question 10: What failsafes are in place for automated updates, especially concerning router crashes?
**Answer 10:** MerlinAU uses the same update process as manual updates, including memory management and checksum verification. It recommends using BACKUPMON for backups before update flashes.

### Question 11: Does the tool allow reviewing release notes/change logs before an update?
**Answer 11:** MerlinAU implements passive changelog verification to identify potential issues and gives users the option to delay updates for thorough review.

### Question 12: Can the MerlinAU script auto-update itself without user action?
**Answer 12:** No, to maintain user control and encourage manual review of changes, MerlinAU does not auto-update itself. It notifies users of available script updates and prompts to download the update.

### Question 13: What happens if the firmware is corrupt?
**Answer 13:** MerlinAU verifies the firmware file's integrity before updating and halts the process if discrepancies are found, notifying the user.

### Question 14: Does MerlinAU stop other services and unmount USB before flashing?
**Answer 14:** Yes, it stops all Entware services and safely ejects the USB drive before proceeding with the firmware flash.

### Question 15: What do we do in a worst-case scenario?
**Answer 15:** In a worst-case scenario where the router is not functioning as expected, perform a factory reset using the reset or WPS button. If this fails, use the ASUS Rescue Tool for a recovery operation.

### Question 16: Will this update a router to newer beta firmware?
**Answer 16:** No, the MerlinAU addon focuses on safety and stability, automatically flashing only stable firmware versions that have completed beta testing.

### Question 17: Why are AC class routers incompatible with MerlinAU?
**Answer 17:** The MerlinAU script is not compatible with most AC class routers due to safety concerns with single partition systems and because most AC class routers are on end-of-life support.

### Question 18: What happens if a second newer firmware is released during the postponement period?
**Answer 18:** If a newer firmware version is released during the postponement period, MerlinAU restarts the postponement period and sends an update notification with the latest version details.

### Question 19: Can I disable update checks, or skip a specific update?
**Answer 19:** Yes, you can bypass a specific update or temporarily halt all update checks on MerlinAU by selecting option 3 from the main menu.

### Question 20: Are the downloaded .zip files deleted in a clean-up process?
**Answer 20:** Yes, for installations without a USB, zip files are immediately cleaned up post-extraction. For USB installations, zip files are overwritten on each run.

### Question 21: Why is my cron schedule not triggering at expected times? Are there limitations to the cron job schedules?
**Answer 21:** Yes, we ask that you never set a cron faster than every 15 minutes (i.e */15 * * * *) due to the MerlinAU lock file which is set to release only after 10 minutes has passed. (To allow undisturbed updates).
Also some crons while being considered valid on some Linux systems, are considered invalid or non-standard for the routers embedded cron daemon, such examples can be found below:
[View attachment 57356](https://www.snbforums.com/attachments/57356/)
www.snbforums.com
[MerlinAU - MerlinAU v1.0.8 - The Ultimate Firmware Auto-Updater (Now available in AMTM)](https://www.snbforums.com/threads/merlinau-v1-0-8-the-ultimate-firmware-auto-updater-now-available-in-amtm.88577/post-899085)

For the example above, every 10 minutes should be either:

0-59/10 * * * *
Or
*/10 * * * *
But not
0/10 * * * *

However again, please never set the cron faster than 15 minutes, (*/15 * * * *) even for testing purposes.
We highly recommend you review your crons with crontab.guru here: https://crontab.guru/
