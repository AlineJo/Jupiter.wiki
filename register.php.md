	<?php
	session_start();

	include_once("user.php");

	if(isset($_POST["OK"]))
	{
		
	$user_name =$_POST["in_user_name"];
	$password =$_POST["in_password"];
				


	$u = new User();

	$u->login($user_name,$password);

		
	}


	class RegisterPage
	{
	  static function content()
	{
		
	echo <<< c1

	<script src="ajax/ajax.js"></script>

	<form action="handler_register.php" method="POST">

	Username : <input type="text" name="in_user_name" id="in_user_name" oninput="fastCheck('user');" required />
	<span id="area_user" > </span>
	<br>
	<br>

	Email : <input type="email" name="in_email" />

	<br>
	<br>


	Role: <select name="in_role">
	<option value="user"> Normal User </option>
	<option value="developer"> Devloper </option> 
	</select>


	<br>
	<br>

	Password : <input type="password" name="in_password" id="in_password"  required/>

	<br>
	<br>

	Verify Password : <input type="password" name="in_re_password"  id="in_re_password" oninput="fastCheck('pass');"  required/>
	<span id="area_re_pass" > </span>
	<br>
	<br>



	<br>
	<br>

	<input type="reset" value="clear">

	<button name="OK" > Register </button>

	</form>
	c1;
		
	}//function content()
	  
		
	}//class LoginPage

	$L =new RegisterPage();

	$L->content();

	?>

