**Welcome to the Public-Health-Research-Information-Tool wiki!**

This tool permits large-scale querying and collection of abstracts from the NCBI databases and auto-parses your query into a relational database.  You can use this tool to create a database in Access or MS SQL, and then query from the NCBI databases. The tool will automatically populate the tables in your database. 

The basic steps to using this tool in MS SQL are:
1. Get an MS SQL database to which you have write priveledges.
2. Review the database schema diagrams, data dictionary, and notes on database structure (see the Wiki).
3. Run the SQL code in this repo database to create the standardized tables in your database.  Be sure to edit the code to include the name of your database.
4. Use the Jupyter notebook provided to query NCBI databases. Please read through the notebook carefully, there are a few places where users need to define search terms and whatnot. We have noted this in comments in the code. 

We will share instructions and code for using the database in MS Access in the near future. 

This tool will be most useful to those who need to frequently access research over a broad topic or range of topics, and might wish to follow trends in respective research domains. We hope you find it useful!  

Note: Please be courteous to the Pubmed API.  We have set parameters in the querying code that meet the querying guidelines set forth by NCBI.  Please do not alter these parameters.  
