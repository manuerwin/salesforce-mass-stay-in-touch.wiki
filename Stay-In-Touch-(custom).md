# Object Overview
Custom object. The Stay In Touch custom object contains all information pertaining to a specific Stay In Touch request by a user to a Contact.

## Record Types and Page Layouts
No record types are needed for the default installation and a single page layout suffices to show all needed information.

## Security and Sharing
The OWD for Stay In Touch records is Controlled by the Parent object (Contact) and inherits from the role and criteria­ based sharing rules that apply to the parent record.

Note: Only System Admin profiles should have access to this custom object as normal users will interact with this functionality via Visualforce.

## Validation Rules
XXX

## Workflow
Requirements:
* XXX

### Workflow Rules
Rule Name | Evaluation Criteria | Rule Criteria | Description | Workflow Action
--- | --- | --- | --- | ---
Stay In Touch – no changes | Evaluate the rule when a record is created, and any time it’s edited to subsequently meet criteria | “Last MSIT Request Result” field equals “No Change” | If the recipient advises no changes, the internal user should be notified by email that no changes were made. | Email Alert - “Mass Stay In Touch - notify Contact Owner no changes made”

### Workflow Actions - Email Alerts
Description | From Email Address | Recipients | Email Template
--- | --- | --- | ---
Mass Stay In Touch - notify Contact Owner changes made | Current User's email address | Contact Owner | Stay In Touch – notify changes
Mass Stay In Touch - notify Contact Owner no changes made | Current User's email address | Contact Owner | Stay In Touch – notify no change

### Email Templates
The following simple text email templates have been created to
facilitate the MSIT functionality:
* XXX

Note: they can be updated by a system admin once installed in the target org.

## Key Design Decisions
XXX

## Visualforce Page - MSIT_AdjustEmailAndSend
Requirements:
* Internal User Adjusts Email Content and Sends
* Obtain email template id from Custom Setting “Mass Stay In Touch Settings”.

## Apex Class - MSIT_AdjustEmailAndSend_ExCon
Requirements
* Internal User Adjusts Email Content and Sends
* External User Reviews Email Message

An Apex Class (for use as an Extension Controller) is needed to:
* support the Visualforce page;
* create the child Stay In Touch records;
* provide errors back to the internal user;
* ~~and optionally to create Tasks for the Contacts;~~
* ~~and optionally to bcc the user on one of the emails.~~

## Force.com Site - Mass Stay In Touch
Requirements:
* External User Reviews, Updates, and Submits Changes

## Visualforce Page - MSIT_RespondAndSubmit
Requirements:
* External User Reviews, Updates, and Submits Changes

If the recipient indicates no changes, they should be shown a web page with a thank you message. If however they have indicated that changes are needed, they should be shown a web page that:
* Advises changes will be notified to the internal user’s email
* Displays a list of fields with values
* Allows them to enter a message to the internal user
* Allows them to submit the changes
* Shows them the thank you message

## Custom Setting - Mass Stay In Touch Settings
Requirements
* Internal User Adjusts Email and Sends

Custom Setting Name: Mass Stay In Touch Settings

Field Name | Field Type | Value | Required | Notes
--- | --- | --- | --- | ---
Create Activity Record | Checkbox | False (Default) | N | If value is true, forces creation of related Stay In Touch activity records
Email Template Id | Text (18) | N/A | Y | Contains the Id of the email template used

## Key Design Decisions
### Option (Discarded): Visualforce Page
Visualforce page using the Standard Set Controller and List Views to facilitate multi record selection. This option has been discarded as unnecessary customisation work when the same solution can be achieved with declarative functionality.