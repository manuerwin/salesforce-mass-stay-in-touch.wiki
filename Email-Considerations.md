Per documentation it's possible using the API or Apex to can send single emails to a maximum of 1,000 external email addresses per day based on Greenwich Mean Time (GMT).

When sending single emails, there is a maximum of 100 emails per SingleEmailMessage, whereas List Views (the current launch mechanism for this functionality) allow up to 200 records at a time.

Note: The email limits don't take unique addresses into account. For example, if you have johndoe@example.com in your email 10 times, that counts as 10 against the limit.

Area | Single Email | Mass Email | Comments |
--- | ---           | ---        | ---
Max \# of emails | 100 email addresses per email | 250 record ids per email | Mass email handles the 200 records from List View, however may be able to cater for this with a standard set controller if more than 100 chosen. |
Change stay in touch note | User can change this on the Visualforce page, although a bit more work for the html version | User cannot change on page, would need to change email template | User being able to change on the page is best.

Fastest and more maintainable solution is to use an email template as it provides configuration solution for html and plain text, however user experience is really important.

Also per documentation, the daily limit for emails sent through Workflow Email Alerts is 1,000 per standard Salesforce license per organization. The overall organization limit is 2,000,000. This limit applies to emails sent through email alerts in workflow rules, approval processes, flows, processes, or the REST API.