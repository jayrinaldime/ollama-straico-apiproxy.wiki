This wiki is guide to deploy Straico Proxy to DigitalOcean App Platform.

Using App Platform is the easiest way to deploy in DigitalOcean.
No need to create your own Virtual Private Server (VPS).

## Demo 

If you want to see a demo version of the proxy, you can connect to [https://straicoproxy.jayrinaldi.me](https://straicoproxy.jayrinaldi.me/). This is not connected to any account. It will just send a static response. Anyone can use this to see if an app will work with the proxy without too much effort.

## Why Would I Need This?

I have no idea. However, some people on Discord have asked me a few times how to do it. So here I am, creating a tutorial document.
But when I ask them why they would need this, here is what they said:

1. I have a work PC and am unable to install anything on my machine that is not whitelisted by my company.
2. They need to have an OpenAI-compatible service when using a cloud service.
3. They need to access it on the phone and away from home/everywhere, hence why it needs to be on the internet.

## Disclaimer

- The proxy does not check for any authentication and will happily process any request not coming from you.
  - Since it's on the public internet, anyone can use it.

## Prerequisite

1. A DigitalOcean Account.
 - If you don't have an account on DigitalOcean, use my [Referral Link](https://m.do.co/c/a2a1e461053d)

## Steps 

1. Sign in to [Digital Ocean]
1. Click *Create* > *App Platform*
  * ![CreateButtonAppPlatform](https://github.com/user-attachments/assets/0f66380b-2b1b-4b23-a8ff-d1fcba18f849)

### 1. Resources
  * Service Provider: *GitHub Container Registry*  
  * Repository: *jayrinaldime/ollama-straico-apiproxy* 
  * Image Tag: *latest* 
  * Click *Next*
  * ![Step1](https://github.com/user-attachments/assets/fe3084d1-2799-40d4-a25f-cea728723c02)
  * Click *Edit*
  * ![Step2](https://github.com/user-attachments/assets/e05d8413-6c10-4bf1-b08b-6d50d2293d63)
  * Name : *. . .Whatever you want . . .*
  * Resource Type: *Web Service*
  * Resource Size: *$5.00/mo 512 MB Ram 1vCPU | 50GB*
  * Public HTTP Port: *3214*
  * Click *Back* 
  * ![Step2 1](https://github.com/user-attachments/assets/7f81d02d-8a2c-40b5-8570-3e58c74d88b1)
  * Click *Next*
### 2. Environment Variables
  * Click *Edit*
  * ![Screenshot 2024-12-05 at 19 18 53](https://github.com/user-attachments/assets/515f4467-b459-4b1c-a05b-34de525e9a1c)
  * Key: *STRAICO_API_KEY*
  * Value: *. . . Your Straico API Key. . .*
    - No need to add *Bearer*. Just Plain Straico API Key copied straight from Straico Web Site.
  * Encypt: *Checked*
  * Click *Save* 
  * Click *Next
  * ![Step2Final](https://github.com/user-attachments/assets/126a84d8-c1b4-4b28-b438-bb225bd969c1)

### 3. Info 
  * Click *Next*
  * ![Step3_final](https://github.com/user-attachments/assets/475fc68b-85d3-4c7a-93ab-cc4872a02012)

### 4. Review 
  * Click *Create Resources*
  * ![Screenshot 2024-12-05 at 19 25 39](https://github.com/user-attachments/assets/b193afb4-f112-4286-beb5-85e0cdc36454)


### Finish 
  * Click the link
  * ![Done](https://github.com/user-attachments/assets/47d46c9e-49ce-462b-beea-652d6e84bda0)
  * Enjoy
  * ![Check](https://github.com/user-attachments/assets/f77bc1d7-11aa-4a7b-9904-21fe861624ed)




