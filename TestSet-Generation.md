# Testset Generation
Pre-Requisites:
1. User has built the LLM-powered application, with the data, API setup already complete. 
2. they now have to create the TestSet that will be used to test the system. This TestSet is a collection of Inputs and Reference Outputs. 

 ### 1. Knowledgebase
   - As mentioned in the pre-requisites, the Knowledgebase is a collection of documents that are chunked and preprocessed(CSV, JSON, MongoDB, vectorstore(documents, metadata, ids))
   - here: each chunk is a unit when considered to generate a TestItem. 
 ### 2. Domain Knowledge
   - Application system prompt(s) 
   - Instructions
 ### 3. Examples and style guidance. 
   - Example Input-Output Pairs. 
 ### 4. [ALL] AI Client credentials (openai, claude, google)
   - [CODE] can create own AIAPIClient instance, and link custom API setup 
 ### 5. [ALL] Metadata
   - number of test items to generate
   - language
   - distribution strategy - dropdown list of available strategies. 
      - "random": Randomly samples documents from the knowledge base (default).
      - "representative": Distributes inputs proportionally to represent the knowledge base structure.
      - "per_document": Generates a fixed number of inputs per document.


