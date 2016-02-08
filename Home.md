Welcome to the business-logic-services wiki!

Business logic services are services which contain the business logic for LifeFit App. All requests coming from process centric services which require some logic will be passed to these services. Below is the list of URI for all resources which are available in business logic services.  

1. GET /lifefit-bls/person/{email}/{password}  HTTP/1.1  
   Accept: application/json  

2. GET /lifefit-bls/person/{personId}/goal/status  HTTP/1.1  
   Accept: application/json  

3. GET /lifefit-bls/person/{personId}/goal  HTTP/1.1  
   Accept: application/json  

4. GET /lifefit-bls/person/{personId}/measurehistory/{measureType}  HTTP/1.1  
   Accept: application/json  

5. PUT /lifefit-bls/person/{personId}/goal/{measureType}  HTTP/1.1  
   Accept: application/json  
   Content-Type: application/json  
   {  
     "goalTarget": 3000  
   }  

6. POST /lifefit-bls/person/{personId}/hp/{measureType}  HTTP/1.1  
   Accept: application/json  
   Content-Type: application/json  
   {  
     "value": 180  
   }  