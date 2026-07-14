# SFDC-4Yrs-Interview-Question
1. Can you explain Salesforce's Multi-Tenant Architecture? Why does it matter, and how does it affect the way you write code as a developer?
ANS : Salesforce uses a Multi-Tenant Architecture, which means multiple customers — called tenants — share the same physical infrastructure. This includes the same servers, the same database, and the same application layer. However, each org's data and metadata is logically separated, so no tenant can see another tenant's data.
Salesforce chose this model for three main reasons — lower cost for customers since infrastructure is shared, automatic upgrades where every org gets new features at the same time, and easier maintenance since Salesforce manages everything centrally.
Now as a developer, this directly affects how I write code. Because resources are shared, Salesforce enforces Governor Limits to make sure no single org can consume too many resources and slow down others. For example, we can only run 100 SOQL queries per transaction, 150 DML statements, and process up to 50,000 records in a single batch.
In my projects, I always keep this in mind. For example, in my CCB project, instead of querying inside a loop, I bulk-collected all records first, queried once outside the loop, and used maps for lookups. This kept us well within limits even when processing thousands of contractor records

"Hey IDRMS, you are sharing our servers with 150,000 other companies. We cannot let your bad code eat up all the CPU and database connections and slow down everyone else. So we are putting a cap on what you can do per transaction

