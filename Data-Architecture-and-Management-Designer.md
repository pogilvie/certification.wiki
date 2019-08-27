
[Trailhead DAMD trail-mix](https://trailhead.salesforce.com/en/users/strailhead/trailmixes/architect-data-architecture-and-management)

Data Model
----------

Indexed fields
- Primary Keys
    - Id
    - Name
    - OwnerId
- Foreign Keys
   - Lookup
   - Master-detail
   - CreatedById
   - LastModifiedById
- Audit dates
  - CreatedDate
  - LastActivityDate
  - SystemModstamp
- Custom Fields
  - Unique
  - External Id

  Fields which cannot be indexed
  - non-deterministic formula fields
  - multiselect picklists
  - currency fields in a multi currency org
  - long text area fields
  - binary fields (blob, encrypted text)

Best Practice
- use standard indexed fields in query design
- request that Salesforce support create custom indexes for specific queries


Large Data Volumne
-------------------
search - ability to query records based on free from text

- Batch Apex
    -50,000,000 record limit



- Bulk Queries
    - 15 GB of data in 15 1 GB files
    - Content-Type text/csv, application/xml, or application/json

    - Submit
        - attempt to execute in 2 min
        - if QUERY_TIMEOUT is returned rewrite with simpler query
        - if query succeeds, an attempt to retrieve the results is made (15 attempts)
        - Retried more than fifteen time -> consider PK Chunking header
        - results are stored for 7 days

- Loading Lean
    - identify minimum data and configuration for required operations
    - load data quickly to reduce scope of synchronization
    - defer sharing calculation by loading with OWD set to public read/write
    - defer complex object relationships if possible
    - defer sharing rules
    - defer workflows, validations, and triggers
    - clean and validate data before it is loaded
    - post process records after load
    - disable triggers with Custom Settings

- Bulk vs SOAP Data Loading
    - SOAP is unwieldy for large data loads
    - Bulk REST API designed for LDV loading.   1,000's - 1,000,000's

- REST Bulk API
    - fast processing speeds
    - reduced client side coding requirements
    - minimal round trips to Lightning Platform
    - minimal API calls consumed
    - limited dropped connections
    - easy to tune batch size
    - insert, query, delete records
    - hard delete option (delete more than 1,000,000 records)
    - hard delete is disabled by default, must be enabled in setup (only API supports hard delete)
    - chunkSize header chunk size is 100,000 by default can be adjusted smaller/larger to 250,000
    - Post-Processing
        - add deferred lookup relationships
        - add foreign keys using Batch Apex or Bulk API
        - re-enable triggers via custom settings 
        - re-enable validation rules and workflows

- Soft Deletion
    - flagging records for deletion (visible through recycle bin)

- PK Chunking
    - used to query tables with more than 10,000,000 rows
    - used when a bulk query consistently times out
    - splits queries into manageable chunks
    - Account, Campaign, CampaignMember, Case, Contact, Lead, LoginHistory, Opportunity, Task, User, Custom Objects
    - specify header Sforce-Enable-PKChunking:chunkSize=50000
    - each chunk is a batch which counts against the batch daily limit
    - when a query is successfully chunked the original batches status shows as NOT_PROCESSED

- Truncation
    - done via setup for Custom Objects
    - can't truncate objects which are referenced by another object through a lookup field

- Indexed Fields
    - custom index can slow down DML operations
    - deterministic formula fields can be indexed
    ? indexes inherited in a sandbox

VisualForce
? readonly attribute query 1,000,000 records

Wide Records (large number of fields / object)
- can cause performance problems when querying objects with large number of records
- don't create unneeded fields
- use skinny tables to 