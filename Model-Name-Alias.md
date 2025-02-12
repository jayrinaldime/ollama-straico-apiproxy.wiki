Some applications require using a specific model from Anthropic or OpenAI or Ollama that is not currently supported by Straico.

Example, some application uses the model name `gpt-4o-mini` to test if the API Key and Base URL is correct. 
Since Straico does not have a model named `gpt-4o-mini` but instead named it `openai/gpt-4o-mini`. This application will not validate that this is configured correctly.

The alias feature tries to solve this issue by allowing you to add aliases to any model. 
To add an alias, just add it in the Docker Compose environment variable.

## Example:

You would like to alias `openai/gpt-4o-mini` to `gpt-4o-mini`.

### Create the alias key 
1. Set all alphabet characters to uppercase. 
   - `gpt-4o-mini` to `GPT-4O-MINI`
2. Replace any non-alphanumeric character with `_`
   - `GPT-4O-MINI` to `GPT_4O_MINI`
3. Add the prefix `ALIAS_` 
   - `GPT_4O_MINI` to `ALIAS_GPT_4O_MINI`

### Set in Docker Compose environment variable. 
```
  straico_proxy:
    image: ghcr.io/jayrinaldime/ollama-straico-apiproxy:latest
    ... 
    environment:
      ...
      LOG_LEVEL: INFO
      ALIAS_GPT_4O_MINI: openai/gpt-4o-mini
      ALIAS_GPT_4O: anthropic/claude-3-5-haiku-20241022
      ALIAS_CLAUDE_3_HAIKU_20240307: anthropic/claude-3-5-haiku-20241022
      ...
```

#### Note:
1. Existing model names will always come first. When the model name does not exist, that is the only time the "Model Alias" will be used.   
2. You are then able to use any model name value as long as it exists in Straico. 
   - Example `ALIAS_GPT_4O_MINI: anthropic/claude-3-5-haiku-20241022`