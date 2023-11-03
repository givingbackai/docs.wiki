# <a href="https://www.givingback.ai" target="_blank"><img src="https://givingback.ai/assets/gblogo.72c0863b.svg"  align="center" height="48" width="48" style="background-color: black;"></a>  GivingbackAI - Make API Call from JavaScript Program
>
> <div style="background-color: #; border: 1px solid red; padding: 10px; font-weight: bold;">The following content is a property of GivingbackAI.</div>

## Pre-requisite

- Install Node.js on your computer

## Steps:
- Make a new folder
    ```
    mkdir givingbackai_api_call_js && cd givingbackai_api_call_js
    ```
- Install `dotenv` package.
    ```
    npm install dotenv
    ```
    - This should generate two specific files in your folder - `package.json` and `package-lock.json`.
- Create a new file - `.env`
    ```env
    GIVINGBACKAI_AUTH_TOKEN=your_token_goes_here
    GIVINGBACK_API_URL=https://www.api_url_goes_here.xyz
    ```
- Create a new file - `script.js`. This is where you're making API calls from.
    ```js
    // filename: script.js
    // description: make request to GivingbackAI API from a js program.

    require('dotenv').config();
    const givingbackaiAuthToken = process.env.GIVINGBACKAI_AUTH_TOKEN;
    const givingbackaiApiUrl = process.env.GIVINGBACKAI__API_URL;

    fetch(`${givingbackaiApiUrl}/imports`, {
        method: 'GET',
        headers: {
            'Authorization': `Bearer ${givingbackaiAuthToken}`
        }
    })
        .then(response => {
            // Handle the response
            console.log(response); // see console
        })
        .catch(error => {
            // Handle errors
        });
    ```

- Run this script
  ```sh
  $ node script.js
  ```