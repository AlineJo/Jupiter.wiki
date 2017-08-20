	<?php
	session_start();


	include_once("connect.php");

	class HandlerPage
	{
	  
		static function insertData()
		{   
		   
			if(isset($_POST["in_password"]))
			{
				
			$DB = new Connection();
			$DB = $DB-> connectToDB();
				
			  
			
		$sqlNewUser="INSERT INTO users(user_name,email, role, password) Values(:uname,:emal,:role,:pass)";    
			  
		$stmt = $DB->prepare($sqlNewUser);
		
	   $stmt->bindParam(':uname',$_POST["in_user_name"]);  
		$stmt->bindParam(':emal',$_POST["in_email"]);  
		$stmt->bindParam(':role',$_POST["in_role"]);  
		$stmt->bindParam(':pass',$_POST["in_password"]);      
			
	   
		   
		  
			
	   if( $stmt->execute())
	   {
			$stmt->execute();
			 header("location:login.php");
		   
	   }
			
		   }//isset($_POST)   
	  
			
		}
		//insertData()
		
	}
	//class Index

	HandlerPage:: InsertData();
















	?>