# Volunteer Thank-You Automation

Automatically sends a thank-you email the moment someone submits a
volunteer sign-up form — no manual work needed.

## What it does
When someone fills out a volunteer sign-up form, their response is saved to
a Google Sheet, and within seconds they automatically receive a personalized
thank-you email. No one has to check the form or send the email by hand.

## How I built it
- A Google Form for volunteers to sign up (name + email)
- A linked Google Sheet that collects every response
- A short Google Apps Script that runs automatically on every new form
  submission and sends the email through Gmail

I originally set this up with Zapier, but it required granting a
third-party company broad access to my Google account just to see which
spreadsheet to watch. Instead, I built it with a short script that runs
entirely inside my own Google account — same result, without handing
standing access to an outside company.

```javascript
function sendThankYou(e) {
  var row = e.values; // [Timestamp, name, email]
  var name = row[1];
  var email = row[2];

  var subject = "Thank you for signing up to volunteer!";
  var body = "Hi " + name + ",\n\n" +
             "Thank you so much for signing up to volunteer! We're excited to have you.\n\n" +
             "We'll be in touch soon with more details.\n\n" +
             "Best,\nThe Team";

  GmailApp.sendEmail(email, subject, body);
}
```

The script is triggered by an "On form submit" event tied to the spreadsheet,
so it fires automatically — no scheduling or manual runs needed.

## Who it helps
A small nonprofit or volunteer coordinator who doesn't have time to
personally respond to every sign-up. This handles the first response
automatically, so no one falls through the cracks while the coordinator
catches up.

## What I'd add next
Also notify the coordinator by email whenever someone new signs up, and
personalize the thank-you email further with actual event details instead
of a generic message.

## Screenshots
- The Apps Script code and trigger setup
- The thank-you email that was actually received after a real form submission
