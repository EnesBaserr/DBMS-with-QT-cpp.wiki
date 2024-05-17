## ENES BASER
### Most Important Three Issue:


* Issue 125 - Create entity classes and configure mappings 
https://github.com/bounswe/bounswe2024group1/issues/125


* Issue 128 - Implement storage mechanism for fetched wikidata response.
https://github.com/bounswe/bounswe2024group1/issues/128


* Issue 133 - Resolve JWT and Security Filter Chain Functionality
https://github.com/bounswe/bounswe2024group1/issues/133


### Most Important Three PR : 


* https://github.com/bounswe/bounswe2024group1/pull/145
* https://github.com/bounswe/bounswe2024group1/pull/158
* https://github.com/bounswe/bounswe2024group1/pull/297 (Stackoverflow error fix due to mapped entities)


### Wiki Doc. For Personal Effort  : 




### Third Party External & Internal APIs :
- We have used Wikidata API to send SPARQL queries to retrieve cuisine,dish,foodType of that dishes and ingredients info from Wikidata. Also we have used Apache Sparql Service Library to send query in order to avoid possible encoding errors in query string.
Reference 🔗 : https://jena.apache.org/documentation/query/







- We have used Java Stream API instead of handling objects with for loops which is very common and readable way of handling Lists or Sets.(Stream, filter map etc.)

Mapping Dish object to DishResponseDto.

DishResponseDto class 

	

Unit Test :        
Authentication Controller Unit Test 
JUnit 5 Test for Authentication Controller. Here is the code snippets for AuthenticationController mock test.




### Other Significant Works
* I have been lead in backend team and implemented mapping logic for storage , folder structure (service,controller,respository …)
* Implemented all endpoints and services except two of them (GET & POST /upvotes)
* Implemented response object in proper format according to API Spec. so frontend team can handle fetched json response.
* Fixing bugs and misconfigs for other team members’ works.
* Reviewed pull request for backend tasks.
* Allocate tasks over backend team.
* Overall, had 36 PR that have been merged.
### Challenges 
* Finalizing mapping structure and bidirectional mappings was the one of the hardest part of the backend side because of that fact that especially in bidirectional mappings stackoverflow errors occurred and spent on much time to resolve its reason and came up with solution. (Removing Data annotation and handle ToString method with custom implementation.)
* Implementing endpoints considering especially for rating and upvoting. Because these entities related and mapped to many entities and should be tested with with caution.
* It was challenging to help other team members and solve their bugs because they need to grasp some concepts to resolve bugs and fix them.
Formatting response type should exactly match with the expectation of frontend team so formatting needs to be rearranged many times.
