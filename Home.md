# Welcome to the ASP Dot NET MVC CURD Operation wiki!


**1.Create database and table and also write Stored Procedure.**
2.Create a Project and give its name(e.g. Test_Project).
3.Create Model,BAL,DAL as a class library.
4.Add reference of model into BAL,DAL and Project name and DAL into BAL and Project name.
5.Create model class for every table in Model that we created in a database.
6.Add two folders 'IServices' and 'Services' in BAL and three folders 'Infrastructure','IRepository' and 'Repository' in DAL.
7.Install Unity MVC5
8.Add connectivity with database.
9.Now will work with DAL:
        a.Create connection string in 'web.cinfig.'
	b.Add 'System.configuration' in DAL
	c.Install 'dapper' into DAL.
        d.Create Interface IDBConnectionFactory and add namespace (using.System.data)
        e.Create class DBConnectionFactory and consume the propery of IDBConnectionFactory in it(Inherit) 
          and implement the body of interface under this class.
	f.Add interface into IRepository.
	g.Add class into Repository and consume the property of interface(IRepository) under this class.

9.Now we will work with BAL:
        a.Create interface IServices 
        b.Create class Services and implement IServices under this class.

10.Now we will work with Controller:
        a.Create refrance variable of Service class because Controller call the BAL.

11.Unity:Register all the Services,Repository and Infrastructure under Unity MVC5.
12.Now,user can add the data and finally it will save into database.
        



      

