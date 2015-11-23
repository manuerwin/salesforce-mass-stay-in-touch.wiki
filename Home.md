Welcome to the salesforce-mass-stay-in-touch wiki!

**Table of Contents**
* Summary and High Level Requirements
* [Contact](https://github.com/manuerwin/salesforce-mass-stay-in-touch/wiki/Contact)
    * [Email Considerations](https://github.com/manuerwin/salesforce-mass-stay-in-touch/wiki/Email-Considerations)
* [Stay in Touch (Custom)] (https://github.com/manuerwin/salesforce-mass-stay-in-touch/wiki/Stay-In-Touch-(custom))
* [Security and Access, AppExchange, and Delivery](https://github.com/manuerwin/salesforce-mass-stay-in-touch/wiki/Security-and-Access,-AppExchange,-and-Delivery)

# Summary
## Project Overview
Customisable Mass Stay In Touch functionality for Salesforce.

## Why is this being built?
There are no apps (that I could find) on AppExchange that enable configurable/customisable Mass Stay In Touch (MSIT), nor is Salesforce Product Management planning on updating the current functionality anytime soon due to a general 8% response on Stay In Touch requests. The only app with promise is a managed package (Contact Update Request) that only works for single stay in touch functionality. The publisher has been asked if they are considering a mass version, however no response has been received at date of writing.

## Document Purpose
This document will describe the desired high level processes for customisable Mass Stay In Touch functionality and define how these processes will be enabled in Salesforce.  This document will also serve as the basis for setting up and configuring Salesforce per the requirements. As build of the system progresses, certain aspects of
design may evolve and will be reflected in this document as the As-Built solution guide.

# High Level Requirements
## EPIC - Internal User Selects Recipients
The internal user should be able to multi select a list of recipients.

## EPIC - Internal User Adjusts Email Content and Sends
The user should be shown a page where they can enter the email subject and body as well as view the list of fields that will be displayed to the recipient.
Note: the email template will need to be adjusted ahead of time to set the layout of the merged fields as well as detailing the included Contact fields.

They can optionally tick a checkbox to be bcc’d on one of the emails and can optionally tick a checkbox to cause each email to be stored as an activity associated to the relevant Contact. Note: this checkbox should not be shown if a custom setting to always store activities is true.

As standard List View functionality does not specifically restrict results based on “Do Not Contact” Contact attributes, they should be shown text at the top of the page notifying them that Contacts who have indicated they do not wish to be contacted (Email Opt Out) have been excluded.

They should be shown text at the top of the page notifying them that Contacts without emails have also been excluded.

They should be shown the number of contacts who will be emailed.

If possible they should be shown the number of emails left that can be sent based on org governor limits. Note: if the limit has been exceeded, the page should only display a message to that effect, advising the user to check back later and/or contact their system administrator.

The should be shown any error messages that may occur when sending.

## EPIC - External User Reviews Email Message
The recipient should receive an email with the content specified in the email template. The recipient should be able to click links to indicate either that there are no changes to the information, or that they wish to update information.

## EPIC - External User Reviews, Updates, and Submits Changes
If the recipient indicates no changes, they should be shown a web page with a message thanking them for their confirmation of no changes.
If they indicate that changes are needed, they should be shown a web page that enables them to update and submit details, as well as provide an optional message.

## EPIC - Internal User Notified Of Change
If the recipient advises no changes, the internal user should be notified by email that no changes were made. If the recipient submits changes, the internal user should be notified by email that changes were made, including the optional message.

Note: unlike the standard Stay In Touch functionality the internal user is not shown an update screen, rather the email notification suffices to notify that changes were made.
Note: track the changes via either field history or chatter tracking.

# Overview Sequence Diagram
![](https://github.com/manuerwin/salesforce-mass-stay-in-touch/blob/master/MSIT_Sequence.png)