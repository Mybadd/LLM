#Simple RAG but no API credits
First is searching manually by giving context and questions only limited to that context and sending to an LLM using API
Second it includes scraping documents from a website and parsing in JSON format 
using bs4
Third is documenting that scraped data and dividing according to FAQ Sections that created an database
Minsearch is used to search through indexing 
Prompt Building which has instruction which is constant and user requests
After building and sending it to LLM 
"""You will have many methods to view the answer 
response.output_text 'This will give relevent answer'
response.usage 'This will givce the token usage and other params'
This will complete the RAG pipeline
RAG helper is made and encapsulated all the methods used for RAG in an class
This cleans code and makes it modular 


