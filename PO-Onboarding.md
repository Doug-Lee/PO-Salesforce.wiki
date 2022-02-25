### Week 1
Question:  Describe the differences between declarative and programmatic customizations

Declarative customizations can be created without coding knowledge through the use of the Salesforce platform.
- Easier to maintain
- Automatically updated with salesforce releases.
- Faster implementation
- Faster execution

Programmatic customizations are created through custom code written by developers.
- Can create functionality that does not exist on the platform
     - Custom UI
     - Complex business logic
- Integrate with outside systems, i.e. Databases, software, platforms

Ultimately when deciding between declarative and programmatic development. Declarative should always be the first option, Salesforce is built to be efficient with these tools. Programmatic development should come into play when a goal is unable to be achieved through declarative tools.

### Week 2
Question:
1) What is a Master–Detail relationship in Salesforce?

- A Master-Detail relationship is a special kind of lookup relationship between 2 objects.
- The parent record has the ability to control the way the child record behaves.
     -Such as accessibility, the child record's read and write access is set from the parent record.
     -The child record is deleted when the parent record is deleted.

2) What are Governor limits in Salesforce? Explain with examples

- Governor limits are limits enforced in the salesforce platform to prevent inefficient and resource draining code.
- These limits apply to all orgs in salesforce and cannot be circumvented.
- Examples of common limits
     - SOQL queries 100 / Async 200
     - DML statements 150
     - Apex trigger depth 16
    
3) What is junction object in Salesforce?

- A junction object is used to create a many-to-many relationship between 2 objects.
- This is done by creating a third object and creating a master-detail relationship to the 2 objects.