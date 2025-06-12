# Testset Generation
- assumptions:
1. user has built the LLM-powered application, with the data, API setup already complete. 
2. they now have to create the testset that will be used to test the system. 


merit.config file 
1. setup the parameters

- what parameters?
 - [ALL*] System Client Credentials (CURL setup) 
  - Request and Response 
 - [RAG only] complete knowledgebase, chunked and preprocessed(CSV, JSON, MongoDB, vectorstore(documents, metadata, ids)
  - here each document is a unit when considered to generate a testitem. 
 - [ALL] application system prompt and domain knowledge
 - [ALL] examples and style guidance. 
 - [ALL] AI Client credentials (openai, claude, google)
  - [CODE] can create own AIAPIClient instance, and link custom API setup 
 - [ALL] metrics
  - choose from a list of registered metrics. 
  - [CODE] define your own metric 



ADVANCED
1. multi-component evaluation ?
- tag fields in request and response and build separate configs for each

