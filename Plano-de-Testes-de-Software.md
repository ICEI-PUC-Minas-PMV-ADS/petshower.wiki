# Plano de Testes de Software

Os requisitos para realização dos testes de software são:
*	Site publicado na Internet
*	Navegador da Internet - Chrome, Firefox ou Edge
*	Conectividade de Internet para acesso às plataformas (APISs)
 </br>

 Os testes funcionais a serem realizados no aplicativo são descritos a seguir. 
 </br>
 
| **Caso de Teste** 	| **CT-01 - Cadastro de Usuário** 	|
|:---:	|:---:	|
|	Requisito Associado 	| O site deve permitir que os usuários se cadastrem para agendar banhos de pet. |
| Objetivo do Teste 	| Verificar se o cadastro de usuário está funcionando corretamente. |
| Passos 	| 1) Acessar a página de cadastro de usuário. </br> 2) Preencher os campos obrigatórios (nome, e-mail, senha, etc.).</br> 3)Clicar no botão de cadastro.</br> 4)Verificar se o usuário é redirecionado para a página de sucesso de cadastro.</br> |
|Critério de Êxito | O usuário é redirecionado para a página de sucesso de cadastro e os dados do usuário são armazenados corretamente no banco de dados. |
</br>

 | **Caso de Teste** 	| **CT-02 - Confirmação de email** 	|
|:---:	|:---:	|
|	Requisito Associado 	|  O site deve solicitar a confirmação do email inserido  |
| Objetivo do Teste 	|  Verificar se email esta confirmado |
| Passos 	|  1) Acessar a página de login.</br> 2) Registrar as suas informações </br> 3) Confirmar os dados </br> 4)Clicar no hyperlink de confirmação. </br> 5)Após clicar o usuario é redirecionado para a primeira pagina. |
|Critério de Êxito |O usuário é redirecionado para a página inicial e o email estará registrado no sistema. |