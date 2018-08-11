## How the plugin handles payments

Set execution period to process payments automatically. There are three conditions for a payment to take place; 

- Customer must have a `Gateway Customer, Custom Attribute ID` set
- The Customer has an unpaid invoice
- The unpaid invoice is due

If all three of these conditions are met when the plugin is executed it will charge the customer via the saved card info on the payment gateway and notify UCRM of the payment if successful.

_CAUTION: Because this charges a customer based on UCRM invoices, if you have existing Stripe subscriptions setup in UCRM there is the possibility in some cases that a client could be double charged, only use this feature if no other subscriptions are active._

### Logs

If the plugin executes smoothly then the logs will show date and time to execute. 

```
[2018-07-10T23:27:04+00:00][log]  - [#Executed Successfully] 
2.7550990581512 ms
[2018-07-10T23:27:04+00:00][log] - [/Executed Successfully] 
```

If there are any errors in processing or form submission then they will display in the plugin logs. Be sure to take note of these and submit them with support requests if applicable. 

Plugin logs reset on each execution. 