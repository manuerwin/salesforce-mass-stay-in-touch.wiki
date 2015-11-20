# Object Overview
Contacts are records of information about the people with whom an organisation interacts with. This section covers all the implementation details and considerations for Contacts.

## Record Types and Page Layouts
No Contact record types are needed for MSIT functionality.

## Security and Sharing
The OWD for Contacts is Controlled by Parent and inherits from the Role and Criteria based sharing rules that apply to the parent Account record.

## Validation Rules
No Contact validation rules are required for MSIT functionality.

## List Views
Make use of the standard list view functionality to build lists of contacts that can be targeted for Stay In Touch requests.

## Custom Tab button
Tab Button “Mass Stay In Touch Request” with multi record selection that takes the user to the Visualforce page where they review and confirm prior to sending the mass email to contacts.

## Workflow
Requirements:
* External User Reviews, Updates, and Submits Changes
* Internal User Notified Of Change

### Workflow Rules
Rule Name | Evaluation Criteria | Rule Criteria | Description | Workflow Action
--- | --- | --- | --- | ---
Stay In Touch – no changes | Evaluate the rule when a record is created, and any time it’s edited to subsequently meet criteria | “Last MSIT Request Result” field equals “No Change” | If the recipient advises no changes, the internal user should be notified by email that no changes were made. | Email Alert - “Mass Stay In Touch - notify Contact Owner no changes made”
Stay In Touch – changes made | Evaluate the rule when a record is created, and any time it’s edited to subsequently meet criteria | “Last MSIT Request Result” field equals “Changed” | If changes occurred as a result of a MSIT request, the internal user should be notified by email. | Email Alert - “Mass Stay In Touch - notify Contact Owner changes made”

### Processes (Process Builder)
The "Mass Stay In Touch" process operates upon creation of a custom Stay In Touch Request record, to send an email to the Contact, create a Task to record the details, and stamp parent Contact fields with current date time and status values.

### Workflow Actions - Email Alerts
Description | From Email Address | Recipients | Email Template
--- | --- | --- | ---
Mass Stay In Touch - notify Contact Owner changes made | Current User's email address | Contact Owner | Stay In Touch – notify changes
Mass Stay In Touch - notify Contact Owner no changes made | Current User's email address | Contact Owner | Stay In Touch – notify no change
Mass Stay In Touch - Send Stay In Touch Request to Contact | Current User's email address | Related Contact: Contact | Mass Stay In Touch - Contact Template - NO NOT DELETE

### Email Templates
The following simple text email templates have been created to
facilitate the MSIT functionality:
* Stay In Touch – notify no change (Folder: Mass Stay In Touch Emails)
* Stay In Touch – notify change (Folder: Mass Stay In Touch Emails)
* Mass Stay In Touch - Contact Template - NO NOT DELETE (Folder: Mass Stay In Touch Emails)

Note: they can be updated by a system admin once installed in the target org.

## Key Design Decisions
In order to facilitate reporting and MSIT List View usage, a small number of MSIT custom fields are needed on the Contact record;
* Last MSIT Request Result (picklist) - Notification workflow to the requesting user (Contact owner) is based on values of this field.
* Last MSIT Sent Datetime
* Last MSIT Response Datetime

### Volume Consideration
Using Apex single emails can be sent to a maximum of 1,000 external email addresses per day based on Greenwich Mean Time (GMT), and 100 emails can be sent per SingleEmailMessage.