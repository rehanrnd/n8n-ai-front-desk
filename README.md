# AI front desk demo (n8n)

A chat receptionist for a fictional HVAC company. `chat-receptionist.json` talks to the customer and calls a tool; `lead-intake.json` receives the summary, logs it in a data table and emails the owner.

![flow](flow.png)

## Import

1. In n8n: Workflows, then Import from File, and pick the JSON.
2. Add your own credentials to the nodes. None are included.
3. Replace the example values (email address, table IDs, URLs) with yours.
4. Test with sample data before you activate it.

## Notes

This is a demo. The business is fictional. Point the tool URL in the chat workflow to your own intake webhook, and add authentication before real use.
