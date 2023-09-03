# Who will use the tool? 

## Personas
* Data analyst
* Business owners (stake holders of data analyst)

### Data Analyst's needs  
A data analyst must be efficient  
They will use this tool for most part of the day, so a basic sql editor will not cut the deal. It has to be in the direction of tools like tableau or Looker

To understand a data analyst's daily needs for their job, a small online research was done  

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

## Screenshots

### Landing page
![image](https://github.com/rdmax/data-analysis/assets/19284346/69c26d72-4aa9-4139-bb68-0159eb3b142d)

## Connector chooser [Placeholder]
![image](https://github.com/rdmax/data-analysis/assets/19284346/866f7e28-f1ad-41ba-9149-8b226cc00acb)

## Database picker [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/5d4b6db0-b711-4056-af4e-90ee9e24ff5a)

## Table selector and filter [Working]
![image](https://github.com/rdmax/data-analysis/assets/19284346/a1fc928d-4505-4bfb-af49-aad190465616)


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