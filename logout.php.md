	<?php session_start(); ?>

	<?php

	session_destroy();

	echo <<< c1
	<script> window.location="login.php"; </script>
	c1;

	?>