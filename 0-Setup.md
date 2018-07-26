### Setup

Once the plug-in is installed, you must add your payment gateway information to enable the plug-in. Currently Stripe is the only option which requires a Secret Key, a Public Key, and an Endpoint Secret.

You must set your **Subscription ID** provided in your order confirmation. This subscription will be notified of signups and invoice payments. See Charuwts, LLC [Privacy Policy](https://www.charuwts.com/privacy-policy) and [Terms and Conditions](https://www.charuwts.com/terms-and-conditions) for more info.

You will also enter a Plugin Unique Key with the domain you provided upon purchase. Both will be listed in your order confirmation.

You must create a custom attribute by going to **system/other/custom-attributes** and then provide the attribute ID to the plug-in settings in the field `Gateway Customer, Custom Attribute ID`

You may optionally select an Execution Period to enable the plug-in to check for unpaid invoices. If an invoice is due and unpaid and the `Gateway Customer, Custom Attribute ID` attribute is set on the client then it will automatically charge the client.

See [Auto Invoice Payments Setup](https://github.com/charuwts/UCRM-Client-Signup/wiki/Auto-Invoice-Payments-Setup) for more information on how to work with the `Gateway Customer, Custom Attribute ID`

### Management

The plug-in generates a service via the API so it will be set as "Prepared".

"Active from" and "Invoicing From" are set to one month after the signup date. You will need to edit the service and change these dates to accurately begin whenever you want the client to start getting invoices. 

You will also still need to send the invitation to a client manually if you want them to have access to the client area.

Any service plans that are enabled will be listed as an option during the signup process. Depending on UCRM plug-in capabilities that are granted in later versions of UCRM this may become more flexible.  

[Continue to How It Works](https://github.com/charuwts/UCRM-Client-Signup/wiki/1-How-It-Works)
