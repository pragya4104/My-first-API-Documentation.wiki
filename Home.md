**This is the documentation of the Stripe API-Balance functionality**

#Introduction [What is Stripe, Whats this Stripe API all about? What is this API used for?]

Stripe is a financial services and software as a service company (Saas) that provides a platform for businesses to accept online payments, manage revenue and automate financial processes. They are essentially an infrastructure for businesses to handle their finances on the internet.

The Stripe API is the core tool that allows businesses to integrate Stripe's functionalities into their applications and websites.Stripe utilizes a RESTful API structure.To ensure security, the API uses two sets of keys:a publishable key for the client side and a secret key for the server side.The API offers a test mode that lets you experiment and build your interaction without affecting real transactions.The API offers a wide range of functionalities including-
* Accepting various payment methods
* Creating customers and managing their information
* Handling charges, refunds and disputes etc.

## How to connect to the API
To connect to the Stripe API, you need to use the url-https://api.stripe.com/
You also need to register for an account on stripe.com to get  full access.

### How to Authenticate to the Stripe API
Follow the below steps-
1. Login to Stripe
2. Search for 'API keys'
3. Open the Developers>API keys
4. Find "Secret keys"
5. Copy the key
6. In postman navigate to -environments 
7. Create a new environment and define a new variable called- "Secret Key"
8. Paste the Secret key value here
The above step creates a new environment to be used for the API
9. In Postman , go to collections , click on Stripe API and click on Authorization , choose the type-Bearer Token and put the token into the Token input box ( as shown below in the image) 
<img width="948" alt="image" src="https://github.com/pragya4104/My-first-API-Documentation/assets/76405919/ac52c6d8-3020-43c0-858b-dd97c725750d">

#### Request and Response of the Stripe API-'Balance' functionality
The functionality that we are creating the document for is called 'Balance'.As a developer using the stripe API one can-Check the balance on Credit card

**REQUEST-**
GET operation
The only possible operation is the GET operation in this functionality
End-point for this operation is-{{baseUrl}}/v1/balance

**RESPONSE-**
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "inr",
            "source_types": {
                "card": 0
            }
        }
    ]
}

##### Parameters-
When we use the parameter-Parameter 1 then the below response is obtained

**PARAMETER-Parameter 1**
****RESPONSE-****
{
    "error": {
        "code": "parameter_unknown",
        "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
        "message": "Received unknown parameter: Parameter 1",
        "param": "Parameter 1",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_wTwL7XqpNnDzl6?t=1711392981",
        "type": "invalid_request_error"
    }
}

                                                               END OF DOCUMENT 
