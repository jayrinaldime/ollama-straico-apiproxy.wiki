# Basic Deployment


## Install Docker Desktop 
  - [Download From Here](https://www.docker.com/products/docker-desktop/) 
     * You can follow along using this [youtube video](https://www.youtube.com/watch?v=-EXlfSsP49A)

### Notes 

1. On initial launch of docker desktop. Click **Accept** to "Docker Subscription Service Agreement"
   - <img width="1109" alt="Screenshot 2024-07-17 at 23 08 16" src="https://github.com/user-attachments/assets/9e71bf77-9290-46b4-9c54-cf1bd9b6c99b">

1. No need to sign in with docker. Just click the **continue without sign in** link. 
   - <img width="1094" alt="Screenshot 2024-07-17 at 23 09 01" src="https://github.com/user-attachments/assets/fcf7702a-7481-4a79-bcf6-b6979f3ccfbf">
1. Ensure that docker is running by clicking on the docker icon.
   -  <img width="256" alt="Screenshot 2024-07-17 at 23 04 10" src="https://github.com/user-attachments/assets/8ff505ed-741f-476b-96d9-90f019e172ee">
   - it should show **Docker Desktop is running** 

## Get Straico API key

1. Go to your [Straico User Settings Page](https://platform.straico.com/user-settings) 
   - https://platform.straico.com/user-settings
1. Navigate to **CONNECT WITH STRAICO API** section and copy your *API Key* 
   - <img width="1100" alt="Screenshot 2024-07-17 at 22 50 56" src="https://github.com/user-attachments/assets/aeceee5f-7b04-4887-a35c-0a41940e2867">

## Initial Setup
1. Download and unzip this file in your Desktop folder.
   - [ollama_straico.zip](https://github.com/user-attachments/files/16267030/ollama_straico.zip)
1. Open the ollama_straico folder and edit the file "docker-compose.yaml" 
1. Change the Straico API Key to your actual API Key
   ``` 
   - STRAICO_API_KEY=ko-111111111111111111111111111111111111111111111111
   ``` 
1. Save the file "docker-compose.yaml" 

1. Open Terminal app and type 
   ``` bash 
   $ cd ~/Desktop/ollama_straico
   ``` 
1. To start the app execute the command below
   ``` bash 
   $ docker compose pull 
   $ docker compose up -d 
   ``` 
   * This will automatically start as long as docker is running in the background.

## Stop the application 

1. Open Terminal app and type 
   ``` bash 
   $ cd ~/Desktop/ollama_straico
   ``` 
1. To stop the app execute the command below
   ``` bash 
   $ docker compose down
   ``` 
## Update the application 

1. Open Terminal app and type 
   ``` bash 
   $ cd ~/Desktop/ollama_straico
   ``` 
1. To update the app execute the command below
   ``` bash 
   $ docker compose down
   $ docker compose pull 
   $ docker compose up -d 
   ``` 
