### Setup

Once the plug-in is installed, you must add your payment gateway information to enable the plug-in. Currently Stripe is the only option which requires a Secret Key, a Public Key, and an Endpoint Secret.

You must set your **Subscription ID** provided in your order confirmation. This subscription will be notified of signups and invoice payments. Only the subscription ID, Client ID's, Service ID's and Invoice ID's are sent for verifying usage, no other order or client information is collected. Our server is pinged with the Subscription ID and it increments your usage counter for signups or invoice payments, that's it. Your **Subscription ID** is private, do not share it with anyone except Charuwts, LLC via our [contact form](https://www.charuwts.com/contact). _Your data is still secure with you, these ID's do not give Charuwts, LLC access to any of your data, they are stored so that in the event you want to verify usage amounts we have data you can compare against._

You will also enter a Plugin Unique Key with the domain you provided upon purchase. Both will be listed in your order confirmation.

You must create a custom attribute by going to **system/other/custom-attributes** and then provide the attribute ID to the plug-in settings in the field `Gateway Customer, Custom Attribute ID`

You may optionally select an Execution Period to enable the plug-in to check for unpaid invoices. If an invoice is due and unpaid and the `Gateway Customer, Custom Attribute ID` attribute is set on the client then it will automatically charge the client.

### Management

The plug-in generates a service via the API so it will be set as "Prepared".

"Active from" and "Invoicing From" are set to one month after the signup date. You will need to edit the service and change these dates to accurately begin whenever you want the client to start getting invoices. 

You will also still need to send the invitation to a client manually if you want them to have access to the client area.

Any service plans that are enabled will be listed as an option during the signup process. Depending on UCRM plug-in capabilities that are granted in later versions of UCRM this may become more flexible.  

[Continue to How It Works](https://github.com/charuwts/UCRM-Client-Signup/wiki/1-How-It-Works)
