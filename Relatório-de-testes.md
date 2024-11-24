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

**Descrição:** Inserir dados válidos para adicionar um Aluno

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
    <th align="left">Dado x</th>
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
