# SFDC-4Yrs-Interview-Question
1. Can you explain Salesforce's Multi-Tenant Architecture? Why does it matter, and how does it affect the way you write code as a developer?
ANS : Salesforce uses a Multi-Tenant Architecture, which means multiple customers — called tenants — share the same physical infrastructure. This includes the same servers, the same database, and the same application layer. However, each org's data and metadata is logically separated, so no tenant can see another tenant's data.
Salesforce chose this model for three main reasons — lower cost for customers since infrastructure is shared, automatic upgrades where every org gets new features at the same time, and easier maintenance since Salesforce manages everything centrally.
Now as a developer, this directly affects how I write code. Because resources are shared, Salesforce enforces Governor Limits to make sure no single org can consume too many resources and slow down others. For example, we can only run 100 SOQL queries per transaction, 150 DML statements, and process up to 50,000 records in a single batch.
In my projects, I always keep this in mind. For example, in my CCB project, instead of querying inside a loop, I bulk-collected all records first, queried once outside the loop, and used maps for lookups. This kept us well within limits even when processing thousands of contractor records

"Hey IDRMS, you are sharing our servers with 150,000 other companies. We cannot let your bad code eat up all the CPU and database connections and slow down everyone else. So we are putting a cap on what you can do per transaction

2. What is the difference between Metadata and Data in Salesforce? Give me a real example from your project
ANS : Term	What it actually means
Metadata	The structure and configuration of your org — objects, fields, page layouts, Apex classes, flows, profiles
Master Data	Business reference data like Products, Price Books, Accounts — this is still Data, not Metadata
Transactional Data	Records created during business operations like Claims, Orders, Leads
Metadata = the blueprint of your house
Data = the furniture inside your house

In Salesforce, Metadata refers to the structure and configuration of the platform — things like object definitions, field configurations, Apex classes, Flows, page layouts, profiles, and permission sets. Metadata defines how the org is built and behaves.

Data refers to the actual records that live inside those structures — like Claim records, Account records, Lead records. This is the transactional information that gets created, updated, and deleted during business operations.
The key difference is — Metadata is deployed through change sets, Salesforce DX, or CI/CD pipelines. Data is migrated separately using Data Loader or APIs.
In my WLM project, the Claim object definition, the fields on it, and the Apex trigger are all Metadata. The actual warranty claim submitted by a customer is Data.
We used Custom Metadata to store Sales Org assignment rules — these are configuration values that rarely change and need to be deployed across environments. We used Custom Settings to store SAP endpoint URLs because they are environment-specific and can be changed without deployment.
Your SAP endpoint in Custom Settings was actually the right choice — because the UAT endpoint and Production endpoint are different. You would not want to deploy that value, you would set it per environment. Smart decision and you should say this confidently in interviews.

3. You mentioned Custom Metadata and Custom Settings. In your project, how did you access Custom Metadata records inside Apex? Write me the query you would use.
ANS :"In our WLM project, whenever a Claim record was created, we needed to assign the correct Sales Org based on the claim's region and product type. We stored these mapping rules in a Custom Metadata Type called SalesOrgMapping__mdt.

In Apex, I queried it like this:

java
List<SalesOrgMapping__mdt> mappings = 
    [SELECT Label, SalesOrg__c, Region__c, ProductType__c
     FROM SalesOrgMapping__mdt
     WHERE IsActive__c = true];
     I then looped through the results and matched the claim's region and product type to find the correct Sales Org and stamped it on the record.

For Custom Settings like our SAP endpoint, I used the getInstance() method instead of SOQL because it respects the hierarchy — org level, profile level, user level — and returns the right value automatically:

java
SAPConfig__c config = SAPConfig__c.getInstance();
String endpoint = config.Endpoint_URL__c;

The reason we chose Custom Metadata for Sales Org mapping is that these rules needed to be deployed across Dev, UAT, and Production. Custom Metadata deploys with your package. Custom Settings values do not deploy — which is exactly why SAP endpoints lived in Custom Settings, since each environment has a different URL."

Metadata
└── Structure of your org (objects, fields, classes, flows)
└── Deployed via changeset / SFDX
└── Custom Metadata Type = special deployable config

Data
└── Actual records in your org (Claims, Accounts, Leads)
└── Migrated via Data Loader / API
└── Never deployed

Custom Metadata vs Custom Settings
└── Custom Metadata → deploy across envs, use for mapping rules
└── Custom Settings → env-specific values, use getInstance()

4. "Explain the Salesforce Security Model. If I give you a brand new Salesforce org and ask you to set up security for 500 users across 5 departments, where do you start and what is your approach?"
   ans : 
   Full Answer — Say This In The Interview:

The Salesforce Security Model works in 4 layers. The first layer is Object Level Security — this controls whether a user can see an object at all, like whether they can see the Claim object or not, and this is managed through Profiles and Permission Sets. The second layer is Field Level Security — even if a user can see the Claim object, you can still hide specific fields from them like Internal Notes or Approval Amount, and this is also managed through Profiles and Permission Sets. The third layer is Record Level Security — this controls which specific records a user can see, and it works in order starting from OWD which is the most restrictive baseline, then Role Hierarchy which allows managers to see their team's records, then Sharing Rules which open up access to a group of users, then Manual Sharing for one-off cases, and finally Apex Managed Sharing for complex programmatic scenarios. The fourth layer is Apex Security — when writing code we use WITH SECURITY_ENFORCED in SOQL or stripInaccessible() method to make sure our Apex code also respects the field and object level permissions and does not expose data the user should not see

In our WLM project we had two personas — Processor and Warranty Admin. We set OWD to Private on the Claim object so no one could see each other's records by default. We then created a Minimum Access profile and assigned it to all users. We created two Permission Sets — one for Processor and one for Warranty Admin. The Warranty Admin Permission Set had extra field access, extra object permissions, and access to quick action buttons that Processors could not see or use. We then set up Role Hierarchy so that the Warranty Manager could see all records owned by Processors in their team. This approach was clean, scalable, and easy to maintain.

If I had to set up security for 500 users across 5 departments, my first step would be to sit with the business team and understand what each department does, what objects they work on, what fields they need, and what actions they need to perform — because without understanding the business I cannot make the right security decisions. After that I would set OWD to the most restrictive setting needed for sensitive objects so that no one has access by default. Then I would create one Minimum Access profile and assign it to all 500 users because modern Salesforce best practice is to move away from heavy profiles. Then I would create Permission Sets for each role within each department — for example Sales Executive, Sales Manager, Warranty Processor, Warranty Admin, Finance Reviewer — and each Permission Set would carry only the permissions that role needs. Then I would group related Permission Sets into Permission Set Groups, one group per persona, so assignment becomes simple — I just assign one group to a user instead of multiple individual Permission Sets. Then I would set up Role Hierarchy so managers across all 5 departments can see their team's records automatically. Where hierarchy is not enough — for example if two departments need to collaborate on shared records — I would create Sharing Rules to open that access. For any one-off scenarios I would use Manual Sharing, and for any complex dynamic sharing logic I would use Apex Managed Sharing.

5 : What is the difference between Role Hierarchy and Sharing Rules? When do you use one and not the other?"
ANS : Role Hierarchy and Sharing Rules both help with record level access but they work in very different ways. Role Hierarchy is set up based on the reporting structure of the business — like Processor reports to Warranty Manager who reports to Regional Director. When a Processor owns a Claim record, the Warranty Manager above them in the hierarchy automatically gets access to that record. This access only flows upward — the manager sees the subordinate's records but the subordinate cannot see the manager's records, and two Processors at the same level cannot see each other's records by default.

Sharing Rules come into picture when Role Hierarchy is not enough. For example in our WLM project, if a Processor from the East Region and a Processor from the West Region both need to work on the same Claim record, Role Hierarchy cannot help because they are at the same level in different branches. In this case we create a Sharing Rule to open up access between these two groups. There are two types of Sharing Rules — Owner Based Sharing Rules where you share records based on who owns them, for example all records owned by East Region role are shared with West Region role, and Criteria Based Sharing Rules where you share records based on field values on the record, for example all Claim records where Status is Under Review are shared with the Warranty Admin group. Criteria Based Sharing Rules are more powerful and flexible because they work on field values and not just ownership.

Simple rule to remember — use Role Hierarchy when access should flow based on reporting structure, and use Sharing Rules when two different groups or roles
need to collaborate on records and hierarchy cannot connect them
Role Hierarchy = Elevator. Only goes up.
Sharing Rules = Bridge. Connects any two sides.

6 : What is OWD — Organization Wide Default? In your WLM project what OWD settings did you use and why? What happens if you set OWD to Private on the Claim object?
ANS : OWD Setting	What It Means
Private	Only record owner and people above in hierarchy can see the record
Public Read Only	Everyone can see the record but only owner can edit
Public Read Write	Everyone can see and edit the record
Public Read Write Transfer	Everyone can see, edit, and transfer ownership — used for Cases and Leads

OWD stands for Organization Wide Default and it is the starting point of record level security in Salesforce. It defines the baseline level of access that every user gets to every record of an object by default. There are four OWD settings available — Private where only the record owner and people above them in Role Hierarchy can see the record, Public Read Only where everyone can see the record but only the owner can edit it, Public Read Write where everyone can see and edit all records, and Public Read Write Transfer which is used for objects like Cases and Leads where ownership needs to be transferred between users.

In our WLM project we set the OWD on the Claim object to Private because the business did not want teams to see each other's records. The Siding team should only see their own Claim records and the Roofing team should only see their own Claim records — this is sensitive business data and cross team visibility was not acceptable. By setting OWD to Private we made sure that by default nobody gets access to anyone else's records. The record owner can only see their own records. However the Warranty Manager who is above the Processor in the Role Hierarchy automatically gets access to all Claim records owned by their team — because Role Hierarchy always works on top of OWD and opens access upward. Then wherever cross team collaboration was needed we created Sharing Rules on top of that to open specific access between specific groups.

The simple rule is — always start with the most restrictive OWD setting your business needs, and then open up access layer by layer using Role Hierarchy, Sharing Rules, and Manual Sharing. Never start with Public Read Write and try to restrict later — that approach does not work in Salesforce.
OWD = The main gate of your building. Role Hierarchy and Sharing Rules are the keys that open specific doors inside.
Always lock the main gate first. Then give keys only to people who need them.
