<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title> center; Estilizando formulários com CSS </title>
	<link rel="stylesheet" href="estiloformulariocss.css">
</head> 
<body> 
<form name="meuForm" method="post">
	<div class="box"> 
		<h1 style="text-align: center;">formulário de Contato</h1>
		 
		<label> <center>
			<span>Nome Completo:</span>
			 	<input type="text" class="input_text" name="nome"><br><br></center>
		</label>
 
		<label> <center>
 			<span>Email:</span>
			<input type="text" class="input_text" name="email"><br><br></center>
		 </label>
 
		<label><center>
 			<span>Assunto:</span>
			<input type="text" class="input_text" name="assunto"><br><br></center>
		</label>
 
		<label><center>
			<span>Mensagem:</span>
			<textarea class="message" name="feedback"></textarea><br>
			<input type="button" class="button" value="Enviar"></center>
		</label>           
	</div>
</form> 
</body>
</html>
