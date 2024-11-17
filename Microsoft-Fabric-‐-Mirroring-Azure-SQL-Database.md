Using _**Mirroring**_ in Microsoft Fabric simplifies the integration of existing Azure SQL Databases into the broader data ecosystem, eliminating the need for complex ETL processes and the integration of multiple technologies to create a centralised data hub within Fabric.

Azure SQL databases can be continuously replicated in near real-time into Fabric's OneLake, where data is stored in Delta Parquet tables. This enables the use of advanced business intelligence, AI, data engineering, data science, and data sharing capabilities.

Leveraging Fabric's Delta tables in Power BI can also significantly improve report performance, scalability, and cost-efficiency compared to querying Azure SQL Database directly:
* **Improved Performance**: The optimised Delta architecture, with features like partitioning and indexing, enables faster queries and quicker report refreshes in Power BI.
* **Scalability**: OneLake can handle large datasets seamlessly, allowing for scalability as data volumes grow without impacting performance.
* **Cost Efficiency**: Delta tables are designed for analytical workloads, which can lead to reduced query costs compared to Azure SQL.

![image](https://github.com/user-attachments/assets/598a2760-d66a-4ccd-9cd2-0e6163ea4987)
> Mirroring items in Fabric: (1) Mirrored database item; (2) SQL analytics endpoint; (3) Default semantic model.




***
> Sources:
* [Mirroring Azure SQL Database (Preview)](https://learn.microsoft.com/en-gb/fabric/database/mirrored-database/azure-sql-database)
* [Tutorial: Configure Microsoft Fabric mirrored databases from Azure SQL Database (Preview)](https://learn.microsoft.com/en-gb/fabric/database/mirrored-database/azure-sql-database-tutorial)