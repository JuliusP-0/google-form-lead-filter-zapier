# Google form lead filter (Zapier)

A Zap which filters google form responses. Discards temporarily emails, blacklisted email addresses, and obvious spam (which gets added to said blacklist). Scores the remainder, and alerts via slack if graded as HOT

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
