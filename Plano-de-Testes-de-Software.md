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
</br>

 | **Caso de Teste** 	| **CT-03 - Login** 	|
|:---:	|:---:	|
|	Requisito Associado 	|  O site deve permitir que o usuário realize o login no site  |
| Objetivo do Teste 	| Verificar que o login está funcionando corretamente |
| Passos 	|  1) Acessar a página de login.</br> 2) Preencher as suas informações </br> 3) Confirmar os dados </br> 4)Clicar no botão de login.  |
|Critério de Êxito |O usuário é redirecionado para a página inicial |
</br>

 | **Caso de Teste** 	| **CT-04 - Cadastro de tosador/banhista** 	|
|:---:	|:---:	|
|	Requisito Associado 	|  O site deve adicionar um novo tosador/banhista no sistema e mostrar na tabela  |
| Objetivo do Teste 	|  Adicionar um novo tosador/banhista |
| Passos 	|  1) Acessar o site como ADMIN.</br> 2) Clicar em Tosador/Banhista </br> 3) Preencher os dados </br> 4)Clicar no botão de cadastrar. </br> 5)Após clicar o tosador/banhista será adicionado na tabela ao lado. |
|Critério de Êxito | O tosador/banhista irá aparecer na tabela ao lado do campo preenchido |
</br>

 | **Caso de Teste** 	| **CT-05 - Cadastro de PET** 	|
|:---:	|:---:	|
|	Requisito Associado 	|  O site deve adicionar um novo pet no sistema e mostrar na tabela  |
| Objetivo do Teste 	|  Adicionar um novo PET |
| Passos 	|  1) Acessar o site como um usuario COMUM .</br> 2) Clicar em PET </br> 3) Preencher os dados </br> 4)Clicar no botão de cadastrar. </br> 5)Após clicar o PET será adicionado na tabela ao lado. |
|Critério de Êxito | O PET irá aparecer na tabela ao lado do campo preenchido |
</br>

 | **Caso de Teste** 	| **CT-06 - Cadastro de agendamento** 	|
|:---:	|:---:	|
|	Requisito Associado 	|  O site deve adicionar um novo agendamento no sistema e mostrar na tabela  |
| Objetivo do Teste 	|  Adicionar um novo agendamento |
| Passos 	|  1) Acessar o site como um usuario COMUM .</br> 2) Clicar em agendamento </br> 3) Preencher os dados </br> 4)Clicar no botão de cadastrar. </br> 5)Após clicar o agendamento será adicionado na tabela ao lado. |
|Critério de Êxito | O agendamento irá aparecer na tabela ao lado do campo preenchido |
</br>