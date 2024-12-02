# INTRODUÇÃO
O objetivo deste documento é fornecer uma visão geral dos testes a serem realizados para cada caso de uso. São identificadas condições de teste a partir da especificação de caso de uso.

# TESTES CAIXA-PRETA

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
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar filiação | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação da adição de um Aluno

### Procedimentos:
 - Selecione a opção "Novo Aluno".
 - Preencha os campos com as informações do Aluno.
 - Selecione o botão "Cadastrar".

### Testes:

#### **Cenário de teste 1:**  Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar um Aluno

**Resultado esperado:** 
 - O sistema confirma a filiação do Aluno.
 - O sistema fornece o número de filiado.

##### **Caso de teste 01:**

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 01 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> Nome: André Pedro </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> 2024/001234-SP </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> Andresp@gmail.com </td>
  </tr>
  <tr>
    <th align="left">RG</th>
    <td> 12.345.678-9 </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> 169.320.408-83 </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> 7 de nov de 2002</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> CBJ </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 12345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> rua </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> bairro </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> estado </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 126 </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> cidade </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576 </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Aluno cadastrado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema funcionou como deveria</td>
  </tr>
</table>

Print:


![cadastrar aluno dados validos](https://github.com/user-attachments/assets/e5460050-9ecd-4411-9d50-e76a6013a012)


#### **Cenário de teste 2:** Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Aluno.

**Resultado esperado:** 
 - O sistema informa que dados inválidos foram fornecidos.
 - O sistema solicita que os dados sejam corrigidos.

##### **Caso de teste 02:**

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> 154658 </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> oi </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> abc </td>
  </tr>
  <tr>
    <th align="left">RG</th>
    <td> afg </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> trew </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> opuy </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> 27 de nov de 2026</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> 45 </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> uyt </td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> 4579</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> 1 </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> 2 </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> a </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> 3 </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 4 </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Aluno cadastrado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria </td>
  </tr>
</table>

Print:



![cadastrar aluno dados invalidos](https://github.com/user-attachments/assets/9c32d6e2-ed17-4192-9cc3-2b29ddc1bd11)




#### **Cenário de teste 3:** Inserir dados insuficientes

**Descrição:** Inserir dados insuficientes ao adicionar um Aluno.

**Resultado esperado:** 
 - O sistema informa que dados obrigatórios não foram fornecidos.
 - O sistema solicita que os dados sejam fornecidos.

##### **Caso de teste 03:**

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 03 </td>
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
    <th align="left">RG</th>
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
    <th align="left">Resultado obtido</th>
    <td> Aluno cadastrado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria </td>
  </tr>
</table>

Print:

![cadastrar aluno dados insuficientes](https://github.com/user-attachments/assets/dbd67b70-ed03-4a11-aaf0-4250a7730ad6)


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
| Pós-Condição | Retornar lista de Alunos | Informar nenhum Aluno encontrado |

**Objetivo:** Verificação da Busca de um Aluno

### Procedimentos:
 - O Secretário seleciona a opção “Buscar Aluno"
 - Preencha os campos de busca
 - Selecione o botão "Buscar"

### Testes:

#### **Cenário de teste 1:** Inserir dados válidos

**Pré-condições:**
 - Assegure que o aluno esteja cadastrado.

**Descrição:** Buscar um Aluno previamente cadastrado.

**Resultado esperado:** 
 - O sistema retorna uma lista de Alunos.

##### **Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 01 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> André Pedro</td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> A busca retornou o Aluno pesquisado</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema funcionou como deveria</td>
  </tr>
</table>

Print:

![buscar aluno dados validos](https://github.com/user-attachments/assets/e850a0bb-cb93-4c72-bfe0-f4ea1aede702)

#### **Cenário de teste 2:** Inserir dados inválidos

**Pré-condições:**
 - Assegure que o aluno não esteja cadastrado.

**Descrição:** Buscar um Aluno que não foi cadastrado.

**Resultado esperado:** 
 - O sistema informa que nenhum Aluno foi encontrado.


##### **Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> Victor </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> O sistema não retornou nada, mas não informou que não encontrou nenhum Aluno</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:

![buscar aluno dados invalidos](https://github.com/user-attachments/assets/c7625f9f-693d-47a2-b8b1-9b42f7ef0527)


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
| Novos Dados Inválidos | Não | Não | Sim | | Sim | |
| Novos Dados Insuficientes | Não | Não | Não | Sim | Não | Sim |
| Pós-Condição | Confirmar alteração | Confirmar alteração | Informar dados inválidos | Informar dados obrigatórios insuficientes | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação da Atualização de um Aluno.

### Pré-condições:
 - Assegure que o aluno esteja cadastrado.

### Testes:

#### **Cenário de teste 1:** Inserir dados válidos sem pesquisar o Aluno.

**Descrição:** Inserir dados válidos ao atualizar um Aluno sem pesquisar por ele.

**Procedimentos:**
 - Selecione a opção "Editar Aluno" no sistema.
 - Selecione o aluno desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema confirma a atualização do Aluno.

##### **Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 01 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> André Pedro </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> 2024/001234-SP </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> Andresp@gmail.com </td>
  </tr>
  <tr>
    <th align="left">RG</th>
    <td> 12.345.678-9 </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> 169.320.408-83 </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> 7 de nov de 2002</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> CBJ </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 12345-6789</td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> ruarua </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> bairrobairro </td>
  </tr>
  <tr>
    <th align="left">Novo Estado</th>
    <td> estadoestado </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> 26 </td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> cidadecidade </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576 </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Aluno atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema funcionou como deveria</td>
  </tr>
</table>

Print:

![atualizar aluno dados validos](https://github.com/user-attachments/assets/a91d8655-2d82-4f8d-a42a-cd2a8c03f66f)

#### **Cenário de teste 2:** Inserir dados válidos pesquisando o Aluno

**Descrição:** Inserir dados válidos ao atualizar um Aluno pesquisando por ele.

**Procedimentos:**
 - Selecione a opção "Editar Aluno" no sistema.
 - Preencha os campos de busca com as informações do aluno.
 - Selecione o botão "Buscar".
 - Selecione o aluno desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema confirma a atualização do Aluno. 

##### **Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar Aluno</th>
    <td> André Pedro </td>
  </tr> 
  <tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar Aluno</th>
    <td>  </td>
  </tr> 
  <tr>
  <tr>
    <th align="left">Nome</th>
    <td> André Pedro </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> 2024/001234-SP </td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td> Andrepedrosp@gmail.com </td>
  </tr>
  <tr>
    <th align="left">RG</th>
    <td> 12.345.678-9 </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> 169.320.408-83 </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> 7 de nov de 2002</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> CBJ </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 12345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> ruarua </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> bairrobairro </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> estadoestado </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 26 </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> cidadecidade </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576 </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Aluno atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema funcionou como deveria</td>
  </tr>
</table>


Print:

![atualizar aluno dados validos pesquisando aluno](https://github.com/user-attachments/assets/5ef8a1df-4966-419a-b947-01a28c5c75b7)

#### **Cenário de teste 3:** Inserir dados inválidos sem pesquisar o Aluno

**Descrição:** Inserir dados inválidos ao atualizar um Aluno sem pesquisar por ele.

**Procedimentos:**
 - Selecione a opção "Editar Aluno" no sistema.
 - Selecione o aluno desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados são inválidos.


##### **Caso de teste 03:** 


<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 03 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> André Pedro </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> 2024/001234-SP </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> Andrepedrosp@gmail.com </td>
  </tr>
  <tr>
    <th align="left">RG</th>
    <td> 12.345.678-9 </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> ko </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> 7 de nov de 2002</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> CBJ </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 12345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> ruarua </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> bairrobairro </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> estadoestado </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 26 </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> cidadecidade </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576 </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Aluno atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:


![atualizar aluno dados invalidos nao pesquisando aluno](https://github.com/user-attachments/assets/a83d5bb2-d8f3-4150-b2dc-fb5423ca6345)



#### **Cenário de teste 4:** Inserir dados insuficientes sem pesquisar o Aluno

**Descrição:** Inserir dados insuficientes ao atualizar um Aluno sem pesquisar por ele.

**Procedimentos:**
 - Selecione a opção "Editar Aluno" no sistema.
 - Selecione o aluno desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados obrigatórios são insuficientes.

##### **Caso de teste 04:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 04 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> André Pedro </td>
  </tr>
  <tr>
    <th align="left"> Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> Andrepedrosp@gmail.com </td>
  </tr>
  <tr>
    <th align="left">Novo RG</th>
    <td>  </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> ko </td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> 7 de nov de 2002</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> CBJ </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 12345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> ruarua </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> bairrobairro </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> estadoestado </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 26 </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> cidadecidade </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576 </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Aluno atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:


![atualizar aluno dados insuficiente nao pesquisando aluno](https://github.com/user-attachments/assets/0170575a-5925-4c80-a3a8-d202834a243c)


#### **Cenário de teste 5:** Inserir dados inválidos pesquisando o Aluno

**Descrição:** Inserir dados inválidos ao atualizar um Aluno pesquisando por ele.

**Procedimentos:**
 - Selecione a opção "Editar Aluno" no sistema.
 - Preencha os campos de busca com as informações do aluno.
 - Selecione o botão "Buscar".
 - Selecione o aluno desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados são inválidos.

##### **Caso de teste 05:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 05 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar Aluno</th>
    <td> André Pedro </td>
  </tr> 
  <tr>
    <th align="left">Registro FPIJ ao buscar Aluno</th>
    <td>  </td>
  </tr>  
  <tr>
    <th align="left">Nome</th>
    <td> André Pedro </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> 2024/011234-SP </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> Andrepedrosp@gmail.com </td>
  </tr>
  <tr>
    <th align="left"> RG</th>
    <td> 12.345.678-9 </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> ko </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td> oito </td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> CBJ </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 12345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> ruarua </td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> bairrobairro </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> estadoestado </td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 26 </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> cidadecidade </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576 </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Aluno atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:


![atualizar aluno dados invalidos pesquisando aluno](https://github.com/user-attachments/assets/7e463a86-8dad-42f4-918c-5e3e7b44f14c)



#### **Cenário de teste 6:** Inserir dados insuficientes pesquisando o Aluno

**Descrição:** Inserir dados insuficientes ao atualizar um Aluno pesquisando por ele.

**Procedimentos:**
 - Selecione a opção "Editar Aluno" no sistema.
 - Preencha os campos de busca com as informações do aluno.
 - Selecione o botão "Buscar".
 - Selecione o aluno desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados obrigatórios são insuficientes. 

##### **Caso de teste 06:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 06 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar Aluno</th>
    <td> 154658 </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar Aluno</th>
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
    <th align="left">Novo RG</th>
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
    <th align="left">Resultado obtido</th>
    <td> Aluno atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria </td>
  </tr>
</table>

Print:


![atualizar aluno dados insuficiente pesquisando aluno](https://github.com/user-attachments/assets/dc036923-8d36-4739-b137-3e0b20a669aa)





## E4 - Adicionar Professor

### Tabela de Cenários:

| Cenários | | | |
|--|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1|
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2|
| Cenário 4 | Fluxo principal | Fluxo Alternativo 3|
| Cenário 5 | Fluxo principal | Fluxo Alternativo 1| Fluxo Alternativo 2|
| Cenário 6 | Fluxo principal | Fluxo Alternativo 1| Fluxo Alternativo 3|

### Tabela de Decisão:

| Id Cenário | 1 | 2 | 3 | 4 | 5 | 6 |
|--|--|--|--|--|--|--|
| Selecionar Cadastrar Professor | Sim | Sim | Sim | Sim | Sim | Sim |
| Buscar Filiado | Não | Sim | Não | Não | Sim | Sim |
| Dados Válidos | Sim | Sim | Não |  | Não | |
| Dados Inválidos | Não | Não | Sim | | Sim | |
| Dados Insuficientes | Não | Não | Não | Sim | Não | Sim |
| Pós-Condição | Confirmar cadastro | Confirmar cadastro | Informar dados inválidos | Informar dados obrigatórios insuficientes | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação na Adição de um Professor.

### Testes:

**Cenário de teste 1:** Inserir dados válidos.

**Descrição:** Inserir dados válidos ao adicionar um Professor.

**Procedimetos:**
  - Selecione a opção "Novo Professor".
  - Selecione o botão "No".
  - Preencha os campos com as informações do professor.
  - Selecione o botão "Cadastrar".

**Resultado esperado:** 
 - O sistema confirma o cadastro do Professor.
 - O sistema fornece o número de filiado.


**Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td>01</td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td>João Silva</td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td>2024/987654-SP</td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td>joao.silva@gmail.com</td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td>98.765.432-1</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321 </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td>169.320.408-83</td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td>15 de jul de 1990</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td>CBJ</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td>2345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td>Rua das Flores</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td>Centro</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td>SP</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td>123</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td>São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td>28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td>Professor cadastrado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema funcionou como deveria</td>
  </tr>
</table>

Print:



![cadastrar professor dados validos](https://github.com/user-attachments/assets/101504bc-a81b-4349-a7d2-5d4ebc98d070)






**Cenário de teste 2:** Inserir dados válidos pesquisando por filiado.

**Descrição:** Inserir dados válidos pesquisando por um professor já cadastrado como filiado.

**Pré-condições:**
  - Assegure que o professor esteja cadastrado como filiado.

**Procedimetos:**
  - Selecione a opção "Novo Professor".
  - Selecione o botão "Yes".
  - Preencha os campos de busca com as informações do professor.
  - Selecione o botão "Buscar".
  - Selecione o professor desejado.
  - Preencha os campos com as informações do professor.
  - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema confirma o cadastro do Professor.
 - O sistema fornece o número de filiado.

**Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar filiado</th>
    <td> André Pedro</td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar filiado</th>
    <td> </td>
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
    <th align="left">Resultado obtido</th>
    <td> Não é possivel realizar a busca por filiado, no lugar ele busca professores já cadastrados</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:


![cadastrar professor dados validos filiado](https://github.com/user-attachments/assets/b1f38e7c-d3a1-427c-921f-9fd3717412ad)

#### **Cenário de teste 3:** Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Professor.

**Procedimetos:**
  - Selecione a opção "Novo Professor".
  - Selecione o botão "No".
  - Preencha os campos com as informações do professor.
  - Selecione o botão "Cadastrar".

**Resultado esperado:** 
 - O sistema informa que dados inválidos foram fornecidos.
 - O sistema solicita que os dados sejam corrijidos.

##### **Caso de teste 03:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 03 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> hg </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> hgggd4</td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> gdr</td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td> re24</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> iu343</td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> fh3</td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td> ff24</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> vc423</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> wad432</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> we</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> saq3</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> 3edwq</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 3ew</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> wd333e2</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> sd</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Professor cadastrado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:

![cadastrar professor dados invalidos ](https://github.com/user-attachments/assets/65d267e8-7338-4083-8a9e-86378d29149e)

#### **Cenário de teste 4:** Inserir dados insuficientes

**Descrição:** Inserir dados insuficientes ao adicionar um Professor.

**Procedimetos:**
  - Selecione a opção "Novo Professor".
  - Selecione o botão "No".
  - Preencha os campos com as informações do professor.
  - Selecione o botão "Cadastrar".

**Resultado esperado:** 
 - O sistema informa que dados obrigatórios não foram fornecidos.
 - O sistema solicita que os dados sejam fornecidos.


##### **Caso de teste 04:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 04 </td>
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
    <th align="left">Resultado obtido</th>
    <td> Professor cadastrado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:

![cadastrar professor dados insuficientes](https://github.com/user-attachments/assets/505dba39-e4e3-486b-a989-0e6fb9471a22)

#### **Cenário de teste 5:** Inserir dados inválidos pesquisando por filiado.

**Descrição:** Inserir dados inválidos pesquisando por um professor já cadastrado como filiado.

**Pré-condições:**
  - Assegure que o professor esteja cadastrado como filiado.

**Procedimetos:**
  - Selecione a opção "Novo Professor".
  - Selecione o botão "Yes".
  - Preencha os campos de busca com as informações do professor.
  - Selecione o botão "Buscar".
  - Selecione o professor desejado.
  - Preencha os campos com as informações do professor.
  - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema informa que dados inválidos foram fornecidos.
 - O sistema solicita que os dados sejam corrigidos.

##### **Caso de teste 05:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 05 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar filiado</th>
    <td> André Pedro </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar filiado</th>
    <td> </td>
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
    <th align="left">Resultado obtido</th>
    <td> Não é possivel realizar a busca por filiado, no lugar ele busca professores já cadastrados</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:


![cadastrar professor dados validos filiado](https://github.com/user-attachments/assets/b1f38e7c-d3a1-427c-921f-9fd3717412ad)


#### **Cenário de teste 6:** Inserir dados insuficientes pesquisando por filiado

**Descrição:** Inserir dados insuficientes pesquisando por um professor já cadastrado como filiado

**Pré-condições:**
  - Assegure que o professor esteja cadastrado como filiado.

**Procedimetos:**
  - Selecione a opção "Novo Professor".
  - Selecione o botão "Yes".
  - Preencha os campos de busca com as informações do professor.
  - Selecione o botão "Buscar".
  - Selecione o professor desejado.
  - Preencha os campos com as informações do professor.
  - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema informa que dados obrigatórios não foram fornecidos
 - O sistema solicita que os dados sejam fornecidos.

##### **Caso de teste 06:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 06 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar filiado</th>
    <td> André Pedro</td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar filiado</th>
    <td> </td>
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
    <th align="left">Resultado obtido</th>
    <td> Não é possivel realizar a busca por filiado, no lugar ele busca professores já cadastrados</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:


![cadastrar professor dados validos filiado](https://github.com/user-attachments/assets/b1f38e7c-d3a1-427c-921f-9fd3717412ad)


## E5 - Buscar Professor

### Tabela de Cenários:

| Cenários | | |
|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1|


### Tabela de Decisão:

| Id Cenário | 1 | 2 |
|--|--|--|
| Selecionar Buscar Professor | Sim | Sim |
| Dados Válidos | Sim | Não | 
| Dados Inválidos | Não | Sim | 
| Pós-Condição | Retornar lista de Professores | Informar nenhum Professor encontrado |

**Objetivo:** Verificação da Busca de um Professor.


### Pré-condições:
 - Assegure que o professor esteja cadastrado.

### Procedimentos:
 - Selecione a opção "Buscar Professor".
 - Preencha os campos com as informaçòes do professor.
 - Selecione o botão "Buscar".

### Testes:

#### **Cenário de teste 1:** Inserir dados válidos

**Descrição:** Buscar um Professor previamente cadastrado.

**Resultado esperado:** 
 - O sistema retorna uma lista de Professor.


##### **Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 01 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> João Silva </td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> A busca retornou o aluno pesquisado </td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema funcionou como deveria</td>
  </tr>
</table>

Print:

![buscar professor dados validos](https://github.com/user-attachments/assets/ca8881b3-a740-4ba4-9104-8014cdde03d0)



#### **Cenário de teste 2:** Inserir dados inválidos

**Descrição:** Buscar um Professor que não foi cadastrado.

**Resultado esperado:** 
 - O sistema informa que nenhum Professor foi encontrado.


##### **Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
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
    <th align="left">Resultado obtido</th>
    <td> O sistema não retornou nada, mas não informou que não encontrou nenhum professor</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:


![buscar professor dados invalidos](https://github.com/user-attachments/assets/0d175de9-e4c0-432b-83c5-0385111f54da)



## E6 - Atualizar Professor

### Tabela de Cenários:

| Cenários | | | |
|--|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2 |
| Cenário 4 | Fluxo principal | Fluxo Alternativo 3 |
| Cenário 5 | Fluxo principal | Fluxo Alternativo 1 | Fluxo Alternativo 2 |
| Cenário 6 | Fluxo principal | Fluxo Alternativo 1 | Fluxo Alternativo 3 |

### Tabela de Decisão:

| Id Cenário | 1 | 2 | 3 | 4 | 5 | 6 |
|--|--|--|--|--|--|--|
| Selecionar Atualizar Professor | Sim | Sim | Sim | Sim | Sim | Sim |
| Procurar Professor | Não | Sim | Não | Não | Sim | Sim |
| Novos Dados Válidos | Sim | Sim | Não |  | Não | |
| Novos Dados Inválidos | Não | Não | Sim | | Sim | |
| Novos Dados Insuficientes | Não | Não | Não | Sim | Não | Sim |
| Pós-Condição | Confirmar alteração | Confirmar alteração | Informar dados inválidos | Informar dados obrigatórios insuficientes | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação da Atualização de um Professor.


### Pré-condições:
 - Assegure que o professor esteja cadastrado.

**Pré-condições:**
  - Assegure que o professor esteja cadastrado como filiado.

### Testes:

#### **Cenário de teste 1:** Inserir dados válidos sem pesquisar o Professor

**Descrição:** Inserir dados válidos ao atualizar um Professor sem pesquisar por ele.

**Resultado esperado:** 
 - O sistema confirma a atualização do Professor.

**Procedimentos:**
 - Selecione a opção "Editar Professor" no sistema.
 - Selecione o professor desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

##### **Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td>01</td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td>João Silva</td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td>2024/987654-SP</td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td>joao.silva@gmail.com</td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td>98.765.432-1</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321 </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td>169.320.408-83</td>
  </tr>
  <tr>
    <th align="left">Data de Nascimento</th>
    <td>15 de jul de 1990</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td>CBJ</td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td>7564-7894</td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td>Rua das Framboesas</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td>Centro</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td>SP</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td>123</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td>São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td>28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td>Professor atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema funcionou como deveria</td>
  </tr>
</table>

Print:

![atualizar professor dados validos](https://github.com/user-attachments/assets/b7d67ef9-e72d-4c0a-9ff7-a7eccf9c6b4e)


#### **Cenário de teste 2:** Inserir dados válidos pesquisando o Professor

**Descrição:** Inserir dados válidos ao atualizar um Professor pesquisando por ele.

**Procedimentos:**
 - Selecione a opção "Editar Professor" no sistema.
 - Preencha os campos de busca com as informações do professor.
 - Selecione o botão "Buscar".
 - Selecione o professor desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema confirma a atualização do Professor.

##### **Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar Professor</th>
    <td> João Silva</td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar Professor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td>João Silva</td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td>2024/987654-SP</td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td>joao.silva@gmail.com</td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td>98.765.432-1</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321 </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td>169.320.408-83</td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td>15 de jul de 1989</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td>CBJ</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td>7564-7894</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td>Rua das Framboesas</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td>Centro</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td>SP</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td>123</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td>São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td>28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Professor atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema funcionou como deveria</td>
  </tr>
</table>

Print:


![atualizar professor dados validos pesquisando professor](https://github.com/user-attachments/assets/05a989f2-1625-4700-843e-2be4663ae498)



#### **Cenário de teste 3:** Inserir dados inválidos sem pesquisar o Professor

**Descrição:** Inserir dados inválidos ao atualizar um Professor sem pesquisar por ele.

**Procedimentos:**
 - Selecione a opção "Editar Professor" no sistema.
 - Selecione o professor desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados são inválidos.

##### **Caso de teste 3:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 03 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> hg </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> hgggd4</td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td> gdr</td>
  </tr>
  <tr>
    <th align="left">RG:</th>
    <td> re24</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> iu343</td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td> fh3</td>
  </tr>
  <tr>
    <th align="left"> Nova Data de Nascimento</th>
    <td> 27 de nov de 2036 </td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td> vc423</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> wad432</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> we</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> saq3</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> 3edwq</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 3ew</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> wd333e2</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> sd</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Professor atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:



![atualizar professor dados invalidos pesquisando professor](https://github.com/user-attachments/assets/70a41ff3-8796-4875-9829-8c858c0e47b3)



#### **Cenário de teste 4:** Inserir dados insuficientes sem pesquisar o Professor

**Descrição:** Inserir dados insuficientes ao atualizar um Professor sem pesquisar por ele.

**Procedimentos:**
 - Selecione a opção "Editar Professor" no sistema.
 - Selecione o professor desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados obrigatórios são insuficientes.

##### **Caso de teste 04:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 04 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> hg </td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td> hgggd4</td>
  </tr>
  <tr>
    <th align="left">Novo Email</th>
    <td>  </td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td>  </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> iu343</td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td>  </td>
  </tr>
  <tr>
    <th align="left"> Nova Data de Nascimento</th>
    <td> 27 de nov de 2036 </td>
  </tr>
  <tr>
    <th align="left">Novo Órgão Expedidor</th>
    <td>  </td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> wad432</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> we</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> saq3</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> 3edwq</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 3ew</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> wd333e2</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> sd</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Professor atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:

![atualizar professor dados insuficientes pesquisando professor](https://github.com/user-attachments/assets/7115cf7e-6c6a-4f7c-928b-e8df92359838)


#### **Cenário de teste 5:** Inserir dados inválidos pesquisando o Professor

**Descrição:** Inserir dados inválidos ao atualizar um Professor pesquisando por ele.

**Procedimentos:**
 - Selecione a opção "Editar Professor" no sistema.
 - Preencha os campos de busca com as informações do professor.
 - Selecione o botão "Buscar".
 - Selecione o professor desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados são inválidos.

##### **Caso de teste 05:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 05 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar Professor</th>
    <td> João Silva</td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar Professor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td>João Silva</td>
  </tr>
  <tr>
    <th align="left">Registro CBJ</th>
    <td>2024/987654-SP</td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td>joao.silva@gmail.com</td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td>abc</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321 </td>
  </tr>
  <tr>
    <th align="left">CPF</th>
    <td>169.320.408-83</td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td>15 de jul de 1989</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td>CBJ</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td>7564-7894</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td>Rua das Framboesas</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td>Centro</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td>SP</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td>123</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td>São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td>28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Professor atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:


![atualizar professor dados invalidos pesquisando professor1](https://github.com/user-attachments/assets/3ac4eb49-14b1-4373-b0b0-c5286b94adf4)




#### **Cenário de teste 6:** Inserir dados insuficientes pesquisando o Professor

**Descrição:** Inserir dados insuficientes ao atualizar um Professor pesquisando por ele.

**Procedimentos:**
 - Selecione a opção "Editar Professor" no sistema.
 - Preencha os campos de busca com as informações do professor.
 - Selecione o botão "Buscar".
 - Selecione o professor desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados obrigatórios são insuficientes.

##### **Caso de teste 06:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 06 </td>
  </tr>
  <tr>
    <th align="left">Nome ao buscar Professor</th>
    <td> João Silva</td>
  </tr>
  <tr>
    <th align="left">Registro FPIJ ao buscar Professor</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td>João Silva</td>
  </tr>
  <tr>
    <th align="left">Novo Registro CBJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Email</th>
    <td>joao.silva@gmail.com</td>
  </tr>
  <tr>
    <th align="left">Novo RG:</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321 </td>
  </tr>
  <tr>
    <th align="left">Novo CPF</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Nova Data de Nascimento</th>
    <td>15 de jul de 1989</td>
  </tr>
  <tr>
    <th align="left">Órgão Expedidor</th>
    <td>CBJ</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td>7564-7894</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td>Rua das Framboesas</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td>Centro</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td>SP</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td>123</td>
  </tr>
  <tr>
    <th align="left">Nova Cidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td>28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Professor atualizado com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:

![atualizar professor dados insuficientes pesquisando professor1](https://github.com/user-attachments/assets/2b9be891-1184-434f-842b-46cbc27ba0a1)



## E7 - Adicionar Entidade

### Tabela de Cenários:

| Cenários | | |
|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1|
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2|

### Tabela de Decisão:

| Id Cenário | 1 | 2 | 3 |
|--|--|--|--|
| Selecionar Cadastrar Entidade | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | |
| Dados Inválidos | Não | Sim | |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar filiação | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação na Adição de um Entidade

### Procedimentos:
 - Selecione a opção "Nova Entidade".
 - Preencha os campos com as informações da entidade.
 - Selecione o botão "Cadastrar".

### Testes:

#### **Cenário de teste 1:** Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar uma Entidade.

**Resultado esperado:** 
 - O sistema confirma o cadastro da Entidade.


##### **Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 01 </td>
  </tr>
  <tr>
    <th align="left">Entidade</th>
    <td> Empresa Fictícia LTDA</td>
  </tr>
  <tr>
    <th align="left">CNPJ</th>
    <td> 12.345.678/0001-90</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 2345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> Rua dos Caquis</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> Norte</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 224</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Entidade cadastrada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema funcionou como deveria </td>
  </tr>
</table>

Print:


![cadastrar entidade dados validos](https://github.com/user-attachments/assets/0a931c5a-094f-4312-ac34-8f7cdd159bdf)



#### **Cenário de teste 2:** Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar uma Entidade.

**Resultado esperado:** 
 - O sistema informa que dados inválidos foram fornecidos.
 - O sistema solicita que os dados sejam corrijidos.

##### **Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Entidade</th>
    <td> 489465</td>
  </tr>
  <tr>
    <th align="left">CNPJ</th>
    <td> hjhj</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> jlj64</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> jl8olk5</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> k</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td>k </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> k</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> trhyhy</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> kkkkkk</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> kkkkkk</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Entidade cadastrada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:

![cadastrar entidade dados invalidos](https://github.com/user-attachments/assets/ee31051e-7b31-4a15-b616-c6b831460638)






##### **Cenário de teste 3:** Inserir dados insuficientes

**Descrição:** Inserir dados insuficientes ao adicionar uma Entidade

**Resultado esperado:** 
 - O sistema informa que dados obrigatórios não foram fornecidos.
 - O sistema solicita que os dados sejam fornecidos.


##### **Caso de teste 03:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 03 </td>
  </tr>
  <tr>
    <th align="left">Entidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">CNPJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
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
    <th align="left">Resultado obtido</th>
    <td> Entidade cadastrada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:


![cadastrar entidade dados insuficientes](https://github.com/user-attachments/assets/8efaf5c2-f9eb-4d4c-815a-9b8b920f3f4f)

## E8 - Buscar Entidade

### Tabela de Cenários:

| Cenários | | |
|--|--|--|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1|


### Tabela de Decisão:

| Id Cenário | 1 | 2 |
|--|--|--|
| Selecionar Buscar Entidade | Sim | Sim |
| Dados Válidos | Sim | Não | 
| Dados Inválidos | Não | Sim | 
| Pós-Condição | Retornar lista de Entidades | Informar nenhuma Entidade encontrada |

**Objetivo:** Verificação da Busca de uma Entidade.

### Procedimentos:
 - Selecione a opção "Buscar Entidade" 
 - Preencha os campos com as informações da entidade
 - Selecione o botão "Buscar"

### Testes:

#### **Cenário de teste 1:** Inserir dados válidos

**Descrição:** Buscar uma Entidade previamente cadastrado.

**Pré-condições:**
 - Assegure que a entidade esteja cadastrada.

**Resultado esperado:** 
 - O sistema retorna uma lista de Entidades.


##### **Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 01 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> Empresa Fictícia LTDA</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> O sistema retornou a Entidade pesquisada</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema funcionou como deveria</td>
  </tr>
</table>

Print:

![buscar entidade dados validos](https://github.com/user-attachments/assets/c028fdda-14dd-46c9-b43b-4671ff02c6c1)


#### **Cenário de teste 2:** Inserir dados inválidos

**Descrição:** Buscar uma Entidade que não foi cadastrada.

**Pré-condições:**
 - Assegure que a entidade não esteja cadastrada.

**Resultado esperado:** 
 - O sistema informa que nenhuma Entidade foi encontrada.


##### **Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Nome</th>
    <td> vivo </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> O sistema não retornou nada, mas não informou que não encontrou nenhuma Entidade</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:



![buscar entidade dados invalidos](https://github.com/user-attachments/assets/eb93d23b-ba75-4848-97b6-8a4f6d2f8b59)


## E9 - Atualizar Entidade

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
| Selecionar Atualizar Entidade | Sim | Sim | Sim | Sim | Sim | Sim |
| Procurar Entidade | Não | Sim | Não | Não | Sim | Sim |
| Novos Dados Válidos | Sim | Sim | Não |  | Não | |
| Novos Dados Inválidos | Não | Não | Sim | | Sim | |
| Novos Dados Insuficientes | Não | Não | Não | Sim | Não | Sim |
| Pós-Condição | Confirmar alteração | Confirmar alteração | Informar dados inválidos | Informar dados obrigatórios insuficientes | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Objetivo:** Verificação da Atualização de uma Entidade

### Pré-condições:
 - Assegure que a entidade esteja cadastrada.

### Testes:

#### **Cenário de teste 1:** Inserir dados válidos sem pesquisar a Entidade

**Descrição:** Inserir dados válidos ao atualizarr um Aluno sem pesquisar por ele.

**Procedimentos:**
 - Selecione a opção "Editar Entidade" no sistema.
 - Selecione a entidade desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema confirma a atualização da Entidade.

##### **Caso de teste 01:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 01 </td>
  </tr>
  <tr>
    <th align="left">Nova Entidade</th>
    <td> Empresa LTDA</td>
  </tr>
  <tr>
    <th align="left">CNPJ</th>
    <td> 12.345.678/0001-90</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 2345-6789</td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> Rua dos Caquis</td>
  </tr>
  <tr>
    <th align="left">Bairro</th>
    <td> Norte</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 224</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Entidade alterada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema funcionou como deveria </td>
  </tr>
</table>

Print:


![atualizar entidade dados validos](https://github.com/user-attachments/assets/ffe01555-6015-4ef4-b92e-6e2a80e84924)


#### **Cenário de teste 2:** Inserir dados válidos pesquisando a Entidade

**Descrição:** Inserir dados válidos ao atualizar uma Entidade pesquisando por ela.

**Procedimentos:**
 - Selecione a opção "Editar Entidade" no sistema.
 - Preencha os campos de busca com as informações da entidade.
 - Selecione o botão "Buscar".
 - Selecione a entidade desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".


**Resultado esperado:** 
 - O sistema confirma a atualização da Entidade.

#### **Caso de teste 02:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 02 </td>
  </tr>
  <tr>
    <th align="left">Nome ao pesquisar a Entidade</th>
    <td> Empresa LTDA</td>
  </tr>
  <tr>
    <th align="left">Entidade</th>
    <td> Empresa LTDA</td>
  </tr>
  <tr>
    <th align="left">CNPJ</th>
    <td> 12.345.678/0001-90</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">Telefone 2</th>
    <td> 2345-6789</td>
  </tr>
  <tr>
    <th align="left">Nova Rua</th>
    <td> Rua dos Palmitos</td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> Centro</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 224</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Entidade alterada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema funcionou como deveria </td>
  </tr>
</table>

Print:

![atualizar entidade dados validos pesquisando](https://github.com/user-attachments/assets/38101c18-709f-413e-b64d-4549bda69b6c)

#### **Cenário de teste 3:** Inserir dados inválidos sem pesquisar a Entidade

**Descrição:** Inserir dados inválidos ao atualizar uma Entidade sem pesquisar por ela.

**Procedimentos:**
 - Selecione a opção "Editar Entidade" no sistema.
 - Selecione a entidade desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados são inválidos.

##### **Caso de teste 03:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 03 </td>
  </tr>
  <tr>
    <th align="left">Entidade</th>
    <td> Empresa LTDA</td>
  </tr>
  <tr>
    <th align="left">Novo CNPJ</th>
    <td> oi </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> a </td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> Rua dos Palmitos</td>
  </tr>
  <tr>
    <th align="left"> Bairro</th>
    <td> Centro</td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 224</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Entidade alterada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema não funcionou como deveria </td>
  </tr>
</table>

Print:


![atualizar entidade dados invalidos](https://github.com/user-attachments/assets/223560ba-1811-4ef0-9963-50d6856b640f)


#### **Cenário de teste 4:** Inserir dados insuficientes sem pesquisar a Entidade

**Descrição:** Inserir dados insuficientes ao atualizar uma Entidade sem pesquisar por ela.

**Procedimentos:**
 - Selecione a opção "Editar Entidade" no sistema.
 - Selecione a entidade desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados obrigatórios são insuficientes.

#### **Caso de teste 04:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 04 </td>
  </tr>
  <tr>
    <th align="left">Entidade</th>
    <td> Empresa LTDA</td>
  </tr>
  <tr>
    <th align="left">Novo CNPJ</th>
    <td>   </td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td>   </td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> Rua dos Palmitos</td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td>  </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">Número</th>
    <td> 224</td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">CEP</th>
    <td> 28492-576</td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Entidade alterada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td>O sistema não funcionou como deveria </td>
  </tr>
</table>

Print:



![atualizar entidade dados insuficientes](https://github.com/user-attachments/assets/4ca1d826-3b81-43c2-9531-4517802baebe)


#### **Cenário de teste 5:** Inserir dados inválidos pesquisando a Entidade

**Descrição:** Inserir dados inválidos ao atualizar uma Entidade pesquisando por ela.

**Procedimentos:**
 - Selecione a opção "Editar Entidade" no sistema.
 - Preencha os campos de busca com as informações da entidade.
 - Selecione o botão "Buscar".
 - Selecione a entidade desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados são inválidos.

##### **Caso de teste 05:** 

<table>
  <tr>
    <th align="left">Caso de teste 05</th>
    <td> 05 </td>
  </tr>
  <tr>
    <th align="left">Nome ao pesquisar a Entidade</th>
    <td> Empresa LTDA </td>
  </tr>
  <tr>
    <th align="left">Entidade</th>
    <td> Empresa LTDA </td>
  </tr>
  <tr>
    <th align="left">Novo CNPJ</th>
    <td> gh</td>
  </tr>
  <tr>
    <th align="left">Telefone 1</th>
    <td> 98765-4321</td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 2</th>
    <td> aw </td>
  </tr>
  <tr>
    <th align="left">Rua</th>
    <td> Rua dos Palmitos </td>
  </tr>
  <tr>
    <th align="left">Novo Bairro</th>
    <td> esd </td>
  </tr>
  <tr>
    <th align="left">Estado</th>
    <td> São Paulo </td>
  </tr>
  <tr>
    <th align="left">Novo Número</th>
    <td> r </td>
  </tr>
  <tr>
    <th align="left">Cidade</th>
    <td> São Paulo</td>
  </tr>
  <tr>
    <th align="left">Novo CEP</th>
    <td> jkdhgk </td>
  </tr>
  <tr>
    <th align="left">Resultado obtido</th>
    <td> Entidade alterada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funciona como deveria</td>
  </tr>
</table>

Print:


![atualizar entidade dados invalidos pesquisando](https://github.com/user-attachments/assets/4edc0c7c-68b0-4c8f-ae4f-3c02eabb08b6)




#### **Cenário de teste 6:** Inserir dados insuficientes pesquisando a Entidade

**Descrição:** Inserir dados insuficientes ao atualizar uma Entidade pesquisando por ela.

**Procedimentos:**
 - Selecione a opção "Editar Entidade" no sistema.
 - Preencha os campos de busca com as informações da entidade.
 - Selecione o botão "Buscar".
 - Selecione a entidade desejado.
 - Modifique os campos para alteração.
 - Selecione o botão "Atualizar".

**Resultado esperado:** 
 - O sistema Informar que os dados obrigatórios são insuficientes.

##### **Caso de teste 06:** 

<table>
  <tr>
    <th align="left">Caso de teste</th>
    <td> 06 </td>
  </tr>
  <tr>
    <th align="left">Nome ao pesquisar a Entidade</th>
    <td> Empresa LTDA</td>
  </tr>
  <tr>
    <th align="left">Nova Entidade</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo CNPJ</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Novo Telefone 1</th>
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
    <th align="left">Resultado obtido</th>
    <td> Entidade alterada com sucesso</td>
  </tr>
  <tr>
    <th align="left">Conclusão</th>
    <td> O sistema não funcionou como deveria</td>
  </tr>
</table>

Print:



![atualizar entidade dados insuficientes pesquisando](https://github.com/user-attachments/assets/c7c02fb2-f876-4dae-93e9-7d710cdcd333)


# TESTES CAIXA-BRANCA

## Grafos de fluxos

### Classe: AppFacadeImpl
#### Método: searchAluno

![caixa-branca drawio (1)](https://github.com/user-attachments/assets/5ec77784-cb1b-4e76-a0d8-b9fb082e89b5)

### Caminhos
| Caminhos |  |  |  |  |  |
|--|--|--|--|--|--|
| Caminho 1 | Nó 1 | Nó 2 | Nó 3 | Nó 4 | Nó 2.1 |
| Caminho 2 | Nó 1 | Nó 2 | Nó 5 | Nó 6 | Nó 2.1 |

#### Resultados esperados:
Caminho 1 : Mostrar a lista de aluno

Caminho 2 : Mostrar excessão

### Classe: Aluno
#### Método: equals

![caixa-branca drawio (2)](https://github.com/user-attachments/assets/891eb358-53a1-4578-96a0-b69738b02bba)

### Caminhos
| Caminhos |  |  |  |  |
|--|--|--|--|--|
| Caminho 1 | Nó 1 | Nó 2 | Nó 3 | Nó 5 |
| Caminho 2 | Nó 1 | Nó 2 | Nó 4 | Nó 5 |

#### Resultados esperados:
Caminho 1 : A comparação retorna o Id do filiado

Caminho 2 : A comparação retorna false


### Classe: MainAppView
#### Método: alterarAlunoMenuItem

![caixa-branca drawio (3)](https://github.com/user-attachments/assets/ba46bc54-c4e0-45c7-ac22-e25d02d72740)

### Caminhos
| Caminhos |  |  |  |  | | | |
|--|--|--|--|--|--|--|--|
| Caminho 1 | Nó 1 | Nó 2 | Nó 3 | Nó 4 | Nó 3.1 | Nó 2.1 | Nó 7 |
| Caminho 2 | Nó 1 | Nó 2 | Nó 3 | Nó 5 | Nó 3.1 | Nó 2.1 | Nó 7 |
| Caminho 3 | Nó 1 | Nó 2 | Nó 6 | Nó 2.1 | Nó 7 |  |  |


#### Resultados esperados:
Caminho 1 : Mostar no painel "Alterar Aluno"

Caminho 2 : Não mostar no painel "Alterar Aluno"

Caminho 3 : Mostar e excessão

### Classe: ProfessorBuscarView
#### Método: getRegistroFpij

![caixa-branca drawio (4)](https://github.com/user-attachments/assets/ee57e972-aa82-493a-936a-b6e4817d6d49)

### Caminhos
| Caminhos |  |  |  |  | | | |
|--|--|--|--|--|--|--|--|
| Caminho 1 | Nó 1 | Nó 2 | Nó 3 | Nó 2.1 | Nó 7 |  |  |
| Caminho 2 | Nó 1 | Nó 2 | Nó 4 | Nó 5 | Nó 4.1 | Nó 2.1 | Nó 7 |
| Caminho 3 | Nó 1 | Nó 2 | Nó 4 | Nó 6 | Nó 4.1 | Nó 2.1 | Nó 7 |



#### Resultados esperados:
Caminho 1 : Retornar null

Caminho 2 : Retornar o registro FPIJ do professor

Caminho 3 : Mostar a mensagem "Digite um número de registro válido!" e retornar null

### Classe: MainAppView
#### Método: cadastrarProfessorMenuItem

![caixa-branca drawio (5)](https://github.com/user-attachments/assets/98d3f95f-aabc-45bd-a148-2c1583373555)


### Caminhos
| Caminhos |  |  |  | |
|--|--|--|--|--|
| Caminho 1 | Nó 1 | Nó 2 | Nó 3 | Nó 2.1 |
| Caminho 2 | Nó 1 | Nó 2 | Nó 4 | Nó 2.1 |




#### Resultados esperados:
Caminho 1 : Ele abre a janela para buscar o professor

Caminho 2 : Mostrar no painel "Cadastrar Professor"


### Testes
 - Todos os grafos foram testatado diretamente ou indiretamente junto com os testes unitários

