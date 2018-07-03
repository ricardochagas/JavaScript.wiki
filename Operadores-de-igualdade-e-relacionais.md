<h3>Operadores de Igualdade</h3>	
	<p>
		<ul>
			<li>== Igual a<br>
				Compara valores e retorna true ou false<br>
				var x = 0<br>
				undefined<br>
				x<br>
				0<br>
				x == 0<br>
				true<br>
				x == 5<br>
				false<br>
				var nome = "joao"<br>
				undefined<br>
				nome<br>
				"joao"<br>
				nome == "joao"<br>
				true<br>
			</li>
			<li>ATENÇÃO: o JS tenta converter valores para verificar se o valor testado é igual ao outro.<br>Isto se aplica a um valor string testado e comparado a um valor number, por exemplo. Isto acontece devido ao JS ser uma linguagem com tipagem dinâmica.<br>
			var um = "1"<br>
			um<br>
			"1"<br>
			var numum = 1<br>
			numum<br>
			1<br>
			um == numum<br>
			true
			</li>
			<li>!= Diferente de<br>
			A mesma notação de igualdade serve para a diferença
			</li>
			<li>=== Igual a, e testa se é do mesmo tipo, ou seja, (valor = valor e number = number ou string = string)<br>
			um  === numum<br>
			false
			</li>
			<li>!== Diferente, mas testa se é do mesmo tipo. A mesma notação de igualdade serve para a diferença<br>
				um !== numum<br>
				true
			</li>				
		</ul>
	</p>
	<h3>Operadores Relacionais</h3>
	<p>Devemos considerar a variável num.<br>
		var num = 100<br>
		undefined<br>
		num<br>
		100<br>
		<ul>
			<li>Maior que ><br>
				num > 10<br>
				true
			</li>
			<li>Menor que <<br>
				num < 5<br>
				false
			</li>
			<li>Marior ou igual a >=<br>
				num >= 200<br>
				false
			</li>
			<li>Menor ou igual a <=<br>
				num <= 100<br>
				true
			</li>
		</ul>
	</p>