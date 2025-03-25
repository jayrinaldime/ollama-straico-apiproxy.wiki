
* `STRAICO_API_KEY` **required**
  
* `STRAICO_PLATFORM_ACCESS_TOKEN` **optional** 
   - When defined will allow you to use *vision*, *text to speech* and *speech to text* that is only available in the straico web platform. 
   - Free models are not accessible in this mode. 
   - Please see [guide to get access token](https://github.com/jayrinaldime/ollama-straico-apiproxy/wiki/Get-Access-Token) 

* `LOG_LEVEL` defaults to `ERROR`
* `ALIAS_*`
* `LANGFUSE_HOST`
* `LANGFUSE_PUBLIC_KEY`
* `LANGFUSE_SECRET_KEY`
* `STRAICO_TRACING_ENABLED`
* `TTS_PROVIDER` defaults to `STRAICO_PLATFORM`, but can be set to use `LAZYBIRD` 
   - [Lazybird](https://www.lazybird.app/) is a LTD for text to speech 
* `LAZYBIRD_API_KEY`