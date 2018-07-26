## Plugin Configuration

![Client Signup Config](https://s3.amazonaws.com/shared-charuwts/images/UCRM_Client_Signup_Plugin_config_full.png)

`Execution Period`

Recommended to be set at 12 hours. "Executing" the plugin checks for unpaid invoices and charges the client. See Charuwts, LLC [Privacy Policy](https://www.charuwts.com/privacy-policy) and [Terms and Conditions](https://www.charuwts.com/terms-and-conditions) for more info.

`Plugin Subscription ID`

This is provided in your order confirmation from Charuwts, LLC. The card you provided will be charged based on plugin usage. See: https://github.com/charuwts/UCRM-Client-Signup/wiki/0-Setup for more details.

`Plugin Unique Key`

This is provided in your order confirmation from Charuwts, LLC.

`Plugin Domain`

Enter as you provided it at purchase. This is also listed in your order confirmation email.

`Gateway Customer, Custom Attribute ID`

Required to charge customer card on file when invoice is due. If this custom attribute is not set on a client the client will not be automatically charged. The field value is set when a client signs up or can be done manually for legacy clients. To create a custom attribute visit -> system/other/custom-attributes 

`Stripe Secret Key`

This is your Stripe API Secret Key. Make sure, you use LIVE credentials on production. https://stripe.com/docs/keys#api-keys 

Also Note: These currencies supported by UCRM are not supported by Stripe [VEF, GHC, TVD, LVL, TRL, LTL, CUP, GGP, IMP, JEP, SYP, IRR, OMR, BYN, KPW, ZWD]

`Stripe Public Key`

Make sure, you use LIVE credentials on production.

`Stripe Endpoint Secret`

This plugin uses stripe webhook signatures to validate payloads. https://stripe.com/docs/webhooks/signatures

**Note: The following are displayed at the top of every signup step.** 

`Logo URL`

Displayed above form.

`Form Title`

Displayed below logo before form description

`Form Description`

Displayed below logo before the form. (Can contain HTML)

**Completion text is only shown after signup has been successfully completed.**

`Completion Text`

Text shown upon signup completion. (Text Only) - Defaults To: Thank you for signing up! You will receive an invitation to access your account upon approval.



## Plugin Features

### Step 1 - Account Details

The first step in the signup process is an account form. This requests the customer to fill in First Name, Last Name, Email, Phone Number, Street Address, City, ZIP. Country will use default organization settings.

The email is used also for the client username.

A contact for the client is created also using the Email and Phone number, and the name of the contact is the first and last name combined. By default this contact is set to be billing and general contact.

![Client Signup User](https://s3.amazonaws.com/shared-charuwts/images/client_signup_user.png)

### Step 2 - Select Service Plan

The second step is a list of service plans and periods, only one can be selected.

![Client Signup Services](https://s3.amazonaws.com/shared-charuwts/images/client_signup_services.png)

![Client Signup Service Selected](https://s3.amazonaws.com/shared-charuwts/images/client_signup_service_selected.png)

### Step 3 - Provide payment information

The last step shows a summary of their data, and the titles of the summaries can be used to go back and edit that data. There is also a field to enter Credit Card information, this will be stored on the payment gateway for future payments but does not charge them initially.

![Client Signup Payment](https://s3.amazonaws.com/shared-charuwts/images/client_signup_payment.png)

![Client Signup Payment](https://s3.amazonaws.com/shared-charuwts/images/client_signup_complete.png)

[Continue to Processing](https://github.com/charuwts/UCRM-Client-Signup/wiki/2-Processing)