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



## E1 - Buscar Aluno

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







