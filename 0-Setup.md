### Setup

Once the plug-in is installed, you have the option to add your payment gateway information, you should check "no" to collect payment information if you will not be utilizing the gateway feature. Currently Stripe is the only option which requires a Secret Key, a Public Key.

You must create a custom attribute by going to **system/other/custom-attributes** and then provide the attribute ID to the plug-in settings in the field `Gateway Customer, Custom Attribute ID` The ID is a number and [more details can be found on setting up Auto Invoice Payments.](https://github.com/charuwts/UCRM-Client-Signup/wiki/Auto-Invoice-Payments-Setup)

In some rare cases, the Public Plugin URL provided by UCRM is not accurate. So there is a field for `Public Plugin URL`, copy the full public URL https:example.com:80/_plugins/ucrm-client-signup-plugin/public.php into the field, replacing example.com with your domain and 80 with the port you're using. If this does not work, try without the port included.

You may optionally select an Execution Period to enable the plug-in to check for unpaid invoices. If an invoice is due and unpaid and the `Gateway Customer, Custom Attribute ID` attribute is set on the client then it will automatically charge the client.

See [Auto Invoice Payments Setup](https://github.com/charuwts/UCRM-Client-Signup/wiki/Auto-Invoice-Payments-Setup) for more information on how to work with the `Gateway Customer, Custom Attribute ID`

### Management

The plug-in generates a service via the API so it will be set as "Prepared".

"Active from" and "Invoicing From" are set to one month after the signup date. You will need to edit the service and change these dates to accurately begin whenever you want the client to start getting invoices. 

You will also still need to send the invitation to a client manually if you want them to have access to the client area.

Service plans that have been set to "Display" will be listed as an option during the signup process. This is set on the plugin admin admin "services" page.

[Continue to How It Works](https://github.com/charuwts/UCRM-Client-Signup/wiki/1-How-It-Works)
