# About this document
This document describes how to integrate the .NET SDK into your solution.
# Integrations steps
**Step 1: Install SDK NuGet Package**
Install the .NET SDK NuGet Package from your solution or download the .dll file from the GitHub repository.

**Step2: Add Serilog configuration**
After the .NET SDK installation, make sure the following packages are installed. If not, please install them. 
```
<<PackageReference Include="Serilog" Version="2.10.0" />
<PackageReference Include="Serilog.Enrichers.Environment" Version="2.2.0" />
<PackageReference Include="Serilog.Extensions.Logging" Version="3.1.0" />
<PackageReference Include="Serilog.Formatting.Compact" Version="1.1.0" />
<PackageReference Include="Serilog.Settings.Configuration" Version="3.3.0" />
<PackageReference Include="Serilog.Sinks.Async" Version="1.5.0" />
<PackageReference Include="Serilog.Sinks.Console" Version="4.0.1" />
<PackageReference Include="Serilog.Sinks.File" Version="5.0.0" />
```
The next part for configuration of Serilog is to create a JSON file which contains the configuration for Serilog. In this configuration, you can change the path for the file. Also, here you can change the minimum level of logging. In the JSON  file, we have set the Default parameter to “Debug”.
```
{
  "Serilog": {
    "Using": [
      "Serilog.Sinks.Async"
    ],
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Async",
        "Args": {
          "blockWhenFull": true,
          "configure": [
            {
              "Name": "Console"
            },
            {
              "Name": "File",
              "Args": {
                "formatter": "Serilog.Formatting.Json.JsonFormatter, Serilog",
                "path": "./logs/$APPLICATIONNAME.$HOSTNAME.json",
                "rollOnFileSizeLimit": true,
                "rollingInterval": "Day",
                "fileSizeLimitBytes": "1053696",
                "shared": true,
                "retainedFileCountLimit": 7
              }
            }
          ]
        }
      }
    ],
    "Properties": {
      "ApplicationName": "$APPLICATIONNAME"
    }
  }
}


```
You, also, need to create an instance of LoggingConfiguration class which is provided by the SDK. In your program class, you must initiate the constructor of the class. For example, see the following
```
LoggingConfiguration loggingConfiguration = new LoggingConfiguration(
    YourServiceCollection,
    @"YourSerilogConfigJsonPath",
    "YourApplicationName");

```

Here, we have created an instance of the LoggingConfiguration class. The parameters of the constructor, in order, are the following:

- serviceCollection – the application service collection
- jsonLoggingPath – the path to above created JSON file
- applicationName – the name of the application

**STEP 3: Add SDK Configuration**

As a merchant you need to send to the gateway some mandatory properties like access code, merchant identifier, request sha phrase, response sha phrase and sha type. We have created a method which helps you to globalize those properties.

To use that method, first step is to create a JSON file which has the structure from the following table 
```
{
  "SdkConfiguration": {
    "Environment": "Test",
    "AccessCode": "YourAccessCode",
    "MerchantIdentifier": "YourMerchantIdentifier",
    "RequestShaPhrase": "YourRequestShaPhrase",
    "ResponseShaPhrase": "YourResponseShaPhrase",
    "ShaType": "YourShaType"
  }
}

```
If you want integration with Apple Pay, you should use the structure as follows:
```
{
  "SdkConfiguration": {
    "Environment": "Test",
    "AccessCode": "YourAccessCode",
    "MerchantIdentifier": "YourMerchantIdentifier",
    "RequestShaPhrase": "YourRequestShaPhrase",
    "ResponseShaPhrase": "YourResponseShaPhrase",
    "ShaType": "YourShaType",
    "ApplePay": {
      "AccessCode": "YourAccessCode",
      "MerchantIdentifier": "YourMerchantIdentifier",
      "RequestShaPhrase": "YourRequestShaPhrase",
      "ResponseShaPhrase": "YourResponseShaPhrase",
      "ShaType": "YourShaType",
      "DisplayName": "YourDisplayName",
      "MerchantUid": "YourMerchantUid",
      "DomainName": "YourDomainName"
    }
  }
}

```
After the JSON file is created, you must call the method *SdkConfiguration*. Configure the following parameters: 

- filePath – the path to the above created JSON file
- loggingConfiguration – the logging configuration created at Step2
- applePayConfiguration – this parameter is optional; in case you have integration with Apple Pay you must send the certificate 

```
LoggingConfiguration loggingConfiguration = new LoggingConfiguration(
    YourServiceCollection,
    @"YourSerilogConfigJsonPath",
    "YourApplicationName");

var certificate = new X509Certificate2("YourCertificateFilePath", "YourCertificatePassword");

var serviceProvider = SdkConfiguration
    .Configure(@"YourSdkConfigurationJsonFilePath",
               loggingConfiguration,
               new ApplePayConfiguration(certificate));

```

```
LoggingConfiguration loggingConfiguration = new LoggingConfiguration(
    YourServiceCollection,
    @"YourSerilogConfigJsonPath",
    "YourApplicationName");

var serviceProvider = SdkConfiguration
    .Configure(@"YourSdkConfigurationJsonFilePath",
               loggingConfiguration

```
**Step 4: Apple Pay configuration**

For Apple Pay Configuration, you need to create a folder called *Configuration* which contains a .txt file. The file should be called **ApplePayJavascriptTemplate*” and contains the JavaScript Template to retrieve the merchant session. This file is used in the method *GetJavaScriptForApplePayIntegration* provided by the SDK. 

Also, for Apple Pay make sure you use ssl protocol ***Tls12*** on the machine on which SDK is running. 

```
(function($) {
    'use strict';

    /**
     * All of the code for your checkout functionality placed here.
     * should reside in this file.
     */
    var debug = false;
    $(document).ready(function() {
        if (window.ApplePaySession) {
            if (ApplePaySession.canMakePayments) {
                setTimeout(function() {
                    $('.apple_pay_option').removeClass('hide-me')
                }, 2000);
            }
        }
    });

    function initApplePayment(evt) {
        var runningAmount = 5;
        var runningPP = parseFloat(0);
        var runningTotal = function() {
            return parseFloat(runningAmount + runningPP).toFixed(2);
        }
        var shippingOption = "";

        var cart_array = [];
        var x = 0;
        var subtotal = 5;
        var tax_total = 1;
        var shipping_total = 2;
        var discount_total = 3;
        var supported_networks = [SupportedNetworks];

        cart_array[x++] = {
            type: 'final',
            label: 'Subtotal',
            amount: parseFloat(subtotal).toFixed(2)
        };
        cart_array[x++] = {
            type: 'final',
            label: 'Shipping fees',
            amount: parseFloat(shipping_total).toFixed(2)
        };
        if (parseFloat(discount_total) >= 1) {
            cart_array[x++] = {
                type: 'final',
                label: 'Discount',
                amount: parseFloat(discount_total).toFixed(2)
            };
        }
        cart_array[x++] = {
            type: 'final',
            label: 'Tax',
            amount: parseFloat(tax_total).toFixed(2)
        };

        shippingOption = [{
            label: 'Standard Shipping',
            amount: getShippingCosts('domestic_std', true),
            detail: '3-5 days',
            identifier: 'domestic_std'
        }, {
            label: 'Expedited Shipping',
            amount: getShippingCosts('domestic_exp', false),
            detail: '1-3 days',
            identifier: 'domestic_exp'
        }];

        function getShippingCosts(shippingIdentifier, updateRunningPP) {
            var shippingCost = 0;

            switch (shippingIdentifier) {
                case 'domestic_std':
                    shippingCost = 0;
                    break;
                case 'domestic_exp':
                    shippingCost = 0;
                    break;
                case 'international':
                    shippingCost = 0;
                    break;
                default:
                    shippingCost = 0;
            }

            if (updateRunningPP == true) {
                runningPP = shippingCost;
            }

            return shippingCost;

        }
        var paymentRequest = {
            currencyCode: '[CurrencyCode]',
            countryCode: '[CountryCode]',
            //requiredShippingContactFields: ['postalAddress'],
            lineItems: cart_array,
            total: {
                label: '[DisplayName]',
                amount: runningTotal()
            },
            supportedNetworks: supported_networks,
            [SupportedCountries]
            merchantCapabilities: ['supports3DS']
        };

        var session = new ApplePaySession(5, paymentRequest);

        // Merchant Validation
        session.onvalidatemerchant = function(event) {
            var promise = performValidation(event.validationURL);
            promise.then(
                function(merchantSession) {
                    session.completeMerchantValidation(merchantSession);
                }
            );
        }

        function performValidation(apple_url) {
            return new Promise(
                function(resolve, reject) {
                    $.ajax({
                        url: '[AjaxSessionValidationUrl]',
                        type: 'POST',
                        data: {
                            url: apple_url
                        },
                        success: function(data) {
                            if (!data) {
                                reject;
                            } else {
                                resolve(data);
                            }
                        },
                        error: function() {
                            reject;
                        }
                    })
                }
            );
        }

        session.onpaymentauthorized = function(event) {
            var promise = sendPaymentToken(event.payment.token);
            promise.then(
                function(success) {
                    var status;
                    if (success) {
                        document.getElementById("applePay").style.display = "none";
                        status = ApplePaySession.STATUS_SUCCESS;
                        sendPaymentToAps(event.payment.token);
                    } else {
                        status = ApplePaySession.STATUS_FAILURE;
                    }

                    session.completePayment(status);
                }
            );
        }

        function sendPaymentToken(paymentToken) {
            return new Promise(
                function(resolve, reject) {
                    resolve(true);
                }
            );
        }

        function sendPaymentToAps(inputData) {
            $.ajax({
                url: '[AjaxCommandUrl]',
                type: 'POST',
                data: {"data":inputData},
                success: function(data) {
                    if (!data) {
                        reject;
                    } else {
                        data = JSON.parse(data);
                        resolve(data);
                    }
                },
                error: function() {
                    reject;
                }
            })
        }

        session.oncancel = function(event) {
            //collect the data if you want to track the ApplePay events
        }

        session.begin();
    }
    $(document.body).on(
        'click',
        '#applePay',
        function(evt) {
            initApplePayment(evt);
        }
    );

})(jQuery);


```



# Payment flow
We can see a high-level diagram with the systems that are involved in the payment flow:

<img width="415" alt="image" src="https://github.com/kdevjanr/slate/assets/124570493/eab6632c-eec7-4ed2-820c-89b9bc516be6">


In the diagram (Figure 1.8.), the Merchant will call the SDK in the following situation:

- Make an API call to the APS through the APS SDK for completing the payment process.
- Get the HTML Forms necessary to initiate one payment integration (redirect, standard iframe checkout or custom checkout).
- Validate the webhook notification and signature sent by the payment gateway.


1. # <a name="_toc121823218"></a><a name="_toc125026526"></a>**Maintenance Operations**
All maintenance operations provided by the .NET SDK can be found in IMaintenanceOperations interface. 
## <a name="_toc121823219"></a><a name="_toc125026527"></a>4.1. Capture
An operation that allows the Merchant to capture the authorized amount of a payment. For more details, regarding parameters refer [Capture Operation](https://paymentservices-reference.payfort.com/docs/api/build/index.html#capture-operation)

|<p>var captureRequestCommand = new CaptureRequestCommand()</p><p>{</p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Amount = YourAmount,</p><p>`    `Currency = "YourCurrency",</p><p>`    `Language = "YourLanguage"</p><p>};</p><p></p><p>MaintenanceOperations operations = new();</p><p>var response = await operations.CaptureAsync(captureRequestCommand);</p>|
| :- |
# ***Table 4.1. Capture operation***
## <a name="_toc125026528"></a>4.2 Refund	
An operation that returns the entire amount of a transaction, or returns part of it, after a successful capture operation is done. For more details regarding parameters refer: [Refund Operation](https://paymentservices-reference.payfort.com/docs/api/build/index.html#refund-operation)

|<p><a name="ole_link2"></a>var refundRequestCommand= new RefundRequestCommand()</p><p>{</p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Amount = YourAmount,</p><p>`    `Currency = "YourCurrency",</p><p>`    `Language = "YourLanguage"</p><p>};</p><p></p><p>MaintenanceOperations operations = new();</p><p>var response = await operations.RefundAsync(refundRequestCommand);</p>|
| :- |
# ***Table 4.2. Refund operation***
## <a name="_toc121823221"></a><a name="_toc125026529"></a>4.3. Void
An operation that allows you to cancel the authorized amount after you have sent a successful authorize request. For more details, [Void Operation](https://paymentservices-reference.payfort.com/docs/api/build/index.html#void-authorization-operation). 

|<p>var voidRequestCommand = new VoidRequestCommand()</p><p>{</p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Language = "YourLanguage"</p><p>};</p><p></p><p>MaintenanceOperations operations = new();</p><p>var response = await operations.VoidAsync(voidRequestCommand);</p>|
| :- |
# ***Table 4.3. Void operation***

## <a name="_toc121823222"></a><a name="_toc125026530"></a>4.4. Check Status
In case you need to verify the status of a transaction in progress you can do by using the Check Status method. For more details, [Check Status Operation](https://paymentservices-reference.payfort.com/docs/api/build/index.html#check-status)

|<p><a name="ole_link4"></a>var checkStatusRequestCommand = new <a name="ole_link3"></a>CheckStatusRequestCommand()</p><p>{</p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Language = "YourLanguage"</p><p>};</p><p></p><p>MaintenanceOperations operations = new();</p><p>var response = await operations.CheckStatusAsync(checkStatusRequestCommand);</p>|
| :- |
# ***Table 4.4. Check Status operation***

1. # <a name="_toc121823223"></a><a name="_toc125026531"></a>**Integration Channels**
## <a name="_toc121823224"></a><a name="_toc125026532"></a>5.1. Redirect
The method which returns the form post which needs to be added in the html page, is called ***GetHtmlForRedirectIntegration.*** This method is found in the IHtmlProvider interface. This method can be used for Authorization or for Purchase command. For example, see the code (Table 5.1.).

|<p>HtmlProvider provider = new();</p><p>AuthorizeRequestCommand command = new()</p><p>{</p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Language = "YourLanguage",</p><p>`    `Amount = YourAmount,</p><p>`    `Currency = "YourCurrency",</p><p>`    `CustomerEmail = "YourCustomerEmail",</p><p>`    `ReturnUrl = @"YourReturnUrl",</p><p>`    `Description = "YourOrderDescription",</p><p>`    `CustomerName = "YourCustomerName"</p><p>};</p><p></p><p>var redirectFormPost = provider.GetHtmlForRedirectIntegration(command);</p>|
| :- |
# ***Table 5.1. Get Html form post for redirect***
# In this example, we have created an instance of HtmlProvider and AuthorizeRequestCommand object. We call the method with the command, and we get a string which contains the HTML for form post.
# If the return URL is not set in the back office, you need to send it in the request command.
### <a name="_toc121823225"></a><a name="_toc125026533"></a>5.1.2. Installments
To work with installments, you must send the installments property in the request command, besides the other properties (Table 5.2.). If the return URL is not set in the back office, you need to send it in the request command. Other installment types other than standalone.

|<p>HtmlProvider provider = new();</p><p>PurchaseRequestCommand command = new()</p><p>{</p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Language = "YourLanguage",</p><p>`    `Amount = YourAmount,</p><p>`    `Currency = "YourCurrency",</p><p>`    `CustomerEmail = "YourCustomerEmail",</p><p>`    `ReturnUrl = @"YourReturnUrl",</p><p>`    `Description = "YourOrderDescription",</p><p>`    `CustomerName = "YourCustomerName",</p><p>`    `Installments = "STANDALONE",</p><p>};</p><p></p><p>var redirectFormPost = provider.GetHtmlForRedirectIntegration(command);</p>|
| :- |
# ***Table 5.2. Get Html form post for redirect with installments***
##
## <a name="_toc121823226"></a><a name="_toc125026534"></a>5.2. Standard Checkout
### <a name="_toc121823227"></a><a name="_toc125026535"></a>5.2.1. Tokenization and payment
For standard checkout, do the following:

1. Get the tokenization form post with iframe. The .NET SDK provides a method called ***GetHtmlTokenizationForStandardIframeIntegration.*** This method returns a string which contains the form post with an iframe. This method is found in the IHtmlProvider interface.

|<p>TokenizationRequestCommand command = new()</p><p>{ </p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Language = "YourLanguage",</p><p>`    `ReturnUrl = @"YourReturnUrl",</p><p>};</p><p></p><p>var redirectFormPost = \_htmlProvider</p><p>     .GetHtmlTokenizationForStandardIframeIntegration(command);</p>|
| :- |
# ***Table 5.3. Get Html form post for standard checkout with iframe***
1. # After the tokenization step, when you receive the response, you need to validate it, to see if everything is as expected. To do that, you can use the method ***ValidateRequest*** which is part of INotificationValidator interface. 
1. # If the result is valid, you can continue and make an operation. From the response you need to get the created token and send it when you make the request. Below is an example of the operation purchase (Table 5.4.).

|<p>var request = ValidateRequest(out var result);</p><p></p><p>if (result.IsValid)</p><p>{</p><p>`    `var purchaseCommand = new PurchaseRequestCommand()</p><p>`    `{</p><p>`        `MerchantReference = "YourMerchantReference",</p><p>`        `Amount = YourAmount,</p><p>`        `Currency = "YourCurrency",</p><p>`        `TokenName = result.RequestData["tokenName"],</p><p>`        `CustomerEmail = "YourCustomerEmail",        </p><p>`        `Language = "YourLanguage",</p><p>`        `ReturnUrl = @"YourReturnUrl",</p><p>`        `PhoneNumber = YourCustomerPhoneNumber",</p><p>`        `Description = "YourDescription",</p><p>`        `CustomerName = "YourCustomerName"</p><p>`    `};</p><p></p><p>`    `MaintenanceOperations operations = new();</p><p>`    `var response = await operations.PurchaseAsync(purchaseCommand);</p><p>}</p>|
| :- |
# ***Table 5.4. Operation Purchase on standard checkout***
1. # To be able to close the opened iframe from standard checkout, check [chapter 8, 3DS Modal](#_8._3ds_modal). There is a method which returns different codes which helps you to close the iframe.
### <a name="_toc121823228"></a><a name="_toc125026536"></a>5.2.2. Installments
In tokenization part for installments, you should send mandatory properties like currency, amount, and installments, besides the other properties needed for tokenization. See the following example for tokenization with installments.

|<p>TokenizationRequestCommand command = new()</p><p>{ </p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Language = "YourLanguage",</p><p>`    `ReturnUrl = @"YourReturnUrl",</p><p>`    `Installments = "STANDALONE",</p><p>`    `Amount = YourAmount,</p><p>`    `Currency = "YourCurrency",</p><p>};</p><p></p><p>var redirectFormPost = \_htmlProvider</p><p>     .GetHtmlTokenizationForStandardIframeIntegration(command);</p>|
| :- |
# ***Table 5.3. Get Html form post for standard checkout installments with iframe***
For installments you need to send the following properties: Installments, PlanCode, IssuerCode. The last two properties you can get them from the tokenization response. Installments property should be set to “YES” in this case (Table 5.5.). For installments, also, you need the validation of the request using the method “***ValidateRequest***” from INotificationValidator interface.

|<p>var request = ValidateRequest(out var result);</p><p></p><p>if (result.IsValid)</p><p>{</p><p>`    `var purchaseCommand = new PurchaseRequestCommand()</p><p>`    `{</p><p>`        `MerchantReference = "YourMerchantReference",</p><p>`        `Amount = YourAmount,</p><p>`        `Currency = "YourCurrency",</p><p>`        `TokenName = result.RequestData["tokenName"],</p><p>`        `CustomerEmail = "YourCustomerEmail",        </p><p>`        `Language = "YourLanguage",</p><p>`        `ReturnUrl = @"YourReturnUrl",</p><p>`        `Installments = "YES",</p><p>`        `PlanCode = <a name="ole_link5"></a>result.RequestData["plan\_code"],</p><p>`        `IssuerCode = result.RequestData["issuer\_code"],    </p><p>`    `};</p><p></p><p>`    `MaintenanceOperations operations = new();</p><p>`    `var response = await operations.PurchaseAsync(purchaseCommand);</p><p>}</p>|
| :- |
# ***Table 5.5. Operation Purchase on standard checkout with installments***

## <a name="_toc121823229"></a><a name="_toc125026537"></a>5.3. Custom Checkout
### <a name="_toc121823230"></a><a name="_toc125026538"></a>5.3.1. Tokenization
For custom checkout the first step is to get the tokenization form post. The .NET SDK provides a method called ***GetHtmlTokenizationForCustomIntegration.*** This method is found in the IHtmlProvider interface. This method returns a string which contains the form post with fields for credit card details displayed. This fields can be customized after receiving the form post. 

|<p>TokenizationRequestCommand command = new()</p><p>{ </p><p>`    `MerchantReference = "YourMerchantReference",</p><p>`    `Language = "YourLanguage",</p><p>`    `ReturnUrl = @"YourReturnUrl",</p><p>};</p><p></p><p>var redirectFormPost = \_htmlProvider</p><p>    .GetHtmlTokenizationForCustomIntegration(command);</p>|
| :- |
# ***Table 5.6. Get Html form post for custom checkout***
After the tokenization step, when you receive the response, you need to validate it, to see if everything is as expected. To do that, you can use the method ValidateRequest which is part of INotificationValidator interface. If the result is valid, you can continue and make an operation. From the response you need to get the created token and send it when you make the request. In the following image is an example of the operation purchase (Table 5.7.).

|<p>var request = ValidateRequest(out var result);</p><p></p><p>if (result.IsValid)</p><p>{</p><p>`    `var authorizeCommand = new AuthorizeRequestCommand()</p><p>`    `{</p><p>`        `MerchantReference = "YourMerchantReference",</p><p>`        `Amount = YourAmount,</p><p>`        `Currency = "YourCurrency",</p><p>`        `TokenName = result.RequestData["tokenName"],</p><p>`        `CustomerEmail = "YourCustomerEmail",        </p><p>`        `Language = "YourLanguage",</p><p>`        `ReturnUrl = @"YourReturnUrl",</p><p>`        `PhoneNumber = YourCustomerPhoneNumber",</p><p>`        `Description = "YourDescription",</p><p>`        `CustomerIp = "172.254.12.5",</p><p>`        `CustomerName = "YourCustomerName"</p><p>`    `};</p><p></p><p>`    `MaintenanceOperations operations = new();</p><p>`    `var response = await operations.AuthorizeAsync(authorizeCommand);</p><p>}</p>|
| :- |
# ***Table 5.7. Operation Authorize on custom checkout***
### <a name="_toc121823231"></a><a name="_toc125026539"></a>5.3.2. Installments
First step, to work with installments on custom checkout is to call the method ***GetInstallmentsPlansAsync*** which is defined in ***IInstallmentsProviderInterface***. You need to create an instance of ***GetInstallmentsRequestCommand*** with the properties you want to (Table 5.8.). 

|<p>InstallmentsProvider installmentsProvider = new();</p><p>GetInstallmentsRequestCommand installmentsRequestCommand = new()</p><p>{</p><p>`   `Amount = 243000,</p><p>`   `Currency = "AED",</p><p>`   `Language = "en",</p><p>};</p><p>var installmentsPlans = await installmentsProvider</p><p>    .GetInstallmentsPlansAsync(installmentsRequestCommand);</p><p></p><p>TokenizationRequestCommand command = new()</p><p>{</p><p>`   `MerchantReference = "YourMerchantReference",   </p><p>`   `Language = "YourLanguage",</p><p>`   `ReturnUrl = @"YourReturnUrl"</p><p>};</p><p></p><p>var redirectFormPost = \_htmlProvider</p><p>    .GetHtmlTokenizationForCustomIntegration(command);</p>|
| :- |

***Table 5.8. GetInstallmentsPlans method and tokenization***

You can do this step, in tokenization step. The next step is to create a request command instance and send the following parameters for installments: Installments, IssuerCode, PlanCode. The value of Installments property should be “HOSTED”, and the other two parameters you can take them from the installment’s plans explained above. 

For installments, also, create the validation of the request using the method “ValidateRequest” from INotificationValidator interface.

|<p>var request = ValidateRequest(out var result);</p><p></p><p>if (result.IsValid)</p><p>{</p><p>`    `var purchaseCommand = new PurchaseRequestCommand()</p><p>`    `{</p><p>`        `MerchantReference = "YourMerchantReference",</p><p>`        `Amount = YourAmount,</p><p>`        `Currency = "YourCurrency",</p><p>`        `TokenName = result.RequestData["tokenName"],</p><p>`        `CustomerEmail = "YourCustomerEmail",        </p><p>`        `Language = "YourLanguage",</p><p>`        `ReturnUrl = @"YourReturnUrl",</p><p></p><p>`        `Installments = "HOSTED",</p><p>`        `PlanCode = "FromGetInstallmentsPlans",</p><p>`        `IssuerCode = "FromGetInstallmentsPlans"</p><p>`    `};</p><p></p><p>`    `MaintenanceOperations operations = new();</p><p>`    `var response = await operations.PurchaseAsync(purchaseCommand);</p><p>}</p>|
| :- |
# ***Table 5.9. Operation Purchase custom checkout with installments***
\***
# <a name="_toc121823232"></a><a name="_toc125026540"></a>**6 Apple Pay Integration**
## <a name="_toc121823233"></a><a name="_toc125026541"></a>6.1. JavaScript 
To retrieve the merchant session, you need a JavaScript to inject into your html page. The .NET SDK provides you that JavaScript by using the method ***GetJavaScriptForApplePayIntegration*** which is found in IJavaScriptProvider interface. The method returns a string which contains the needed JavaScript to be able to retrieve the merchant session. An example on how to use that method in Table 6.1.

|<p>IJavascriptProvider provider = new JavascriptProvider();</p><p>var javascriptContent = provider.GetJavaScriptForApplePayIntegration(</p><p>`    `"YourAjaxSessionValidationUrl",</p><p>`    `"YourAjaxCommandUrl",</p><p>`    `"YourCountryCode",</p><p>`    `"YourCurrencyCode",</p><p>`    `"YourSupportedNetworkList"</p><p>);</p>|
| :- |

***Table 6.1. GetJavaScriptForApplePayIntegration usage***
# The above method has the following parameters:
- # ajaxSessionValidationUrl – the ajax session validation URL
- # ajaxCommandUrl – the ajax command URL
- # countryCode – the country code
- # currencyCode – the currency code
- # IEnumerable<string> supportedNetworks – the supported networks
- # IEnumerable<string> supportedCountries – this parameter is optional; if you don’t send it, it will not be added in the JavaScript
#
#
## <a name="_toc121823234"></a><a name="_toc125026542"></a>6.2. Retrieve merchant session and payment
To be able to make a Purchase or Authorize request, you need to retrieve the merchant session. The .NET SDK provides a method called ***RetrieveMerchantSessionAsync*** in IApplePayClient interface. An example, on how to use the method is in Table 6.2.

|<p>`  `var client = new ApplePayClient();</p><p>`  `var result = await client.RetrieveMerchantSessionAsync(url);</p>|
| :- |

***Table 6.2. RetrieveMerchantSessionAsync usage***

After the merchant session is retrieved you can make an authorize or purchase request. 

|<p>public async Task<IActionResult> AuthorizeOrPurchase(ApplePayRequestCommand inputData)</p><p>{</p><p>`   `string req = JsonSerializer.Serialize(inputData,</p><p>`        `new JsonSerializerOptions</p><p>`        `{</p><p>`            `DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull</p><p>`        `});</p><p></p><p>`   `var purchaseRequestCommand = new PurchaseRequestCommand()</p><p>`   `{</p><p>`       `MerchantReference = "YourMerchantReference",</p><p>`       `Amount = YourAmount,</p><p>`       `Currency = "YourCurrency",</p><p>`       `CustomerEmail = "YourCustomerEmail",</p><p>`       `Language = "YourLanguage",</p><p>`       `ReturnUrl = "YourReturnUrl"</p><p>`   `};</p><p></p><p>`   `var maintenanceOperation = new MaintenanceOperations();</p><p></p><p>`   `var response = await maintenanceOperation.PurchaseAsync(purchaseRequestCommand, inputData);</p><p></p><p>`   `return this.Json(JsonSerializer.Serialize(response,</p><p>`       `new JsonSerializerOptions</p><p>`       `{</p><p>`           `DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull</p><p>`       `}));</p><p>}</p>|
| :- |

***Table 6.3. Purchase request on Apple Pay***


# <a name="_toc121823235"></a><a name="_toc125026543"></a>**7.Trusted Channels**
## <a name="_toc125026544"></a>7.1. MOTO
MOTO channel enables you to process a range of transactions that do not follow the standard online shopping workflow. For example, your customer may want to pay you offline. By sending an order in the post, by calling you, or indeed in a face-to-face transaction. You can process offline transactions using the MOTO channel.

Note that the MOTO (Mobile Order/ Telephone Order) channel allows you to process MOTO transactions through the Amazon Payment Services API only if you have already established a token for your customer’s payment card.

In the table below, Table 7.1. we have created an example of a request with Eci property set to MOTO when creating a AuthorizeRequestCommand object. You need to know the TokenName of the transaction.*** 

|<p>var authorizeCommand = new AuthorizeRequestCommand()</p><p>`    `{</p><p>`        `MerchantReference = "YourMerchantReference",</p><p>`        `Language = "YourLanguage",</p><p>`        `Amount = YourAmount,</p><p>`        `Currency = "YourCurrency",</p><p>`        `CustomerEmail = "YourCustomerEmail",</p><p>`        `ReturnUrl = @"YourReturnUrl",</p><p>`        `TokenName = result.RequestData["tokenName"],</p><p>`        `Eci = "MOTO"</p><p>`    `};</p><p></p><p>`    `MaintenanceOperations operations = new();</p><p>`    `var response = await operations.AuthorizeAsync(authorizeCommand);</p><p></p>|
| :- |
***Table 7.1. MOTO*** 
## <a name="_toc125026545"></a>7.2. Recurring
You can effortlessly configure secure, recurring payments for any defined billing cycle – whether daily, weekly, monthly, or annual. You do so through a workflow that is not much different from the normal checkout process. 

In the table below, Table 7.2. we have created an example of a request with Eci property set to RECURRING when creating a PurchaseRequestCommand object. You need to know the TokenName of the transaction.

|<p>var purchaseCommand = new PurchaseRequestCommand()</p><p>`    `{</p><p>`        `MerchantReference = "YourMerchantReference",</p><p>`        `Language = "YourLanguage",</p><p>`        `Amount = YourAmount,</p><p>`        `Currency = "YourCurrency",</p><p>`        `CustomerEmail = "YourCustomerEmail",</p><p>`        `ReturnUrl = @"YourReturnUrl",</p><p>`        `TokenName = result.RequestData["tokenName"],</p><p>`        `Eci = "RECURRING"</p><p>`    `};</p><p></p><p>`    `MaintenanceOperations operations = new();</p><p>`    `var response = await operations.PurchaseAsync(purchaseCommand);</p><p></p>|
| :- |
***Table 7.2. Recurring***

## <a name="_toc125026546"></a>7.3. Trusted
If you are a PCI-certified merchant, you can collect your customers’ credit card details on your checkout page and store the sensitive payment card data on your server. Read more about PCI compliance here.

PCI-compliant merchants can use the Amazon Payment Services trusted channel to submit payment card details so that Amazon Payment Services can execute transactions using the payment card data. Trusted Channel URLs. 

In the table below, Table 7.3. we have created an example of a request with Eci property set to ECOMMERCE when creating a PurchaseRequestCommand object. 

|<p>var purchaseCommand = new PurchaseRequestCommand()</p><p>`    `{</p><p>`        `MerchantReference = "YourMerchantReference",</p><p>`        `Language = "YourLanguage",</p><p>`        `Amount = YourAmount,</p><p>`        `Currency = "YourCurrency",</p><p>`        `CustomerEmail = "YourCustomerEmail",</p><p>`        `CardNumber = "CustomerCardNumber",</p><p>`        `SecurityCode = "CustomerCardSecurityCode",</p><p>`        `ExpiryDate = "CustomerCardExpiryDate",</p><p>`        `CardHolderName = "CustomerCardHolderName",</p><p>`        `ReturnUrl = @"YourReturnUrl",</p><p>`        `Eci = "ECOMMERCE"</p><p>`    `};</p><p></p><p>`    `MaintenanceOperations operations = new();</p><p>`    `var response = await operations.PurchaseAsync(purchaseCommand);</p><p></p>|
| :- |
***Table 7.3. Trusted channel***
\***

# <a name="_8._3ds_modal"></a><a name="_toc125026547"></a>**8. <a name="_toc121823236"></a>3DS Modal**

The .NET SDK provides you code for handle the 3ds secure part. After calling AuthorizeAsync or PurchaseAsync from IMaintenanceOperations interface, you get the response from the gateway. In the response, you can get the 3DS Secure URL. 

You are able by use the modal provided by the SDK, by calling the method Handle3dsSecure found in IHtmlProvider interface. The method has 3 parameters:

- secure3dsUrl – if not sent, you will only get the JavaScript to close the iframe used in Standard checkout; if sent, you will get the JavaScript to be redirected to the 3ds without using the modal.
- useModal – if set to true, you will get the code for the modal; if set to false you will get the JavaScript to be redirected to the 3ds without using the modal
- standardCheckout – if set to true, you will get the code to close also the open iframe used in Standard checkout; if set to false, you can do it for custom checkout.

The following pictures provides an example how to use the 3ds modal on standard checkout (Table 8.1.) and custom checkout (Table 8.2.). 

|<p>MaintenanceOperations operations = new();</p><p>var response = await operations.PurchaseAsync(purchaseCommand); </p><p>url = ResponseHelper.GetRedirectUrl(response);</p><p></p><p>if (!string.IsNullOrEmpty(response.Secure3dsUrl))</p><p>{</p><p>`   `ViewBag.CloseIframe = \_htmlProvider.Handle3dsSecure(response.Secure3dsUrl, true, true);</p><p></p><p>`   `return View("StandardCheckout", true);</p><p>}</p><p>else</p><p>{</p><p>`   `response.HtmlDecodeProperties().UrlEncodeProperties();</p><p>`   `url = ResponseHelper.GetRedirectUrl(response);</p><p>}</p>|
| :- |

***Table 8.1. Handle 3ds modal on Standard Checkout***

|<p>MaintenanceOperations operations = new();</p><p>var response = await operations.PurchaseAsync(purchaseCommand); </p><p>url = ResponseHelper.GetRedirectUrl(response);</p><p></p><p>if (!string.IsNullOrEmpty(response.Secure3dsUrl))</p><p>{</p><p>`   `ViewBag.CloseIframe = \_htmlProvider.Handle3dsSecure(response.Secure3dsUrl, true);</p><p></p><p>`   `return View("CustomCheckout", true);</p><p>}</p><p>else</p><p>{</p><p>`   `response.HtmlDecodeProperties().UrlEncodeProperties();</p><p>`   `url = ResponseHelper.GetRedirectUrl(response);</p><p>}</p>|
| :- |

***Table 8.2. Handle 3ds modal on Custom Checkout***

In case when secure 3ds is not present and you have to build the redirect URL, please be sure you have special characters in some property, please make sure to encode them to URL encode. Because in some cases, some special characters are not read as they are. In this case, you may have problems with the method **ValidateRequest**. You can check if the request is correctly by using this method, which validates the parameters, creating the signature and verify if the created signature is equal to the signature which is sent.


# <a name="_toc125026548"></a>**9. Webhook notification**
To validate the request received from the payment gateway you have a method called ValidateRequest which you can find in INotificationValidator interface. Above on the example we have explained how to use that method. 

|<p>NotificationValidator notificationValidator = new();</p><p>NotificationValidationResponse result = notificationValidator.Validate(request);</p>|
| :- |

***Table 9.1. Validate usage***

In case the client does not have any internet connection during the payment transaction to see the payment gateway response you can use the method ValidateAsyncNotification which is also in the INotificationValidator interface.

|<p>NotificationValidator notificationValidator = new();</p><p>NotificationValidationResponse result = notificationValidator.ValidateAsyncNotification(request);</p>|
| :- |

***Table 9.2. ValidateAsyncNotification usage***

The methods return a bool IsValid and a dictionary which contains the request data. 


24

2014 – 2023 Amazon Payment Services

![](Aspose.Words.fc69df3f-0ee3-4fff-b8db-5f49865aadfa.007.png)![](Aspose.Words.fc69df3f-0ee3-4fff-b8db-5f49865aadfa.008.png)	
