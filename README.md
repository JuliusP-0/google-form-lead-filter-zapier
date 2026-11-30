# Google form lead filter (Zapier)

A Zap which filters google form responses. Discards temporarily emails, blacklisted email addresses, and obvious spam (which gets added to said blacklist). Scores the remainder, and alerts via slack if graded 'HOT'

## The issue
When a form is broadcasted to a large enough audience, junk responses are virtually guaranteed. Whether it's simply low quality responses, or genuinely malicious spam. Manual sorting is a slow time waste, with a non-negligible risk of error enough with steps into the drudgery.

## How it fixes the issue:
1. Trigger: new Google Form response
2. Stops if the email domain is temporary/disposable
3. Stops if the email is on the blacklist
4. ChatGPT spam check on the response -> blacklists and stops if spam
5. ChatGPT scores response as a structured output (score, grade, brief explanation)
6. Appends structured row to Leads sheet
7. Sends Slack alert if grade is 'Hot'

## Error Handling
ChatGPT failures write to a separate error log sheet.

## Tools
Zapier, Google Forms, Google Sheets, OpenAI, Slack

## Screenshots
![test](./screenshots/Zap%20workflow%20cropped.png)
![test](./screenshots/lead%20alert.png)
![test](./screenshots/leads%20row.png)

## Notes
Used Paths rather than Filters in the temporary mail check and hot lead check as it's foreseeable that one may want the unused complementary path to have a routine/handler of its own, rather than straight to break.
