First create a class to connect to Database server, for example,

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

then create an object of **DBConnect ** class and assign the PDO object to a variable, then put the **INSERT** statement in PDO object's **prepare** function, after all execute the prepared statement using the **execute** function, if the insertion success the execute function returns **TRUE** else **FALSE**.

````php
	$db = new DbConnect();
	$pdo = $db->connect();
	$stmt = $pdo->prepare("INSERT INTO User_Account(Email,Password,CreatedOn,Status) values(:email, :password, NOW(),1)");		
	$result = $stmt->execute(array(':email'=>$email,':password'=>$password));	

````