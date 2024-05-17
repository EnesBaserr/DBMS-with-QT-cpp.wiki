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
 
* https://github.com/bounswe/bounswe2024group1/wiki/Enes's-Personal-Efforts




### Third Party External & Internal APIs :
- We have used Wikidata API to send SPARQL queries to retrieve cuisine,dish,foodType of that dishes and ingredients info from Wikidata. Also we have used Apache Sparql Service Library to send query in order to avoid possible encoding errors in query string.
Reference 🔗 : https://jena.apache.org/documentation/query/
- _**SPARQL Service and Wikidata API Usage Sample Images :**_
![image](https://github.com/EnesBaserr/DBMS-with-QT-cpp/assets/126804052/81dfc34d-fb8f-44f0-8e7a-a5ae5b125d24)
![image](https://github.com/EnesBaserr/DBMS-with-QT-cpp/assets/126804052/797e5e1e-3265-4b9f-8d34-18fc55076ca9)



- We have used Java Stream API instead of handling objects with for loops which is very common and readable way of handling Lists or Sets.(Stream, filter map etc.)
- _**Sample Images for Stream API and its usage :**_

![image](https://github.com/EnesBaserr/DBMS-with-QT-cpp/assets/126804052/61551fea-a2fb-40c3-9712-c9ce9050b83d)

- _**Mapping Dish object to DishResponseDto.**_

![image](https://github.com/EnesBaserr/DBMS-with-QT-cpp/assets/126804052/466bd9d8-1701-4bc7-8767-2e6be0407d90)


- _** DishResponseDto class **_

![image](https://github.com/EnesBaserr/DBMS-with-QT-cpp/assets/126804052/4286ff42-e759-4eff-9571-e74b84da71ce)

	

### Unit Test :        
- _**JUnit 5 Test for Authentication Controller. Here is the code snippets for AuthenticationController mock test.**_

![image](https://github.com/EnesBaserr/DBMS-with-QT-cpp/assets/126804052/198a8f49-8bb9-426c-8b8a-a6c8aefda2cd)

![image](https://github.com/EnesBaserr/DBMS-with-QT-cpp/assets/126804052/fa80bce4-5bf0-437d-96df-3d6eea59b447)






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
