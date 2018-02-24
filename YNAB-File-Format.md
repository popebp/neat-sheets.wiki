# Summary
[Jack Turnbull](https://github.com/jackturnbull) has done a bunch of RE work on the YNAB file format (which saves me from needing to do a bunch of work). The original post can be found [here](https://jack.codes/projects/2016/09/13/reversing-the-ynab-file-format-part-1/) and this wiki page will filter the data down into a single page for understanding.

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
- `TED`
  - Number
  - Purpose Unknown
- `relativeDefaultBudgetsFolder`
  - String
  - Name of directory containing Budgets
- `formatVersion`
  - String
  - YRoot (??) file format version
- `relativeKnownBudgets`
  - Array of Strings
  - Relative paths to Budget Directories (`.ynab4` folders)

## ymeta
- `formatVersion` 
  - String
  - YMeta (??) file format version
- `relativeDataFolderName`
  - String
  - Active Data Folder
- `TED`
  - Number
  - ??

## yfull
- `masterCategories`
- `payees`
- `monthlyBudgets`
- `fileMetaData`
- `transactions`
- `scheduledTransactions`
- `accountMappings`
- `budgetMetaData`
- `accounts`

## ydevice
- `deviceGUID`
  - String
  - Unique Identifier representing the Device
- `YNABVersion`
  - String
  - Version string of the YNAB client
- `shortDeviceId`
  - String
  - Character representation of the device (seems to be A, B, C, etc.)
- `formatVersion`
  - String
  - YDevice (??) file format version
- `deviceType`
  - String
  - Complex String providing details about the device (e.g. iPhone, Desktop, Android). Some more detailed than others
- `highestDataVersionImported`
  - String
  - ??
- `friendlyName`
  - String
  - Hostname of the device
- `knowledgeInFullBudgetFile`
  - String
  - CSV string of data versions for each device in the format of (DEVICE)-(LASTENTRYID)[,(DEVICE)-(LASTENTRYID)]. This is `null` when `hasFullKnowledge` is `false`.
- `hasFullKnowledge`
  - Boolean
  - Seems to represent if the device is capable of full knowledge. Desktops are, mobile devices seem to not have full knowledge. This might be a feature thing where if you were to pay for the mobile app maybe you got full features in the app?
- `lastDataVersionFullyKnown`
  - String
  - ?? (I'm beginning to suspect this might be the Version of the YFull file format, I guess I will learn more when I get to understanding more of the YFull format).
- `knowledge`
  - String
  - Same format as `knowledgeInFullBudgetFile`, but seems to exist regardless of `hasFullKnowledge`.