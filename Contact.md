# Contact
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

### Workflow Actions - Email Alerts
Description | From Email Address | Recipients | Email Template
--- | --- | --- | ---
Mass Stay In Touch - notify Contact Owner changes made | Current User's email address | Contact Owner | Stay In Touch – notify changes
Mass Stay In Touch - notify Contact Owner no changes made | Current User's email address | Contact Owner | Stay In Touch – notify no change

### Email Templates
The following simple text email templates have been created to
facilitate the MSIT functionality:
* Stay In Touch – notify no change (Folder: Mass Stay In Touch Emails)
* Stay In Touch – notify change (Folder: Mass Stay In Touch Emails)

Note: they can be updated by a system admin once installed in the target org.

## Key Design Decisions
In order to facilitate reporting and MSIT List View usage, a small number of MSIT custom fields are needed on the Contact record;
* Last MSIT Request Result (picklist) - Notification workflow to the requesting user is based on values of this field.
* ~~Last MSIT Sent Datetime~~
* ~~Last MSIT Response Datetime~~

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
* send the emails;
* provide errors back to the internal user;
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

### Volume Consideration
Using Apex single emails can be sent to a maximum of 1,000 external email addresses per day based on Greenwich Mean Time (GMT), and 100 emails can be sent per SingleEmailMessage.