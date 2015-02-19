# Summary
Project Overview
----------------
There are no apps (that I could find) on AppExchange that enable configurable/customisable Mass Stay In Touch (MSIT), nor is Salesforce Product Management planning on updating the current functionality anytime soon due to a general 8% response on Stay In Touch requests. The only app with promise is a managed package (Contact Update Request) that only works for single stay in touch functionality. The publisher has been asked if they are considering a mass version, however no response has been received at date of writing.

Document Purpose
----------------
This document will describe the desired high level processes for customisable Mass Stay In Touch functionality and define how these processes will be enabled in Salesforce.  This document will also serve as the basis for setting up and configuring Salesforce per the requirements. As build of the system progresses, certain aspects of
design may evolve and will be reflected in this document as the As-Built solution guide.

High Level Requirements
=======================
EPIC - Internal User Selects Recipients
-----------------------------------------------------------
The internal user should be able to multi select a list of recipients.

EPIC - Internal User Adjusts Email Content and Sends
------------------------------------------------------------------------
The user should be shown a page where they can choose the Email Template that will be used for the mass email.
Note: they will need to adjust the text content of the email subject, the text content of the body of the Stay In Touch email, view the list of fields that will be displayed to the recipient, and adjust the text content of their email signature in this Email Template ahead of time.

They can optionally tick a checkbox to be bcc’d on one of the emails.

They can optionally tick a checkbox to cause each email to be stored as an activity associated to the relevant Contact. Note: this checkbox should not be shown if a custom setting to always store activities is true.

As standard List View functionality does not specifically restrict based on “Do Not Contact” Contact attributes, they should be shown text at the top of the page notifying them that Contacts who have indicated they do not wish to be contacted (Email Opt Out) have been excluded.

They should be shown text at the top of the page notifying them that Contacts without emails have also been excluded.

They should be shown the number of contacts who will be emailed.

If possible they should be shown the number of emails left that can be sent based on org governor limits. Note: if the limit has been exceeded, the page should only display a message to that effect, advising the user to check back later and/or contact their system administrator.

EPIC - External User Reviews Email Message
---------------------------------------------------------------
The recipient should receive an email with the content specified by the internal user, as well as a list of field names with existing values as well as brackets for empty values e.g., The recipient should be able to indicate either that there are no changes to the information, or that they wish to update information. Both options navigate the recipient to a web page where they either update and submit details, or see a message thanking them for their confirmation of no change.

EPIC - External User Reviews, Updates, and Submits Changes
-------------------------------------------------------------------------------
If the recipient indicates no changes, they should be shown a web page with a thank you message. If however they have indicated that changes are needed, they should be shown a web page that:

EPIC - Internal User Notified Of Change
-----------------------------------------------------------
If the recipient advises no changes, the internal user should be notified by email that no changes were made. If the recipient submits changes, the internal user should be notified by email that changes were made, including the optional message, as well as the old and new field values.

Note: unlike the standard Stay In Touch functionality the internal user is not shown an update screen, rather the email suffices to show the differences.

EPIC - System Cleans Up Data
------------------------------------------------
The system should be able to remove SIT records that are no longer needed in accordance with the organisations data storage policies. Note: This process should be built last or not at all as the removal of data from the system can certainly be achieved in other ways.

EPIC - Security
-----------------------------------
Only the System Admin Profile should be allowed to Create, Edit, and Delete SIT records.

Security and Access
===================
Salesforce controls data visibility and functional access through configuration of five main sharing and security components:
The sections below detail the settings for each one of these items for MSIT ’s specific needs.

Organisation-Wide Sharing Model
-------------------------------
Note: The custom Stay In Touch object will inherit the default OWD of the parent Contact object in the target org due to the Master/Detail relationship.

Role Hierarchy
--------------
No implementation considerations.

Sharing Rules
-------------
No implementation considerations.

Profiles
--------
No implementation considerations.

Permission Sets
---------------
No implementation considerations.

Public Groups
-------------
No implementation considerations.

Security Session Settings & Network Access
------------------------------------------
No implementation considerations.

Object Model
============
![Object Model](https://github.com/manuerwin/salesforce-mass-stay-in-touch/blob/master/Customisable%20Mass%20Stay%20In%20Touch%20-%20ERD.png)

Account
=======
Accounts are records of information about businesses or organisations.
There are no implementation considerations for Account.

Contact
=======
Contacts are records of information about the people with whom an organisation interacts with.

Fields
------
Field Label | Field Name | Field Type | Details | Comments
--- | --- | --- | --- | ---
Last MSIT Request Result | Last_MSIT_Request_Result__c | Picklist | Picklist Values (Changed, No Change). Help Text "Result of the last MSIT request" | Result of the last MSIT request. Notification workflow to requesting user is based on values of this field.

Record Types and Page Layouts
-----------------------------
No Contact record types are needed for MSIT functionality.

Security and Sharing
--------------------
The OWD for Contacts is Controlled by Parent and inherits from the Role and Criteria based sharing rules that apply to the parent Account record.

Validation Rules
----------------
No Contact validation rules are required for MSIT functionality.

List Views
----------
Make use of the standard list view functionality to build lists of contacts that can be targeted for Stay In Touch requests.

Custom Tab button
-----------------
Tab Button “Mass Stay In Touch Request” with multi record selection that takes the user to the Visualforce page where they adjust the email content.

Workflow
--------
Requirements:
* 3b - External User Reviews, Updates, and Submits Changes
* 4 - Internal User Notified Of Change

### Workflow Rules
Rule Name Evaluation Criteria Rule Criteria Description Workflow Action
Stay In Touch – no changes “Last MSIT Request Result” field equals “No
Change”   If the recipient advises no changes, the internal user should
be notified by email that no changes were made. Email Alert - “Stay In
Touch – notify no change” Stay In Touch - changed “Last MSIT Request
Result” field equals “Changed”

If changes occurred as a result of a MSIT request, the internal user should be notified by email. Email Alert - “Stay In Touch – notify change”

### Workflow Actions - Field Updates
Action Name Description Object Field to Update Update Value

### Workflow Actions - Email Alerts
Description Email Template name Object Stay In Touch – notify no change
Stay In Touch – notify no change Contact Stay In Touch – notify change
Stay In Touch – notify change Contact

### Email Templates
The following simple text email templates have been created to
facilitate the MSIT functionality: Stay In Touch – notify no change
(Folder: Mass Stay In Touch Emails) Stay In Touch – notify change
(Folder: Mass Stay In Touch Emails) Note: they can be updated by a
system admin once installed in the target org.

Key Design Decisions
--------------------
In order to facilitate reporting and MSIT List View usage, a small number of MSIT custom fields are needed on the Contact record;
* Last MSIT Request Result (picklist)
* Last MSIT Sent Datetime
* Last MSIT Response Datetime

Stay In Touch Request (custom)
==============================
Custom object. The Stay In Touch custom object contains all information pertaining to a specific Stay In Touch request by a user to a Contact.

Object Details
--------------
Object Setting | Value | Comments
--- | --- | ---
Label | Stay In Touch Request |
Plural Label | Stay In Touch Requests |
Name | Stay_In_Touch_Request__c |
Context-Sensitive Help Setting | Open standard Help & Training |
Allow Reports | Yes |
Allow Activities | Yes |
Track Field History | Yes |

Fields
------
Field Label | Field Name | Field Type | Details | Comments
--- | --- | --- | --- | ---
Stay In Touch Ref | Name | Auto-Number | SIT-{0000} |
Contact | Contact__c | Master-Detail (Contact) | Related List Label- Stay In Touch Requests. Help Text- The parent Contact record for this SIT. Sharing Setting- Read/Write. Not reparentable |

Record Types and Page Layouts
-----------------------------
No record types are needed for the default installation and a single page layout suffices to show all needed information.

Security and Sharing
--------------------
The OWD for Stay In Touch records is Controlled by the Parent object (Contact) and inherits from the role and criteria-based sharing rules that apply to the parent record.

Note: Only System Admin profiles should have access to this custom object as normal users will interact with this functionality via Visualforce.

Validation Rules
----------------
XXX

Workflow
--------
Requirements: XXX

### Workflow Rules
Rule Name | Evaluation Criteria | Rule Criteria | Description | Workflow Action |

### Workflow Actions - Field Updates
Action Name | Description | Object | Field to Update | Update Value
--- | --- | --- | --- | ---

### Workflow Actions - Email Alerts
Description | Email Template Name | Object |
--- | --- | ---

Visualforce Page - MSIT_AdjustEmailAndSend
-------------------------------------------
Requirements:
* 2 - Internal User Adjusts Email Content and Sends

Obtain email template id from Custom Setting “MSIT Settings”.

Apex Class - MSIT_AdjustEmailAndSend_ExCon
--------------------------------------------
Requirements
* 2 - Internal User Adjusts Email Content and Sends
* 3a - External User Reviews Email Message
An Apex Class (for use as an Extension Controller) is needed to:
* support the Visualforce page;
* send the emails;
* provide errors back to the internal user;
* create Stay In Touch records;
* and optionally to create Tasks for the Contacts;
* and optionally to bcc the user on one of the emails.

### Single vs Mass Email Considerations
Area | Single Email | Mass Email | Comments |
--- | ---           | ---        | ---
Max \# of emails | 100 email addresses per email | 250 record ids per email | You can send single or mass email to a maximum of 1,000 external email addresses per day per organization based on Greenwich Mean Time (GMT). The maximum number of external addresses you can include in each mass email depends on your edition. |
Change stay in touch note | User can change, however this requires coding the plain text and html email message | User cannot change on page, would need to change email template | Email template is better as configuration, however downside that Stay In Touch note not customisable per user.

Fastest and more maintainable solution is to use an email template as it provides configuration solution for html and plain text.

#### Feature enhancement
* Allow user to make and choose their own templates

Force.com Site - Mass Stay In Touch
-----------------------------------
Requirements:
* 3b - External User Reviews, Updates, and Submits Changes

Visualforce Page - MSIT_RespondAndSubmit
-----------------------------------------
Requirements:
* 3b - External User Reviews, Updates, and Submits Changes
If the recipient indicates no changes, they should be shown a web page with a thank you message. If however they have indicated that changes are needed, they should be shown a web page that:
* Advises changes will be notified to the internal user’s email
* Displays a list of fields with values
* Allows them to enter a message to the internal user
* Allows them to submit the changes
* Shows them the thank you message

Batch Apex - MSIT_Data_Delete
-------------------------------
Requirements:
* 6 - System Cleans Up Data
Batch Apex is needed that will:
* delete all Processed SIT records
* delete all Pending records older than a custom setting number of days value
* delete all Unanswered records older than a custom setting number of days value
* email (per a custom setting email value) a summary of the job  

Custom Setting - MSIT Settings
------------------------------
Requirements
* 2 - Internal User Adjusts Email and Sends

Custom Setting Name: MSIT Settings

Field Name | Field Type | Value | Notes
--- | --- | --- | ---
Create Activity Record | Checkbox | False (Default) | If value is true, forces creation of related Stay In Touch activity records

Key Design Decisions
--------------------
### Option (Discarded): Visualforce Page
Visualforce page using the Standard Set Controller and List Views to facilitate multi record selection. This option has been discarded as unnecessary customisation work when the same solution can be achieved with declarative functionality.

### Volume Consideration
Using Apex single emails can be sent to a maximum of 1,000 external email addresses per day based on Greenwich Mean Time (GMT), and 100 emails can be sent per SingleEmailMessage.

AppExchange Solutions
=====================
There are no AppExchange solutions required to install/deploy MSIT.

Delivery
========
This section is intended to cover the deployment of the solution into Production  environments.

AppExchange Package Installation
--------------------------------
The MSIT functionality will be installed into Sandbox and Production orgs via the AppExchange.

Document Governance
===================
Document Change Control Log
---------------------------
Note: the version of this document is intended to be synchronised with the current “release” of the system.

Date | Author | Release  | Change Reference
--- | --- | --- | ---
14 January 2014 >> 23 April 2014 | Manu Erwin | 0.1 >> 0.4 | Working draft

Contributors, Reviewers, and Approvers
--------------------------------------
* Manu Erwin - Senior Program Architect - salesforce.com