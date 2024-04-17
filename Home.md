## Frequently Asked Questions (FAQ) for MerlinAutoUpdate (MerlinAU)

### Q1: Does MerlinAU back up JFFs, Swap file, NVRAM, etc.?
**A1:** No, MerlinAU itself does not perform backups. It saves the firmware update file on the USB before flashing. For comprehensive backup solutions, we recommend using BACKUPMON. MerlinAU integrates with BACKUPMON to ensure data is backed up before any firmware update.

### Q2: Does it upgrade to the same firmware version I have on ROG models, or does it default to the non-ROG version?
**A2:** MerlinAU offers a choice between ROG or Pure versions upon the first interactive flash attempt for ROG models. If not configured initially, it defaults to the Pure version, which can be changed later.

### Q3: Is there an option to check for MerlinAU updates?
**A3:** Yes, MerlinAU includes a built-in self-update function.

### Q4: Can MerlinAU send email notifications? How do I setup email credentials?
**A4:** Email notifications can be configured via the "em" option in AMTM, called "email settings." MerlinAU sends notifications for new firmware availability, start and completion of flashing, firmware mismatches, and when high-risk phrases are found in change logs.

### Q5: How does the tool handle manual reboots required by some upgrades?
**A5:** MerlinAU manages manual reboots, including a 3-minute wait for the firmware upload and flash auto-reboot, and initiates a reboot if the router hasn't restarted within the last 3 minutes.

### Q6: Has RMerlin reviewed this project?
**A6:** Yes, RMerlin has reviewed the project and approved the use of the curl method.

### Q7: Does using alpha/beta firmware releases affect MerlinAU's functionality?
**A7:** MerlinAU treats alpha/beta releases as lower priority, updating to official releases when available, but allows manual control over this feature.

### Q8: Can mesh nodes with Merlin and AMTM use MerlinAU?
**A8:** Yes, each node requires MerlinAU installed individually for updates.

### Q9: Is there a feature to schedule firmware updates to avoid interruptions?
**A9:** MerlinAU includes Update Schedule and Postponement days options to avoid updates during inconvenient times. Users can fine-tune the update schedule using the cron setting found under advanced options.

### Q10: What failsafes are in place for automated updates, especially concerning router crashes?
**A10:** MerlinAU uses the same update process as manual updates, including memory management and checksum verification. It recommends using BACKUPMON for backups before update flashes.

### Q11: Does the tool allow reviewing release notes/change logs before an update?
**A11:** MerlinAU implements passive changelog verification to identify potential issues and gives users the option to delay updates for thorough review.

### Q12: Can the MerlinAU script auto-update itself without user action?
**A12:** No, to maintain user control and encourage manual review of changes, MerlinAU does not auto-update itself. It notifies users of available script updates and prompts to download the update.

### Q13: What happens if the firmware is corrupt?
**A13:** MerlinAU verifies the firmware file's integrity before updating and halts the process if discrepancies are found, notifying the user.

### Q14: Does MerlinAU stop other services and unmount USB before flashing?
**A14:** Yes, it stops all Entware services and safely ejects the USB drive before proceeding with the firmware flash.

### Q15: What do we do in a worst-case scenario?
**A15:** In a worst-case scenario where the router is not functioning as expected, perform a factory reset using the reset or WPS button. If this fails, use the ASUS Rescue Tool for a recovery operation.

### Q16: Will this update a router to newer beta firmware?
**A16:** No, the MerlinAU addon focuses on safety and stability, automatically flashing only stable firmware versions that have completed beta testing.

### Q17: Why are AC class routers incompatible with MerlinAU?
**A17:** The MerlinAU script is not compatible with most AC class routers due to safety concerns with single partition systems and because most AC class routers are on end-of-life support.

### Q18: What happens if a second newer firmware is released during the postponement period?
**A18:** If a newer firmware version is released during the postponement period, MerlinAU restarts the postponement period and sends an update notification with the latest version details.

### Q19: Can I disable update checks, or skip a specific update?
**A19:** Yes, you can bypass a specific update or temporarily halt all update checks on MerlinAU by selecting option 3 from the main menu.

### Q20: Are the downloaded .zip files deleted in a clean-up process?
**A20:** Yes, for installations without a USB, zip files are immediately cleaned up post-extraction. For USB installations, zip files are overwritten on each run.

### Q21: Why is my cron schedule not triggering at expected times?
**A21:** Ensure that the cron job is not set faster than every 15 minutes due to the MerlinAU lock file, which releases only after 10 minutes. Validate crons with [crontab.guru](https://crontab.guru).
