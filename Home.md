This is a database change deployment system and sample, as described in this article https://www.linkedin.com/pulse/devops-part-51-handle-db-changes-intro-greg-bala-abyxc/ 

The article describes the simpler version of this code but to see this in action for your self, follow these steps 

1. Create sample database (the scritps are for SQL Server) via this script: `Create and seed scripts/DDL - create.sql`
2. Add to the database the "schemahistory" objects using this script: `Create and seed scripts/schemahistory/DDL - create.sql`
3. Run this PowerShell script to apply all changes in the "Changes" folder to the DB `Changes/ApplyAllChangeScripts1.ps1`. 
- Be aware of some comments at the top of this file to help you run it
- when running the file, you need to pass in a connection string to your database. Here is a sample: 

`.\ApplyAllChangeScripts1.ps1 -Connectionstr "Initial Catalog=programming_book_store;Data source=localhost;Encrypt=True;Integrated Security=true;TrustServerCertificate=True"`

For other details, please see https://www.linkedin.com/pulse/devops-part-51-handle-db-changes-intro-greg-bala-abyxc/  

