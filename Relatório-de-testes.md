# INTRODUÇÃO
O objetivo deste documento é fornecer uma visão geral dos testes a serem realizados para cada caso de uso. São identificadas condições de teste a partir da especificação de caso de uso.

## E1 - Adicionar Aluno

### Tabela de Cenários:

| Cenários | | |
|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1|
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2|

### Tabela de Decisão:

| Id Cenário | 1 | 2 | 3 |
|--|--|--|--|
| Selecionar Cadastrar Aluno | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | |
| Dados Inválidos | Não | Sim | |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar filiação | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação na Adição de um Aluno

### Procedimentos:
 - O Aluno ou Professor solicita filiação de um aluno.
 - O Secretário seleciona a opção “Cadastrar Aluno” do sistema.

### Testes:

**Cenário de teste:** 1 (Inserir dados válidos)

**Descrição:** Inserir dados válidos ao adicionar um Aluno

**Resultado esperado:** 
 - O Sistema confirma a filiação do Aluno 
 - O Sistema fornece o número de filiado


**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 1 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:









**Cenário de teste:** 2 (Inserir dados inválidos)

**Descrição:** Inserir dados inválidos ao adicionar um Aluno

**Resultado esperado:** 
 - O Sistema informa que dados inválidos foram fornecidos
 - O Sistema solicita que os dados sejam corrijidos.

**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 2 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:










**Cenário de teste:** 3 (Inserir dados insuficientes)

**Descrição:** Inserir dados insuficientes ao adicionar um Aluno

**Resultado esperado:** 
 - O Sistema informa que dados obrigatórios não foram fornecidos
 - O Sistema solicita que os dados sejam fornecidos.


**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 3 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:



## E2 - Buscar Aluno

### Tabela de Cenários:

| Cenários | | |
|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1|


### Tabela de Decisão:

| Id Cenário | 1 | 2 |
|--|--|--|
| Selecionar Buscar Aluno | Sim | Sim |
| Dados Válidos | Sim | Não | 
| Dados Inválidos | Não | Sim | 
| Pós-Condição | Retornar lista de Alunos | Informar nenhum aluno encontrado |

**Objetivo:** Verificação da Busca de um Aluno

### Procedimentos:
 - O Secretário seleciona a opção “Pesquisar Aluno"

### Testes:

**Cenário de teste:** 1 (Inserir dados válidos)

**Descrição:** Buscar um Aluno préviamente cadastrado

**Resultado esperado:** 
 - O Sistema retorna uma lista de alunos


**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 1 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:


**Cenário de teste:** 2 (Inserir dados inválidos)

**Descrição:** Buscar um Aluno que não foi cadastrado

**Resultado esperado:** 
 -  Sistema informa que nenhum aluno foi encontrado


**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 2 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:





## E3 - Atualizar Aluno

### Tabela de Cenários:

| Cenários | | | |
|--|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1|
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2|
| Cenário 4 | Fluxo principal | Fluxo Alternativo 3|
| Cenário 5 | Fluxo principal | Fluxo Alternativo 1 | Fluxo Alternativo 2|
| Cenário 6 | Fluxo principal | Fluxo Alternativo 1 | Fluxo Alternativo 3|
### Tabela de Decisão:

| Id Cenário | 1 | 2 | 3 | 4 | 5 | 6 |
|--|--|--|--|--|--|--|
| Selecionar Atualizar Aluno | Sim | Sim | Sim | Sim | Sim | Sim |
| Procurar Aluno | Não | Sim | Não | Não | Sim | Sim |
| Novos Dados Válidos | Sim | Sim | Não |  | Não | |
| Novos Dados Inválidos | Não | Não | Sim | | Sim| |
| Pós-Condição | Confirmar alteração | Confirmar alteração | Informar dados inválidos | Informar dados obrigatórios insuficientes | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação da Adição de um Aluno

### Procedimentos:
 - O Secretário seleciona a opção “Atualizar Aluno” no sistema

### Testes:

**Cenário de teste:** 1 (Inserir dados válidos sem pesquisar o aluno)

**Descrição:** Inserir dados válidos ao atualizarr um Aluno sem pesquisar por ele

**Resultado esperado:** 
 - O Sistema confirma a atualização do Aluno 

**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 1 </td>
  </tr>
  <tr>
    <th align="left">Novo Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:



**Cenário de teste:** 2 (Inserir dados válidos pesquisando o aluno)

**Descrição:** Inserir dados válidos ao atualizarr um Aluno pesquisando por ele

**Resultado esperado:** 
 - O Sistema confirma a atualização do Aluno 

**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 2 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar aluno</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar aluno</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:


**Cenário de teste:** 3 (Inserir dados inválidos sem pesquisar o aluno)

**Descrição:** Inserir dados inválidos ao atualizarr um Aluno sem pesquisar por ele

**Resultado esperado:** 
 - O Sistema Informar que os dados são inválidos

**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 3 </td>
  </tr>
  <tr>
    <th align="left">Novo Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:


**Cenário de teste:** 4 (Inserir dados insuficientes sem pesquisar o aluno)

**Descrição:** Inserir dados insuficientes ao atualizarr um Aluno sem pesquisar por ele

**Resultado esperado:** 
 - O Sistema Informar que os dados obrigatórios são insuficientes

**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 4 </td>
  </tr>
  <tr>
    <th align="left">Novo Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:


**Cenário de teste:** 5 (Inserir dados inválidos pesquisando o aluno)

**Descrição:** Inserir dados inválidos ao atualizarr um Aluno pesquisando por ele

**Resultado esperado:** 
 - O Sistema Informar que os dados são inválidos 

**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 5 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar aluno</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar aluno</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:






**Cenário de teste:** 6 (Inserir dados insuficientes pesquisando o aluno)

**Descrição:** Inserir dados insuficientes ao atualizarr um Aluno pesquisando por ele

**Resultado esperado:** 
 - O Sistema Informar que os dados obrigatórios são insuficientes 

**Resultado obtido:** 

<table>
  <tr>
    <th align="left">Id Cenário</th>
    <td> 6 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar aluno</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar aluno</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Nome</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 1</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Órgão Expedidor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Estado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CEP</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado encontrado</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> </td>
  </tr>
</table>

Print:















