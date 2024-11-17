Mirroring in Microsoft Fabric simplifies integrating Azure SQL Databases into the broader data ecosystem, eliminating the need for complex ETL processes and multiple technologies to create a centralised data hub within Fabric. It incurs no additional cost and leverages Fabric's capacity-based storage. It also protects operational databases from analytical queries.

Azure SQL databases can be continuously replicated in near real-time into Fabric's OneLake, where data is stored in Delta Parquet tables. This enables the use of advanced business intelligence, AI, data engineering, data science, and data sharing capabilities.

Leveraging Fabric's Delta tables in Power BI can also significantly improve report performance, scalability, and cost-efficiency compared to querying Azure SQL Database directly:
* **Improved Performance**: The optimised Delta architecture, with features like partitioning and indexing, enables faster queries and quicker report refreshes in Power BI.
* **Scalability**: OneLake can handle large datasets seamlessly, allowing for scalability as data volumes grow without impacting performance.
* **Cost Efficiency**: Delta tables are designed for analytical workloads, which can lead to reduced query costs compared to Azure SQL.

![image](https://github.com/user-attachments/assets/598a2760-d66a-4ccd-9cd2-0e6163ea4987)
> _Mirroring items in Fabric: (1) Mirrored database item; (2) SQL analytics endpoint; (3) Default semantic model._
***

When set up mirroring in a Fabric workspace, it automatically creates three itens:
* **Mirrored Database Item**: This takes care of replicating data into OneLake and converting it to Parquet format, making it ready for analytics. This opens up possibilities for things like data engineering, data science, and other downstream tasks.
* **SQL Analytics Endpoint**: A SQL endpoint is created, enabling direct querying of the data. Modifications are not allowed, as the endpoint provides a read-only copy.
* **Default Semantic Model**: A default semantic model is also generated to help organize and structure your data for analysis.

Note that the _**System Assigned Managed Identity (SAMI)**_ of the Azure SQL logical server must be enabled to publish data to Fabric OneLake. Otherwise, the error below will appear during the mirroring process.

![image](https://github.com/user-attachments/assets/1aca9f65-3121-4f7b-9e3a-af00cb4ee4c5)
***
To enable SAMI, open SQL Server in Azure Portal, navigate to the Security section in the resource menu, select **_Identity_**, and select _**Status**_ to _**On**_. Be sure to save the changes made.


![image](https://github.com/user-attachments/assets/d64d55fb-7079-4b0b-bfb0-346ced18a15d)
> _Enable SAMI in Azure Portal._
***

## Steps to Mirroring Azure Database 

* **Open the Fabric Dashboard**: Log in to your Microsoft Fabric environment and navigate to the Fabric dashboard.

* **Create a New Item**: On the dashboard, locate and click on the "New Item" button, usually found at the top or within the navigation panel.

* **Select _Mirrored Azure SQL Database_**: From the list of available options, choose "Mirrored Azure SQL Database" to initiate the process of mirroring your Azure SQL database.

![image](https://github.com/user-attachments/assets/f4e9a030-2b29-4ee7-9d85-e476c841c1e1)
***
![image](https://github.com/user-attachments/assets/4684ea3a-26fa-47a2-8dda-ef5bcba92874)
***
* **Create a Database Connection** (if not already configured).

![image](https://github.com/user-attachments/assets/72604aff-56aa-4b24-b0fe-174df89289ca)
***
* **Select the Database and Tables to Mirror**: Choose the database and specific tables you wish to replicate. You can also enable the option to automatically mirror any new tables added to the source database in the future.

![image](https://github.com/user-attachments/assets/66a8f58f-b11e-4b09-84b1-6a44de55fa67)
***
![image](https://github.com/user-attachments/assets/c80a51c6-33d3-4ed3-8b18-f7d7d9e7b2c6)
***
* **Monitor Replicated Tables**: Use Fabric Monitor Replication to track all replicated tables and view details such as the number of rows for each table.
***
![image](https://github.com/user-attachments/assets/69e2a7b6-f707-49e5-b917-1930e60a59e2)
> _Monitor replication in Microsoft Fabric._
***

![image](https://github.com/user-attachments/assets/40cda039-0962-4a6d-88f0-99c3dccfed9b)
> _Itens created in Microsoft Fabric from the mirrored database._
***

![image](https://github.com/user-attachments/assets/ca369f0d-6a44-46ef-acf8-df6c734869ca)
***
* **Track New Row Inserts:** New rows were inserted into the [dbo].[Customers] table, and the mirrored row count was monitored via Fabric Monitor Replication. The data appeared in Fabric nearly in real time, with a maximum observed latency of approximately 1 minute and 20 seconds.

![image](https://github.com/user-attachments/assets/f4f474f2-6dd5-44dd-a730-c6fe01fc26f3)
> _Adding new rows to [dbo].[Customers] table in Azure Portal._
***

![image](https://github.com/user-attachments/assets/fafde39a-0f9a-4388-9bde-9fb379d02f1d)
> _Near real-time data update between Azure database and Fabric Mirrored database._
***
* Create Shortcuts: Create shortcuts from the mirrored database tables to the Golden Lakehouse in a separate workspace within Microsoft Fabric.

![image](https://github.com/user-attachments/assets/8efbab9e-4899-46d8-a812-6228e6dd84fa)
> _Create Shortcuts._

![image](https://github.com/user-attachments/assets/f20dc0da-fe01-4cf5-babf-a9472a3c94ee)
***

* **Access Fabric Mirrored Data in Power BI from OneLake**

![image](https://github.com/user-attachments/assets/ff84258d-5466-4d9a-9a0a-f57ac5c6ed20)

### Limitations:

Refer to [Limitations and behaviors in Microsoft Fabric mirrored databases from Azure SQL Database (Preview)](https://learn.microsoft.com/en-us/fabric/database/mirrored-database/azure-sql-database-limitations) to know current limitations.
***
> Sources:
* [Mirroring Azure SQL Database (Preview)](https://learn.microsoft.com/en-gb/fabric/database/mirrored-database/azure-sql-database)
* [Tutorial: Configure Microsoft Fabric mirrored databases from Azure SQL Database (Preview)](https://learn.microsoft.com/en-gb/fabric/database/mirrored-database/azure-sql-database-tutorial)