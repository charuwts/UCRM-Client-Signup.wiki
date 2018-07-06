# Behind the scenes Processing

## How the plugin handles payments

Set execution period to process payments automatically. There are three conditions for a payment to take place; 

- Customer must have a `Gateway Customer, Custom Attribute ID` set
- The Customer has an unpaid invoice
- The unpaid invoice is due

If all three of these conditions are met when the plugin is executed it will charge the customer via the saved card info on the payment gateway and notify UCRM of the payment if successful.