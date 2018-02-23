# Summary
[Jack Turnbull](https://github.com/jackturnbull) has done a bunch of RE work on the YNAB file format (which saves me from needing to do a bunch of work). The original posts can be found [here](https://jack.codes/projects/2016/09/13/reversing-the-ynab-file-format-part-1/) and this wiki page will filter the data down into a single page for understanding.

## The Various Files
* `.ynabSettings.yroot`
  - // Probably defines base details for YNAB to understand where to find everything.
* `<BudgetName>~<??>.ynab4`
  - Budget Directory
* `Budget.ymeta`
  - JSON File
* `Backup_<Year>-<Month>-<Day>T<Hour>-<Min>-<Sec>_<DeviceShort>_<DeviceGUID>.y4backup`
  - Zip container that contains .ydiff and .ybsettings files. Additional details provided below.
* `data<Id>~<??>`
  - Directory containing Device GUID directories and a `device` metadata directory.
* Device GUID Directories
  - Contains .ydiff, .ybsettings, and .yfull (optional)
* `device` directory
  - Contains <shortDeviceId>.ydevice files
* `<shortDeviceId>.ydevice`
  - JSON file defining the device GUID, friendly name, short name, version details, etc.
* `Budget.yfull`
  - This is the complete budget database in JSON
* `<CSV>.ydiff`
  - Diff output of the JSON files. The name of the file describes what is included in the diff.
* `budgetSettings.ybsettings`
  - XML file that defines the settings for the UX.

## Items of importance
- .yroot
- .ymeta
- .yfull
- .ydevice

# Formats

## yroot

## ymeta

## yfull

## ydevice