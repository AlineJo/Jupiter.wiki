	<?php
	session_start();


		 

	include_once("connect.php");
	include_once("user.php");
	User :: checkUserSession();  



	echo <<< content
	<button onclick="location.href='index.php'"> GO TO HOMEPAGE</button>
	<br><br>

	<form action="handler_add_item.php" method="POST">



	<table border="1.0">
	  <tr>  
	<th>Title : </th> <th> <input type="text" name="in_title" placeholder="Title"> </th> 
	 </tr> 
	 
	 <tr>
	   <th> importance : </th>
		
	  <th>  <select name="in_importance" >
			
		<option value="Urgent">Urgent </option>
		<option value="Very Important">Very Important</option>
		<option value="Important">Important</option>
		<option value="Normal">Normal</option>
		<option value="None">None</option>
		</select> </th>
	  
	  </tr>  
	  
	  
	  <tr>
	  <th>
	  Rank :
	  </th>
	  
	  <th>
	  <input type="number" name="in_rank"  value="1"/>
	  </th>
	  
	  </tr>
	  
	 <tr>
		 
	  <th> Category : </th>   
	  
	  <th> <select name="in_category" >
		 
		<option value="Assignment">Assignment</option>
	   
		
		<option value="Homework">HomeWork</option>
		<option value="Side Job">Side job</option>
		<option value="Practice">Practice</option>
		<option value="Project">Project</option>
		</select> </th>
		
	  </tr>  
		
		
	<tr>    
	<th>Deadline : </th> <th><input type="date" name="in_date_end" > </th>
	</tr> 

	<tr>    
	<th>Description : </th> <th><textarea name="in_description" cols=46 rows=8> </textarea> </th>
	</tr>

	   
	</table>

	   <input type="hidden" name="in_done_before" value="0" />
		<input type="hidden" name="in_for_now" value="show" />

	<br>
	&nbsp;&nbsp;&nbsp;&nbsp;<button name="save"> SAVE </button>


	</form>

	content;

	?>


		