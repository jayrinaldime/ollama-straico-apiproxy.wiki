<img width="1360" alt="Screenshot 2024-12-07 at 22 18 13" src="https://github.com/user-attachments/assets/8e2b559e-2e51-4f38-84ae-20d2e097a7fe">

1. Open the Straico web site in a chrome based browser 
1. Open the "Developer Tools" by navigating to the menu, More tools , Developer Tools 

<img width="1008" alt="Screenshot 2024-12-07 at 22 18 22" src="https://github.com/user-attachments/assets/b5f23a97-01ed-42cf-9e6b-90b6e9128108">

1. This should appear 
1. Navigate to "Network" Tab

<img width="1352" alt="Screenshot 2024-12-07 at 22 17 31" src="https://github.com/user-attachments/assets/512919b1-74e5-498a-958f-2514fa64bcc9">

1. While the developer tools are open 
1. Use the Straico app, Chat and say "Hello"
1. In the "Developer Tools" window "Network" Tab, look for "Chat" and click it 
1. Click "Headers" and scroll down get the "X-Access-Token" 
1. Copy the value in the right side of the X-Access-Token.
   - in the picture it is the "eyJB.....".

Add this value to Environment variable in docker compose 

STRAICO_PLATFORM_ACCESS_TOKEN=<X-Access-Token-VALUE>

Example 
``` yaml 

environment:
      STRAICO_PLATFORM_ACCESS_TOKEN: eyJhb....
      STRAICO_API_KEY: ko-ABCD-STRAICO-API-KEY-HERE
``` 
