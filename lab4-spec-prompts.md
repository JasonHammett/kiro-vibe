
Spec Prompt:

```
Build a shopping assistant chatbot service based on Strands Agents SDK, with Bedrock Nova Pro as the underlying LLM.
Use the environment variable to specify AWS credential for Nova Pro access, including access key, secret key, and optional session token. 

Build the chatbot service with Python based Strands Agents SDK and Bedrock Nova Pro as the underlying LLM, as well as a HTTP server for API request from frontend popup chatbot. 
Use environment variable to specify AWS credential for Bedrock Nova Pro access, including access key, secret key, and optional session token. Another option is to use Bedrock API key with environment variable AWS_BEARER_TOKEN_BEDROCK.
The chatbot service should be an independent service to backend, but with API integration to interact with backend functions. 
```


# Create / Update .env file

.env file
```
AWS_ACCESS_KEY_ID=xxxxxxx
AWS_SECRET_ACCESS_KEY=yyyyyyy
AWS_SESSION_TOKEN=zzzzzzzzzzzzzzzzzzzzz
AWS_REGION=us-east-1
```

# Start the Chatbot Service
```
Start the chatbot service, backend and frontend if not running.
```

# start / run commands


## Backend / backend
```
npm start
```

## Frontend (from tt-kiro/frontend)
```
npm run dev
```

## Chatbot (from tt-kiro/chatbot)
```
source venv/bin/activate && python server.py
```

## Testing the chatbot
```
Hello

What products do you have?

Add <product_name> to cart

Show me the cart

Clear my cart

What do you suggest to buy for hiking?

Add all suggested items to cart
```

## Troubleshooting / Common Issues
Chatbot icon doesn't appear in frontend.

Chatbot has no response or provide dummy response after I ask question in the frontend.

Chatbot list the products out of the inventory in this e-commerce website.

Chatbot doesn't remove items from the cart from my request.

Shopping cart page doesn't update automatically after chatbot helps to add a product in cart.

The application is not starting properly.


# End of Lab
```
Stop the application
```