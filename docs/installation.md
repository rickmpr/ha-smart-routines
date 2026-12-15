Smart Morning - Installation Guide
Smart Morning is part of Home Assistant Smart Routines.

It displays a contextual morning popup suggesting which shutters to open.

No shutters are moved automatically.

1. Requirements
Home Assistant
Browser Mod
Cover entities configured in Home Assistant
A registered browser in Browser Mod
2. Install Browser Mod
Install Browser Mod through HACS.

After installation:

Restart Home Assistant if required.
Open Settings > Devices & Services.
Configure Browser Mod.
Register the browser where notifications should appear.
3. Import the Blueprint
Open Home Assistant.

Navigate to:

Settings > Automations & Scenes > Blueprints

Select Import Blueprint.

Use the following URL:

https://github.com/rickmpr/ha-smart-routines/blob/main/blueprints/script/smart_morning.yaml

Import the Blueprint.

4. Create a date helper
Navigate to:

Settings > Devices & Services > Helpers

Create a new Date and/or Time helper.

Configuration:

Name: Smart Morning Last Notification

Type: Date only

Example entity:

input_datetime.smart_morning_last_notification

Use a separate helper for each user.

5. Create the Smart Morning script
Navigate to:

Settings > Automations & Scenes > Scripts

Create a script using the imported Smart Morning Blueprint.

Configure:

Shutters
Morning start time
Morning end time
Sunrise offset
Last notification helper
Popup title
Popup message
Save the script.

6. Configure Browser Mod
Open Browser Mod Settings.

Find Default action.

Create a browser-specific configuration.

Use:

action: script.smart_morning
data:
  browser_id: THIS
Replace script.smart_morning with the actual entity ID of your script.

Save the configuration.

7. How it works
When the Home Assistant frontend loads:

Browser Mod executes the script.
The script checks the configured time window.
It checks sunrise conditions.
It checks whether any selected shutter is closed.
It checks whether the notification was already requested today.
If eligible, it displays the popup.
Users can choose which shutters to open.

8. Important limitations
The popup is triggered by frontend loading.

Returning to an application running in the background may not trigger the script again.

The date helper records when the popup is requested. It does not confirm that the popup was displayed.

Each user should have an independent script and date helper to prevent shared notification state.

This project is experimental and should be tested before relying on it for daily use.

9. Troubleshooting
Popup does not appear
Check:

Browser Mod is installed and configured.
The browser is registered.
The Default action points to the correct script.
The current time is inside the configured window.
The sunrise condition is satisfied.
At least one selected shutter is fully closed.
The notification date helper does not contain today's date.
Script executes but no popup appears
Check the script traces and Browser Mod configuration.

Confirm that the script receives a valid browser_id.

Popup appears repeatedly
Check the date helper and confirm that the script successfully updates it after requesting the popup.

License
MIT License.

Project maintained by rickmpr.
