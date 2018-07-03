<h3>Tipos de variáveis:</h3>
	<p>
		<ul>
				<li>number:<br>
					integer, float
				</li>
				<li>string:<br>
					conjunto de caracteres dentro de aspas simples '' ou aspas duplas ""
				</li>
				<li>boolean:<br>
					true ou false
				</li>
				<li>null:<br>
					não existe e não tem valor
				</li>
				<li>undefined:<br>
					existe, mas ainda não tem valor definido
				</li>				
			</ul>	
	</p>
	<h3>Notação para uso de variável:</h3>
	<p>
		var nomedavariavel
		var nomedavariavel = valor
	</p>
	<h3>Notação para uso de objeto:</h3>
	<p>
		var nomedavariavelqueseraobjeto = {}<br>
		Objetos possuem propriedades e métodos<br><br>
		Notação para uso  da propriedade de objeto:<br>
		var pessoa = {<br>
		... altura: 1.81,<br>
		... peso: 95,<br>
		... cor: "preta"<br>	
		}<br>
		RESULTADO:<br>
		{altura: 1.81, peso: 95, cor: preta}<br>
		pessoa.altura<br>
		1.81<br>
		pessoa.cor<br>
		"preta"
	</p>
	<p>
		Para atribuir novos valores ao objeto existente basta:<br>
		chamar o objeto.propriedade = valor<br>
		pessoa.cor = "pardo"<br>
		RESULTADO:<br>
		pessoa.cor<br>
		"pardo"
	</p>
	<h3>Notação para ARRAY (No JS não usaremos arrays. Somente objetos</h3>
	<p>
		var numeros = []<br>
		undefined<br>
		numeros<br>
		[]<br>
		numeros = [1, 2, 3, 4, 5, 6]<br>
		[ 1,<br>
		  2,<br>
		  3,<br>
		  4,<br>
		  5,<br>
		  6 ]<br>
		  Acessando índice da array:<br>
		  numeros[0]<br>
		  1<br>
		  numeros[1]<br>
		  2<br>
		  numeros[5]<br>
		  6<br>
		  var pessoa = []<br>
		  var pessoa.altura = [1.81]<br>
		  [1.81]<br>
		  pessoa["altura"]<br>
		  [1.81]  
	</p>