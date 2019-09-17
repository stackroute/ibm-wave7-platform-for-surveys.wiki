# NEO4J
Neo4j is the world's most popular graph database management system (DBMS). It is also one of the most popular NoSQL database systems, as well as one of the more popular DBMSs of any category.
### What does Neo4j Look Like?
Neo4j stores and presents data in the form of a graph. Data is represented by nodes and relationships between those nodes.

Neo4j databases (as with any graph database) are a lot different to relational databases such as MS Access, SQL Server, MySQL, etc. Relational databases use tables, rows, and columns to store data. They also present data in a tabular fashion.

Neo4j doesn't use tables, rows, or columns to store or present data.

 # Download Neo4j
First, download a copy of Neo4j from the Neo4j download page. 

[neo4j](https://neo4j.com/download/)

To download, simply click the Download button. Your download should start automatically.

# Install Neo4j
Once the file has downloaded, you can install Neo4j.
### Linux/UNIX Install (tar)
1. Open up your terminal/shell.
1. Extract the contents of the archive, 
   For example,**tar -xf neo4j-enterprise-2.3.1-unix.tar.gz**  the top level directory is referred to as 
   NEO4J_HOME
1. Run Neo4j using $NEO4J_HOME/bin/neo4j console. Instead of ‘neo4j console’, you can use neo4j start to start 
   the server process in the background.
1. Visit http://localhost:7474 in your web browser.
1. Change the password for the neo4j account.
