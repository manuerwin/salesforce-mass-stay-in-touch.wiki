# Object Overview
Custom object. The Stay In Touch custom object contains all information pertaining to a specific Stay In Touch request by a user to a Contact.

## Object Definition
* Label (plural): Stay In Touch Request (Stay In Touch Requests)
* Record Name: Stay In Touch Ref as a Autonumber data type with display format of SIT-{0}
* Optional Features: Allow Reports, Disallow Activities, Track Field History, Allow in Chatter Groups
* Object Classification: Enterprise Application object (Allow Sharing, Allow Bulk API Access, Allow Streaming API Access)

## Record Types and Page Layouts
No record types are needed for the default installation and a single page layout suffices to show all needed information.

## Security and Sharing
The OWD for Stay In Touch records is Controlled by the Parent object (Contact) and inherits from the role and criteria­ based sharing rules that apply to the parent record.

Note: It is recommended that only System Admin profiles should have access to this custom object as normal users will interact with this functionality via Visualforce.

## Validation Rules
XXX

## Workflow
Requirements:
* XXX

### Workflow Rules
Rule Name | Evaluation Criteria | Rule Criteria | Description | Workflow Action
--- | --- | --- | --- | ---
XXX | XXX | XXX | XXX | XXX

### Workflow Actions - Email Alerts
Description | From Email Address | Recipients | Email Template
--- | --- | --- | ---
XXX | XXX | XXX | XXX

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
* ~~and optionally to create Tasks for the Contacts;~~ Now to be handled by Process Builder
* ~~and optionally to bcc the user on one of the emails.~~ See issue #20 (https://github.com/manuerwin/salesforce-mass-stay-in-touch/issues/20)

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