# System design and Analysis 

Who will use the product?

## Personas
* Data analyst
* Business owners (stake holders of data analyst)

### Data Analyst's needs  
A data analyst must be efficient  
They will use this tool for most part of the day, so a basic sql editor will not cut the deal. It has to be in the direction of tools like tableau or Looker

To understand a data analyst's daily needs for their job, a small [online research](https://github.com/rdmax/data-analysis/wiki/Data-analysis-tool-task#references) was done  

#### The following needs from a sql editor like tool were identified  

* Connect to different sources
* View the available databases using a schema browser 
* Create queries
* Secure the app via XSS and other validations
* Save queries for later use
* Share queries
* Describe the queries
* Visualize (Charts) the results and data sets
* Explore (search) the queries, and result sets
* Clean (filter) the queries, and result sets
* Create data sets from results
* Add charts to dashboards
* Transform the results and data set

#### The following "Quality attributes" were prioritized  

* Usability
* Efficiency
* Performance
* Stability

The goal was to first increase their efficiency and given the time constraint the following were prioritized  
* Visually create queries
* Save run queries for later reuse
* Rerun saved queries
* Rerun recent queries
* Add variables in queries via a simple form
* Export as CSV and Excel
* Share the results
* Create new tables or database from the result set
* Other UX additions like automatically clearing data upon source change

##### NOTE - the data validations and XSS checks could not be added in time

### Business owner's needs

* Consume information via dashboards
* Share access to data based on roles
* Get reports on data governance

#### NOTE - The dashboard and role based access was prioritized but due to time constraint was not picked

### Common needs

#### Delighters (not implemented)

* Tabbed UX
* Pin in schema browser
* See popularity in Schema browser
* Org space
* Personal space

## Perf score
![image](https://github.com/rdmax/data-analysis/assets/19284346/133690a5-4ab7-430c-8a87-7ce59e63100a)
https://gtmetrix.com/reports/data-analysis-rdmax.vercel.app/y9BuRU9Y/

## Scrolling perf 
with over 800 rows and rapid scrolling
![image](https://github.com/rdmax/data-analysis/assets/19284346/25b8e103-f183-4feb-9f8f-38416b5def4a)

## External libraries

* [Vuetify](https://vuetifyjs.com)
* [json-as-xlsx](https://www.npmjs.com/package/json-as-xlsx)
* [json-to-csv-export](https://www.npmjs.com/package/json-to-csv-export) 

## Performance optimizations

* To help with large data sets the virtual scrolling tactics was applied. For it the component [VDataTableVirtual ](https://vuetifyjs.com/en/components/data-tables/virtual-tables) was used  

## Screenshots

### Landing page
![image](https://github.com/rdmax/data-analysis/assets/19284346/69c26d72-4aa9-4139-bb68-0159eb3b142d)

## Connector chooser [Placeholder]
![image](https://github.com/rdmax/data-analysis/assets/19284346/866f7e28-f1ad-41ba-9149-8b226cc00acb)

## Database picker [Working]
NOTE - Only Northwind database has canned data, others are empty  
![image](https://github.com/rdmax/data-analysis/assets/19284346/5d4b6db0-b711-4056-af4e-90ee9e24ff5a)

## Table selector and filter [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/a1fc928d-4505-4bfb-af49-aad190465616)

## Query builder with reset [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/f15a2b3a-5745-4ab6-86bf-b57479e2387a)

## Query editor and controls [Working]
NOTE - Only Execute, Clear actions are working. Other actions are dummy placements  
![image](https://github.com/rdmax/data-analysis/assets/19284346/05067c2d-ebbd-4cdd-b603-0cf20cdea361)

## Export options [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/103c3b10-4734-45fb-a113-947d0c7d0ea5)

## Saved and recent queries [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/cca6dbb2-7e3c-4aa5-bcd7-59155febcf6b)

## Results with support large data sets [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/1b862f8c-c602-4d79-bb84-c0e204ea49bd)

## Schema view [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/5056eb3b-1bd2-4138-a9d7-154dcca35d80)

## Share view [Mock]
![image](https://github.com/rdmax/data-analysis/assets/19284346/e5866ace-161c-4c5a-9448-3e4a692123d0)

## Save options [Mock]
![image](https://github.com/rdmax/data-analysis/assets/19284346/68c80b96-ad04-45f2-a609-0d7784d78576)

## References

GUI Query Builder [Link](https://skyvia.com/query/)  
![image](https://github.com/rdmax/data-analysis/assets/19284346/da6152a0-709b-462a-b3b5-10ddcee02337)

Data analyst tools [Link](https://www.youtube.com/watch?v=mccsmoh2_3c&t=1316s&pp=ygUSZGF0YSBhbmFseXN0IHRvb2xz)
![image](https://github.com/rdmax/data-analysis/assets/19284346/ea02655b-3f17-4ece-a95d-0d55fec4fef8)

Data analyst roles and responsibilities [Link](https://www.youtube.com/watch?v=nhyomoZS30M)
![image](https://github.com/rdmax/data-analysis/assets/19284346/14352803-b75a-41d1-bd15-b71a2375e746)

