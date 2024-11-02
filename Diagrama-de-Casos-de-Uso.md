# 1 Diagrama

![Diagrama de Casos de Uso](https://github.com/user-attachments/assets/27853b4e-22a9-429e-8c6e-365d6c6c9903)

# 2 Especificação dos casos de uso

## 2.1 E1 - Adicionar Aluno
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E1 - Adicionar Aluno</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Registra dados do aluno no sistema</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      1. Primário: Secretário<br/>
      2. Secundário: Aluno, Professor<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Risco</th>
    <td>Baixo</td>
  </tr>
  <tr>
    <th align="left">Pré-condições / Suposições </th>
    <td>
      1. O secretário está com o sistema iniciado na tela principal.<br/>
      2. A taxa de filiação já foi paga.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Aluno ou Professor solicita filiação de um aluno.<br/>
      2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema.<br/>
      3. O Sistema exibe a tela de cadastro de alunos.<br/>
      4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado.<br/>
      5. O Secretário insere os dados do Aluno no sistema.<br/>
      6. O Secretário seleciona a opção “Confirmar Cadastro”.<br/>
      7. O Sistema confirma a filiação do Aluno e fornece o número de filiado.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      6.a Dados inválidos foram fornecidos.<br/>
      6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.<br/>
      6.a.2 Retorna para o passo 3.<br/>
      6.b Dados obrigatórios não foram fornecidos.<br/>
      6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.<br/>
      6.b.2 Retorna para o passo 3.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Pós-condições</th>
    <td>1. O Sistema emitir carteira de filiado.</td>
  </tr>
  <tr>
    <th align="left">Requisitos não-funcionais relacionados</th>
    <td> 
       E1-1. Usabilidade. <br/> 
       E1-2. Confiabilidade <br/>
    </td>
  </tr>
</table>


## 2.2 E2 - Buscar Aluno
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E2 - Buscar Aluno</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Pesquisa por alunos cadastrados no sistema</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário
    </td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Risco</th>
    <td>Baixo</td>
  </tr>
  <tr>
    <th align="left">Pré-condições / Suposições </th>
    <td>
      1. Já existem alunos cadastrados no sistema.<br/>
      2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele.<br/>
      3. O secretário está com o sistema iniciado na tela principal.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>O Secretário necessita dos dados de um aluno; Atualização de aluno.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema.<br/>
      2. O Sistema exibe a tela de busca de alunos.<br/>
      3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno.<br/>
      4. O Secretário seleciona a opção “Buscar".<br/>
      5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      4.a O Sistema não encontrou nenhum Aluno com os dados informados.<br/>
      4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos.<br/>
      4.a.2 Retorna para o passo 2.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Pós-condições</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Requisitos não-funcionais relacionados</th>
    <td> 
       E1-1. Performance<br/> 
    </td>
  </tr>
</table>


## 2.3 E3 – Atualizar Aluno
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E3 – Atualizar Aluno</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Atualiza os dados pessoais de um aluno previamente cadastrado no sistema</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário<br/>
      Secundário:Aluno, Professor<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Prioridade</th>
    <td>Alta</td>
  </tr>
  <tr>
    <th align="left">Risco</th>
    <td>Baixo</td>
  </tr>
  <tr>
    <th align="left">Pré-condições / Suposições </th>
    <td>
      1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema.<br/>
      2. O secretário está com o sistema iniciado na tela principal.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>Mudanças nos dados pessoais do Aluno são notificados ao Secretário por Professor ou Aluno.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Secretário seleciona a opção “Atualizar Aluno” no sistema.<br/>
      2. O Sistema exibe a tela de atualização de alunos.<br/>
      3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado.<br/>
      4. O Sistema exibe os dados do Aluno a ser atualizado.<br/>
      5. O Secretário fornece os novos dados do Aluno.<br/>
      6. O Secretário seleciona a opção “Atualizar Dados”.<br/>
      7. O Sistema confirma a atualização dos dados do Aluno.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      3.a. O Secretário não sabe o número de registro do Aluno.<br/>
      3.a.1 O Secretário seleciona a opção “Procurar Aluno”.<br/>
      3.a.2 O Sistema mostra a tela de busca de alunos.<br/>
      3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno.<br/>
      3.a.4 O Secretário seleciona a opção “Buscar”.<br/>
      3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.<br/>
      3.a.6 O Secretário seleciona o Aluno que está procurando.<br/>
      6.a Dados inválidos foram fornecidos.<br/>
      6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.<br/>
      6.a.2 Retorna para o passo 3.<br/>
      6.b Dados obrigatórios não foram fornecidos.<br/>
      6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.<br/>
      6.b.2 Retorna para o passo 3.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Pós-condições</th>
    <td> </td>
  </tr>
  <tr>
    <th align="left">Requisitos não-funcionais relacionados</th>
    <td> 
       E1-1. Usabilidade<br/> 
       E1-2. Confiabilidade<br/> 
    </td>
  </tr>
</table>


