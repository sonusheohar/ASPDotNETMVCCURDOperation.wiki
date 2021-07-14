# # Welcome to the ASP Dot NET MVC CURD Operation wiki!

## ASP.NET MVC Architecture

* Create database and table and also write Stored Procedure.
* Create a Project and give its name(e.g. Test_Project).
* Create Model,BAL,DAL as a class library.
* Add reference of model into BAL,DAL and Project name and DAL into BAL and Project name.
* Create model class for every table in Model that we created in a database.
* Add two folders 'IServices' and 'Services' in BAL and three folders 'Infrastructure','IRepository' and 'Repository' in DAL.
* Install Unity MVC5
* Add connectivity with database.
* Now will work with DAL:
1. Create connection string in 'web.cinfig.'
2. Add 'System.configuration' in DAL
3. Install 'dapper' into DAL.
4. Create Interface IDBConnectionFactory and add namespace (using.System.data)
5. Create class DBConnectionFactory and consume the propery of IDBConnectionFactory in it(Inherit) and implement the body of interface under this class.
6. Add interface into IRepository.
7. Add class into Repository and consume the property of interface(IRepository) under this class.


* Now we will work with BAL:
1. Create interface IServices 
2. Create class Services and implement IServices under this class.

* Now we will work with Controller:
1. Create refrance variable of Service class because Controller call the BAL.  

* Unity:Register all the Services,Repository and Infras* tructure under Unity MVC5.
* Now,user can add the data and finally it will save into database.