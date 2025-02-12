This feature will allow you to easily see each request coming in and response going out of the proxy. 

## Steps: 
1. Just create an account to Langfuse or create a local Langfuse instance. 
  - [Langfuse Online](https://langfuse.com/) 
  - [Self Hosted Langfuse (Local)](https://langfuse.com/self-hosting/docker)
2. Create an Project, Secret Key and Public Key. 
  - See [LangFuse Doc](https://langfuse.com/docs)
3. Enable Langfuse tracing by setting the docker compose environment variables below. 


### Enable Langfuse tracing

To enable this feature just set this in your docker compose environment variables

```
  straico_proxy:
    image: ghcr.io/jayrinaldime/ollama-straico-apiproxy:latest
    ... 
    environment:
      ...
      LOG_LEVEL: INFO
      LANGFUSE_SECRET_KEY: sk-.......
      LANGFUSE_PUBLIC_KEY: pk-.......
      LANGFUSE_HOST: https://......
      STRAICO_TRACING_ENABLED: True
      ...
```

By default this `STRAICO_TRACING_ENABLED` is set False and will not trace anything. 

