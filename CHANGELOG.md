# Changelog

## v0.8.7.5_beta — 2027-01-01

- Open the hover monitor only when the pointer is on the tray icon's picture. It also opened when the pointer passed beside, above or below the icon, and over other icons while ARM's icon was hidden in the overflow area. Clicking the icon still opens it.

## v0.8.7.4_beta — 2026-11-27

- Identify ARM as Donationware in About and open the voluntary PayPal donation page from the Donate button. All application features, support options and public updates remain available regardless of a donation. DC-ANCSA v1.0 continues to govern use and distribution.

## v0.8.6.4_beta — 2026-11-26

- Place View License immediately beside Application Details in About. The Software license row displays DC-ANCSA v1.0 as text. View License still opens the complete terms offline.
- Include Report Issue in About and the tray, and Copy Application Information in Application Details. [#1](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/issues/1)

## v0.8.5.4_beta — 2026-11-26

The Report Issue revision is included in v0.8.6.4_beta.

- Add a Report Issue button in About and a matching tray action below Check for Updates. Both open the public issue index in the default browser. [#1](https://phantom.zapto.org/gitea/sonja/Adaptive_Resource_Monitor/issues/1)
- Add Copy Application Information to Application Details for an optional, sanitized clipboard summary.

## v0.8.4.4_beta — 2026-11-26

- Bundle DC-ANCSA v1.0 in the Windows installer and portable ZIP. Interactive Setup shows the agreement, and About opens the complete license offline.
- Show uptime for the local Windows machine and Linux SSH targets.
- Drag a machine card from its header or graphs. Use the hover monitor's Pin/Unpin button to change pinning.
- Open the shared Settings page from the main window between Resource Monitor and About, or from the tray menu.
- Open the changelog even when the main window is minimized. Opening it clears the success banner in both monitoring views and preserves the update completion receipt.

## v0.8.3.3_beta — 2026-11-26

Internal candidate superseded by v0.8.4.4_beta.

- Bundle the Design Creations Attribution-NonCommercial-ShareAlike License v1.0 and show it offline from About.
- Dismiss the update success banner after View Changelog opens the changelog.
- Drag a machine from its card or graphs in either monitor.
- Use the hover monitor's Pin/Unpin button to change pinning. Clicking the tray icon opens the popup.
- Show uptime in each Local Machine and Linux remote monitoring section.

## v0.8.2.3_beta — 2026-11-26

- Drag machine headers to reorder sections in either monitor, or drag rows in Remote Targets. ARM saves the shared order as soon as a machine is dropped.
- Choose any set of machines with the checkbox menu. The hover monitor, expanded monitor and tray menu share the saved selection. Hidden machines continue collecting telemetry.
- Include Qt's LGPL and GPL license texts in Windows packages and omit the unused Qt Virtual Keyboard.

## v0.6.2.3_beta — 2026-11-26

- Show the installed version at the upper right of the hover monitor above its controls.
- Restore the last size and position of the main monitor and its reusable dialogs. Keep restored windows within the current work area where their content fits.

## v0.6.2.2_beta — 2026-11-26

- Promote Adaptive Resource Monitor to Beta after verifying the production self-update, restoration of local and remote monitoring, and signed same-number Beta discovery.
- The first Beta marks the completion of the original Windows monitoring scope. Beta development focuses on operational stability, monitoring accuracy, compatibility, and update reliability.

## v0.6.2.2_alpha — 2026-11-26

- Allow signed updates to the same or a more mature release channel, including Beta at the same numerical version as Alpha.
- Report when a release is excluded because of its numerical version or channel.

## v0.6.2.1_alpha — 2026-11-26

- Show verified update availability and installation readiness in the hover monitor, main window, and tray menu. Windows notifications can be turned off and repeat checks do not repeat them.
- Wait for ARM to finish saving settings and history and exit before replacing any application files. Show independent installation progress and report restart or recovery results.
- Restore the prior tray-only or expanded presentation after an update and let users open the changelog from the success confirmation.
- Published the signed Windows x64 installer and portable ZIP from Jenkins build #7.

## v0.6.1.1_alpha — 2026-11-26

- Added signed update discovery, verified downloads and authorized installation for installed and portable Windows x64 editions.
- Added Jenkins build, signing and archive automation and an explicitly invoked publication workflow for Gitea releases.

## v0.4.1.1_alpha — 2026-11-26

- Removed Aggregate - Peak and migrated saved selections to All Systems.
- Added an independent Tray icon machine setting, with Local Machine as the default and optional separate icons for individual machines.
- Preserved six independent resource graphs per monitored machine in All Systems, including network IN and OUT.

## v0.4.0.1_alpha — 2026-11-26

- Added independent machine sections in All Systems.
- Added independent network IN and OUT traces, readings and color preferences with a shared throughput scale.
- Fixed immediate persistence of the hover machine and history range across reopen, reconnect and restart.

## v0.2.0.0_alpha — 2026-11-26

- Added the Design Creations About tab with application and build details, version history, project links and third-party notices.
- Organized the tray menu around monitoring targets, visualization modes and application controls. The live history display remains the default, with a selectable branded icon.
- Applied the supplied ARM artwork to the Windows application, installer wizard, shortcuts and installed application metadata.

## v0.1.0.0_alpha

- Added the native Windows tray monitor, GPU-aware local telemetry, hover
  panel, expanded monitor, device selection, settings and resource history.
- Added independent Linux SSH targets with Windows Credential Manager,
  host key approval and reconnection.
- Added Windows x64 installer and portable build support and Windows validation.
