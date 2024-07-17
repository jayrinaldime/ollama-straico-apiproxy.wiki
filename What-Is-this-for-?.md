## What is Ollama ? 

Ollama is a popular, free and open-source tool that allows users to run open-source large language models (LLMs) locally on their machines.

## The issue with running Ollama on your local machine. 

Running large language models (LLMs) locally using tools like Ollama can be impacted by the capabilities of your machine. Here are some key points to consider:

### Hardware Requirements:
 - GPU: A dedicated GPU with a significant amount of Video RAM (VRAM) is crucial for running LLMs locally. The recommended VRAM is at least 6GB or more for optimal performance.
 - CPU: While CPUs are essential for general tasks, they are not as effective for parallel processing and memory-intensive operations like LLMs.
 - RAM: Ample system RAM is required to handle model payloads and ensure smooth performance. Users can opt for CPU versions when have limited resources.

## Why Ollama 

Ollama is highly popular and well known, with many applications integrating it in their apps.
Such as [Snippety](https://github.com/jayrinaldime/ollama-straico-apiproxy/wiki/Snippety-Integration-with-Ollama-Straico-API-Proxy), Logseq, OpenWebUI, Obsidian, Continue.dev and a lot more. 

## What does this project do ? 

Ollama-Straico-APIProxy mimics the server specs of Ollama but all the request processing (chat completions) are handed to Straico. 
Since the LLM processing is not processed locally, we don't have issue with any hardware restrictions.
It also means any Ollama capable application can now work with Straico. 


## Known Working Integrations

OllamaStraicoAPIProxy has been tested and confirmed to work with the following applications and integrations:

1. **Home Assistant**
   - Integration: [Ollama for Home Assistant](https://www.home-assistant.io/integrations/ollama/)
   - Description: Use OllamaStraicoAPIProxy with Home Assistant for AI-powered home automation tasks.

1. **Logseq**
   - Plugin: [ollama-logseq](https://github.com/omagdy7/ollama-logseq)
   - Description: Integrate OllamaStraicoAPIProxy with Logseq for enhanced note-taking and knowledge management.

1. **Obsidian**
   - Plugin: [obsidian-ollama](https://github.com/hinterdupfinger/obsidian-ollama)
   - Description: Use OllamaStraicoAPIProxy within Obsidian for AI-assisted note-taking and writing.

1. **Snippety**
   - Website: [https://snippety.app/](https://snippety.app/)
   - Description: Leverage OllamaStraicoAPIProxy with Snippety for AI assisted snippet management and generation.
   - Integration: [How-To](https://github.com/jayrinaldime/ollama-straico-apiproxy/wiki/Snippety-Integration-with-Ollama-Straico-API-Proxy)

1. **Rivet** 
   - Website: [https://rivet.ironcladapp.com/](https://rivet.ironcladapp.com/)
   - Description: Allows using Ollama Chat and OpenAI Chat (via LM Studio)

1. **Continue.dev** 
   - Website: [https://www.continue.dev/](https://www.continue.dev/)
   - Description: Generate code using Ollama and LM Studio

1. **Open WebUI** 
   - Website: [https://docs.openwebui.com/](https://docs.openwebui.com/)
   - Description: Allows using Ollama with Open WebUI 
   - Sample Configuration: [docker-compose.yaml](https://gist.github.com/jayrinaldime/2f4442ded08c283249fbd3c568234173)

Please note that while these integrations have been tested, you may need to adjust settings or configurations to point to your OllamaStraicoAPIProxy instance [https://github.com/jayrinaldime/ollama-straico-apiproxy/wiki/Deployment-Ollama‐straico‐apiproxy](https://github.com/jayrinaldime/ollama-straico-apiproxy/wiki/Deployment-Ollama%E2%80%90straico%E2%80%90apiproxy)



