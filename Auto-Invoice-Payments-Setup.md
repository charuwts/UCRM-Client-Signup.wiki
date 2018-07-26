If you already have client's in a payment gateway with cards on file it's really simple to get them working with automatic invoice payments in UCRM using this plugin.

Using [`Gateway Customer, Custom Attribute ID`](https://github.com/charuwts/UCRM-Client-Signup/wiki/0-Setup) you just have to assign there gateway Customer ID to the `Gateway Customer` custom field on a client.

For example, for stripe create a custom attribute and name it whatever you'd like, Example: "Stripe Customer ID". Then select Attribute Type "Client". Once the custom attribute is created, you can edit it and find the ID in the url between "custom-attributes" and "edit" /system/other/custom-attributes/**1**/edit

This ID get set on the plug-in using the input field `Gateway Customer, Custom Attribute ID`

You can then edit a client and set the "Stripe Customer ID" to the "Customer ID" found on the customer in Stripe. This ID is automatically set when the signup via the plug-in form. But will need to be manually entered for legacy clients.

_Pro Tip: You could also write a script to import Stripe client ID's into that custom field on your clients if you client emails match your Stripe customer emails._