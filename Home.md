Customisable Mass Stay In Touch - Functional / Technical Solution Design
========================================================================

Solution Design

Customisable Mass Stay In Touch

Version 0.5 [Working Draft] 03 July 2014

Prepared By: Manu Erwin - Senior Program Architect (Salesforce.com)

Table of Contents 1. Executive Summary 1.1. Project Overview 1.2.
Document Purpose 2. High Level Requirements 2.1. Requirement 1 -
Internal User Selects Recipients 2.2. Requirement 2 - Internal User
Adjusts Email Content and Sends 2.3. Requirement 3a - External User
Reviews Email Message 2.4. Requirement 3b - External User Reviews,
Updates, and Submits Changes 2.5. Requirement 4 - Internal User Notified
Of Change 2.6. Requirement 5 - System Cleans Up Data 2.7. Requirement
6 - Security 3. Security and Access 3.1. Organisation-Wide Sharing Model
3.2. Role Hierarchy 3.3. Sharing Rules 3.4. Profiles 3.5. Permission
Sets 3.6. Public Groups 3.7. Security Session Settings & Network Access
4. Object Model 5. Account 6. Contact 6.1. Fields 6.2. Record Types and
Page Layouts 6.3. Security and Sharing 6.4. Validation Rules 6.5. List
Views 6.6. Custom Tab button 6.7. Workflow 6.7.1. Workflow Rules 6.7.2.
Workflow Actions - Field Updates 6.7.3. Workflow Actions - Email Alerts
6.7.4. Email Templates 6.8. Key Design Decisions 7. Stay In Touch
Request (custom) 7.1. Object Details 7.2. Fields 7.3. Record Types and
Page Layouts 7.4. Security and Sharing 7.5. Validation Rules 7.6.
Workflow 7.6.1. Workflow Rules 7.6.2. Workflow Actions - Field Updates
7.6.3. Workflow Actions - Email Alerts 7.7. Visualforce Page -
MSIT\_AdjustEmailAndSend 7.8. Apex Class -
MSIT\_AdjustEmailAndSend\_Controller 7.9. Force.com Site - Mass Stay In
Touch 7.10. Visualforce Page - MSIT\_RespondAndSubmit 7.11. Batch Apex -
MSIT\_Data\_Delete 7.12. Custom Setting - MSIT Settings 7.13. Key Design
Decisions 7.13.1. Option (Discarded): Visualforce Page 8. AppExchange
Solutions 9. Delivery 9.1. AppExchange Package Installation 10. Document
Governance 10.1. Document Change Control Log 10.2. Contributors,
Reviewers, and Approvers

1 Executive Summary
===================

1.1 Project Overview
--------------------

There are no apps (that I could find) on AppExchange that enable
configurable/customisable Mass Stay In Touch (MSIT), nor is Salesforce
Product Management planning on updating the current functionality
anytime soon due to a general 8% response on Stay In Touch requests. The
only app with promise is a managed package (Contact Update Request) that
only works for single stay in touch functionality. The publisher has
been asked if they are considering a mass version, however no response
has been received at date of writing.

1.2 Document Purpose
--------------------

This document will describe the desired high level processes for
customisable Mass Stay In Touch functionality and define how these
processes will be enabled in Salesforce.  This document will also serve
as the basis for setting up and configuring Salesforce per the
requirements. As build of the system progresses, certain aspects of
design may evolve and will be reflected in this document as the As-Built
solution guide.

2 High Level Requirements
=========================

2.1 High Level Requirement 1 - Internal User Selects Recipients
---------------------------------------------------------------

The internal user should be able to multi select a list of recipients.

2.2 High Level Requirement 2 - Internal User Adjusts Email Content and Sends
----------------------------------------------------------------------------

The user should be shown a page where they can adjust the text content
of the email subject, the text content of the body of the Stay In Touch
email, view the list of fields that will be displayed to the recipient,
and adjust the text content of their email signature.

They can optionally tick a checkbox to be bcc’d on one of the emails.

They can optionally tick a checkbox to cause each email to be stored as
an activity associated to the relevant Contact. Note: this checkbox
should not be shown if a custom setting to always store activities is
true.

As standard List View functionality does not specifically restrict based
on “Do Not Contact” Contact attributes, they should be shown text at the
top of the page notifying them that Contacts who have indicated they do
not wish to be contacted (Email Opt Out) have been excluded.

They should be shown text at the top of the page notifying them that
Contacts without emails have also been excluded.

They should be shown the number of contacts who will be emailed.

If possible they should be shown the number of emails left that can be
sent based on org governor limits. Note: if the limit has been exceeded,
the page should only display a message to that effect, advising the user
to check back later and/or contact their system administrator.

2.3 High Level Requirement 3a - External User Reviews Email Message
-------------------------------------------------------------------

The recipient should receive an email with the content specified by the
internal user, as well as a list of field names with existing values as
well as brackets for empty values e.g.,

  The recipient should be able to indicate either that there are no
changes to the information, or that they wish to update information.
Both options navigate the recipient to a web page where they either
update and submit details, or see a message thanking them for their
confirmation of no change.

2.4 High Level Requirement 3b - External User Reviews, Updates, and Submits Changes
-----------------------------------------------------------------------------------

If the recipient indicates no changes, they should be shown a web page
with a thank you message. If however they have indicated that changes
are needed, they should be shown a web page that:

2.5 High Level Requirement 4 - Internal User Notified Of Change
---------------------------------------------------------------

If the recipient advises no changes, the internal user should be
notified by email that no changes were made. If the recipient submits
changes, the internal user should be notified by email that changes were
made, including the optional message, as well as the old and new field
values.

Note: unlike the standard Stay In Touch functionality the internal user
is not shown an update screen, rather the email suffices to show the
differences.

2.6 High Level Requirement 5 - System Cleans Up Data
----------------------------------------------------

The system should be able to remove SIT records that are no longer
needed in accordance with the organisations data storage policies. Note:
This process should be built last or not at all as the removal of data
from the system can certainly be achieved in other ways.

2.7 High Level Requirement 6 - Security
---------------------------------------

Only the System Admin Profile should be allowed to Create, Edit, and
Delete SIT records.

3 Security and Access
=====================

Salesforce controls data visibility and functional access through
configuration of five main sharing and security components:

The sections below detail the settings for each one of these items for
MSIT ’s specific needs.

3.1 Organisation-Wide Sharing Model
-----------------------------------

Note: The custom Stay In Touch object will inherit the default OWD of
the parent Contact object in the target org due to the Master/Detail
relationship.

3.2 Role Hierarchy
------------------

No implementation considerations.

3.3 Sharing Rules
-----------------

No implementation considerations.

3.4 Profiles
------------

No implementation considerations.

3.5 Permission Sets
-------------------

No implementation considerations.

3.6 Public Groups
-----------------

No implementation considerations.

3.7 Security Session Settings & Network Access
----------------------------------------------

No implementation considerations.

4 Object Model
==============

5 Account
=========

Accounts are records of information about businesses or organisations.
There are no implementation considerations for Account.

6 Contact
=========

Contacts are records of information about the people with whom an
organisation interacts with.

6.1 Fields
----------

Field Label Field Name Field Type Details Comments Last MSIT Request
Result Last\_MSIT\_Request\_Result\_\_c Picklist Picklist Values:
Changed No Change

Help Text: Result of the last MSIT request Result of the last MSIT
request. Notification workflow to requesting user is based on values of
this field.

6.2 Record Types and Page Layouts
---------------------------------

No Contact record types are needed for MSIT functionality.

6.3 Security and Sharing
------------------------

The OWD for Contacts   is   Controlled by Parent and inherits from the
Role and Criteria based sharing rules that apply to the parent Account
record.

6.4 Validation Rules
--------------------

No Contact validation rules are required for MSIT functionality.

6.5 List Views
--------------

Make use of the standard list view functionality to build lists of
contacts that can be targeted for Stay In Touch requests.

6.6 Custom Tab button
---------------------

Tab Button “Mass Stay In Touch Request” with multi record selection that
takes the user to the Visualforce page where they adjust the email
content.

6.7 Workflow
------------

Requirements: 3b - External User Reviews, Updates, and Submits Changes
4 - Internal User Notified Of Change

### 6.7.1 Workflow Rules

Rule Name Evaluation Criteria Rule Criteria Description Workflow Action
Stay In Touch – no changes “Last MSIT Request Result” field equals “No
Change”   If the recipient advises no changes, the internal user should
be notified by email that no changes were made. Email Alert - “Stay In
Touch – notify no change” Stay In Touch - changed “Last MSIT Request
Result” field equals “Changed”

If changes occurred as a result of a MSIT request, the internal user
should be notified by email. Email Alert - “Stay In Touch – notify
change”

### 6.7.2 Workflow Actions - Field Updates

Action Name Description Object Field to Update Update Value

### 6.7.3 Workflow Actions - Email Alerts

Description Email Template name Object Stay In Touch – notify no change
Stay In Touch – notify no change Contact Stay In Touch – notify change
Stay In Touch – notify change Contact

### 6.7.4 Email Templates

The following simple text email templates have been created to
facilitate the MSIT functionality: Stay In Touch – notify no change
(Folder: Mass Stay In Touch Emails) Stay In Touch – notify change
(Folder: Mass Stay In Touch Emails) Note: they can be updated by a
system admin once installed in the target org.

6.8 Key Design Decisions
------------------------

In order to facilitate reporting and MSIT List View usage, a small
number of MSIT custom fields are needed on the Contact record; Last MSIT
Request Result (picklist) Last MSIT Sent Datetime Last MSIT Response
Datetime

7 Stay In Touch Request (custom)
================================

Custom object. The Stay In Touch custom object contains all information
pertaining to a specific Stay In Touch request by a user to a Contact.

7.1 Object Details
------------------

Object Setting Value Comments Label Stay In Touch Request

Plural Label Stay In Touch Requests

Name Stay\_In\_Touch\_Request\_\_c

Context-Sensitive Help Setting Open standard Help & Training

Allow Reports Yes

Allow Activities Yes

Track Field History Yes

7.2 Fields
----------

Field Label Field Name Field Type Details Comments Stay In Touch Ref
Name Auto-Number SIT-{0000}

Contact Contact\_\_c Master-Detail (Contact) Related List Label: Stay In
Touch Requests Help Text: The parent Contact record for this SIT Sharing
Setting: Read/Write Not reparentable

7.3 Record Types and Page Layouts
---------------------------------

No record types are needed for the default installation and a single
page layout suffices to show all needed information.

7.4 Security and Sharing
------------------------

The OWD for Stay In Touch records is Controlled by the Parent object
(Contact) and inherits from the role and criteria-based sharing rules
that apply to the parent record.

Note: Only System Admin profiles should have access to this custom
object as normal users will interact with this functionality via
Visualforce.

7.5 Validation Rules
--------------------

XXX

7.6 Workflow
------------

Requirements: XXX

### 7.6.1 Workflow Rules

Rule Name Evaluation Criteria Rule Criteria Description Workflow Action

### 7.6.2 Workflow Actions - Field Updates

Action Name Description Object Field to Update Update Value

### 7.6.3 Workflow Actions - Email Alerts

Description Email Template name Object

7.7 Visualforce Page - MSIT\_AdjustEmailAndSend
-----------------------------------------------

Requirements: 2 - Internal User Adjusts Email Content and Sends

Obtain email template id from Custom Setting “MSIT Settings”.

7.8 Apex Class - MSIT\_AdjustEmailAndSend\_ExCon
------------------------------------------------

Requirements 2 - Internal User Adjusts Email Content and Sends 3a -
External User Reviews Email Message An Apex Class (for use as an
Extension Controller) is needed to: support the Visualforce page; send
the emails; provide errors back to the internal user; create Stay In
Touch records; and optionally to create Tasks for the Contacts; and
optionally to bcc the user on one of the emails.

### 7.8.1 Single vs Mass Email Considerations

Area Single Email Mass Email Comments Max \# of emails 100 email
addresses per email 250 record ids per email

Change stay in touch note User can change, however this requires coding
the plain text and html email message User cannot change on page, would
need to change email template Email template is better as configuration,
however downside that Stay In Touch note not customisable per user.

Fastest and more maintainable solution is to use an email template as it
provides configuration solution for html and plain text. Feature
enhancement Allow user to make and choose their own templates [a] [b]

7.9 Force.com Site - Mass Stay In Touch
---------------------------------------

Requirements: 3b - External User Reviews, Updates, and Submits Changes

7.10 Visualforce Page - MSIT\_RespondAndSubmit
----------------------------------------------

Requirements: 3b - External User Reviews, Updates, and Submits Changes
If the recipient indicates no changes, they should be shown a web page
with a thank you message. If however they have indicated that changes
are needed, they should be shown a web page that: Advises changes will
be notified to the internal user’s email Displays a list of fields with
values Allows them to enter a message to the internal user Allows them
to submit the changes Shows them the thank you message

7.11 Batch Apex - MSIT\_Data\_Delete
------------------------------------

Requirements: 6 - System Cleans Up Data Batch Apex is needed that will:
●      delete all Processed SIT records ●      delete all Pending
records older than a custom setting number of days value ●      delete
all Unanswered records older than a custom setting number of days value
●      email (per a custom setting email value) a summary of the job  

7.12 Custom Setting - MSIT Settings
-----------------------------------

Requirements: 2 - Internal User Adjusts Email and Sends

Custom Setting Name: MSIT Settings

Field Name Field Type Value Notes Create Activity Record Checkbox False
(Default) If value is true, forces creation of related Stay In Touch
activity records

7.13 Key Design Decisions
-------------------------

### 7.13.1 Option (Discarded): Visualforce Page

Visualforce page using the Standard Set Controller and List Views to
facilitate multi record selection. This option has been discarded as
unnecessary customisation work when the same solution can be achieved
with declarative functionality.

### 7.13.2 Volume Consideration

Using Apex single emails can be sent to a maximum of 1,000 external
email addresses per day based on Greenwich Mean Time (GMT), and 100
emails can be sent per SingleEmailMessage.

8 AppExchange Solutions
=======================

There are no AppExchange solutions required to install/deploy MSIT.

9 Delivery
==========

This section is intended to cover the deployment of the solution into
Production  environments.

9.1 AppExchange Package Installation
------------------------------------

The MSIT functionality will be installed into Sandbox and Production
orgs via the AppExchange.

10 Document Governance
======================

10.1 Document Change Control Log
--------------------------------

Note: the version of this document is intended to be synchronised with
the current “release” of the system.

Date Author Release Change Reference 14 January 2014 \>\> 23 April 2014
Manu Erwin 0.1 \>\> 0.4 Working  draft 2014 Manu Erwin

10.2 Contributors, Reviewers, and Approvers
-------------------------------------------

Name Role Team Manu Erwin Senior Program Architect salesforce.com