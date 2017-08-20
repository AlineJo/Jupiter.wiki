	<?php

	class Connection
	{
		
			public function connectToDB()
		   {
			
	$host='localhost';
	$db = 'todo';
	$username = 'root';
	$password = '';

	$hostAndDB = "mysql:host=$host;dbname=$db";
				
		try
		{
			return new PDO($hostAndDB, $username,$password);
		}

		catch (PDOException $e)
		{
		echo $e->getMessage();
		}
		
	}


	}

	?>