**PDO** means **PHP Data Objects**. PDO supports most of the Database divers such as MySQL, MS SQL Server, Oracle, SQL Lites...etc.If so, I prefer to use PDO objects to connect to Database servers and access data. 

Here is a sample Class and function which connects to a MySQL Server.

````php
class DBConnect{
	private $pdo;
	
	function __construct(){
		
	}
	
	function connect() {			
		try {
			$this->pdo= new PDO('mysql:host=127.0.0.1;dbname=demodb;port=3306','username','password');
		}catch (PDOException $e) {			
			echo "Failed to connect to MySQL: " . $e->getMessage();
		}
		return $this->pdo;			
	}		
	
}
````
the function **connect** returns the PDO object.