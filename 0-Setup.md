Once the plugin is installed, you must add your payment gateway information to enable the plugin. Currently Stripe is the only option which requires a Secret Key, a Public Key, and an Endpoint Secret.

You must create a custom attribute by going to **system/other/custom-attributes** and then provide the attribute ID to the plug-in settings in the field `Gateway Customer, Custom Attribute ID`

You may optionally select an Execution Period to enable the plugin to check for unpaid invoices. If an invoice is due and unpaid and the `Gateway Customer, Custom Attribute ID` attribute is set on the client then it will automatically charge the client.

[Continue to How It Works](https://github.com/charuwts/UCRM-Client-Signup/wiki/1-How-It-Works)