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
    <td>Registra dados do aluno no sistema.</td>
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
    <td>Pesquisa por alunos cadastrados no sistema.</td>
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
    <td>Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.</td>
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
       E1-1. Usabilidade.<br/> 
       E1-2. Confiabilidade.<br/> 
    </td>
  </tr>
</table>


## 2.4 E4 - Adicionar Professor
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E4 - Adicionar Professor</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Registra um professor no sistema.</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário<br/>
      Secundário: Professor<br/>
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
      2. O Professor foi autorizado pela Federação para ministrar aulas de judô.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>O Professor solicita ao secretário sua filiação.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Professor solicita seu cadastro.<br/>
      2. O Secretário seleciona a opção “Cadastrar Professor” no sistema.<br/>
      3. O Sistema exibe a tela de cadastro de professores.<br/>
      4. Se o Professor já tem registro no Sistema como Aluno.<br/>
        4.1 O Secretário seleciona a opção “Buscar Filiado”.<br/>
        4.2 O Sistema mostra a tela de busca de filiados.<br/>
        4.3 O Secretário informa os dados que sabe sobre o Professor.<br/>
        4.4 O Secretário seleciona a opção “Buscar”.<br/>
        4.5 O Sistema mostra uma lista de possíveis Professores.<br/>
        4.6 O Secretário seleciona o professor que está procurando.<br/>
      5. Senão<br/>
        5.1 O Secretário insere os dados do Professor ao Sistema.<br/>
      6. O Secretário insere as Entidades em que o professor ministra aulas.<br/>
      7. O Secretário seleciona a opção “Confirmar Cadastro”.<br/>
      8. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      4.4.a O Sistema não encontra nenhum Professor.<br/>
      4.4.a.1 O Sistema informa que não encontrou nenhum resultado para aquela busca.<br/>
      4.4.a.1 Retorna para o passo 4.2.<br/>
      7.a Dados inválidos foram fornecidos.<br/>
      7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.<br/>
      7.a.2 Retorna para o passo 3.<br/>
      7.b Dados obrigatórios não foram fornecidos.<br/>
      7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.<br/>
      7.b.2 Retorna para o passo 3.<br/>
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


## 2.5 E5 - Buscar Professor
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E5 - Buscar Professor</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Pesquisa por professores cadastrados no sistema.</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário</td>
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
      1. Já existem professores cadastrados no sistema.<br/>
      2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele.<br/>
      3. O secretário está com o sistema iniciado na tela principal.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>O Secretário necessita dos dados de um professor; Atualização de professor.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Secretário seleciona a opção “Pesquisar Professor” no sistema.<br/>
      2. O Sistema exibe a tela de busca de professores.<br/>
      3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor.<br/>
      4. O Secretário seleciona a opção “Buscar”.<br/>
      5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      4.a O Sistema não encontrou nenhum Professor com os dados informados.<br/>
      4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos.<br/>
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


## 2.6 E6 – Atualizar Professor
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E6 – Atualizar Professor</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Atualiza os dados pessoais de um professor previamente cadastrado no sistema.</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário<br/>
      Secundário: Professor<br/>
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
      1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema.<br/>
      2. O Secretário está com o sistema iniciado na tela principal.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>Mudanças nos dados pessoais do Professor são notificados ao Secretário pelo mesmo.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Secretário seleciona a opção “Atualizar Professor” no sistema.<br/>
      2. O Sistema exibe a tela de atualização de professores.<br/>
      3. O Secretário fornece ao sistema o número de registro do Professor a ser atualizado.<br/>
      4. O Sistema exibe os dados do Professor a ser atualizado.<br/>
      5. O Secretário fornece os novos dados do Professor.<br/>
      6. O Secretário seleciona a opção “Atualizar Dados”.<br/>
      7. O Sistema confirma a atualização dos dados do Professor.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      3.a. O Secretário não sabe o número de registro do Professor.<br/>
      3.a.1 O Secretário seleciona a opção “Procurar Professor”.<br/>
      3.a.2 O Sistema mostra a tela de busca de professores.<br/>
      3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o professor.<br/>
      3.a.4 O Secretário seleciona a opção “Buscar”.<br/>
      3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.<br/>
      3.a.6 O Secretário seleciona o Professor que está procurando.<br/>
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


## 2.7 E7 - Adicionar Entidade
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E7 - Adicionar Entidade</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Registra uma Entidade no sistema.</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário<br/>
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
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>Uma nova entidade oferecer prática de Judô.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece-lhe os dados sobre a Entidade.<br/>
      2. O Secretário seleciona a opção “Cadastrar Entidade” no sistema.<br/>
      3. O Sistema exibe a tela de cadastro de entidades.<br/>
      4. O Secretário insere os dados da Entidade no Sistema.<br/>
      5. O Secretário seleciona a opção “Confirmar Cadastro”.<br/>
      6. O Sistema confirma o cadastro da Entidade.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      5.a Dados inválidos foram fornecidos.<br/>
      5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.<br/>
      5.a.2 Retorna para o passo 3.<br/>
      5.b Dados obrigatórios não foram fornecidos.<br/>
      5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.<br/>
      5.b.2 Retorna para o passo 3.<br/>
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


## 2.8 E8 - Buscar Entidade
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E8 - Buscar Entidade</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Pesquisa por entidades cadastradas no sistema.</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário<br/>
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
      1. Já existem entidades cadastradas no sistema.<br/>
      2. O secretário já sabe qual entidade vai buscar e algumas dados sobre ela.<br/>
      3. O secretário está com o sistema iniciado na tela principal.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>O Secretário necessita dos dados de uma entidade; Atualização de entidade.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema.<br/>
      2. O Sistema exibe a tela de busca de entidades.<br/>
      3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade.<br/>
      4. O Secretário seleciona a opção “Buscar”.<br/>
      5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      4.a O Sistema não encontrou nenhuma Entidade com os dados informados.<br/>
      4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos.<br/>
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


## 2.9 E9 – Atualizar Entidade
<table>
  <tr>
    <th align="left">Caso de Uso</th>
    <td>E9 – Atualizar Entidade</td>
  </tr>
  <tr>
    <th align="left">Descrição</th>
    <td>Atualiza os dados de uma Entidade previamente cadastrada no sistema.</td>
  </tr>
  <tr>
    <th align="left">Ator(es)</th>
      <td>
      Primário: Secretário<br/>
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
      1. O Secretário está com o sistema iniciado na tela principal.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Trigger</th>
    <td>Mudanças nos dados da Entidade são notificados ao Secretário.</td>
  </tr>
  <tr>
    <th align="left">Fluxo de Eventos</th>
    <td>
      1. O Secretário seleciona a opção “Atualizar Entidade” no sistema.<br/>
      2. O Sistema exibe a tela de atualização de entidades.<br/>
      3. O Secretário fornece ao sistema o número de registro da Entidade a ser atualizada.<br/>
      4. O Sistema exibe os dados da Entidade a ser atualizada.<br/>
      5. O Secretário fornece os novos dados da Entidade.<br/>
      6. O Secretário seleciona a opção “Atualizar Dados”.<br/>
      7. O Sistema confirma a atualização dos dados da Entidade.<br/>
    </td>
  </tr>
  <tr>
    <th align="left">Fluxo Alternativo</th>
    <td>
      3.a. O Secretário não sabe o número de registro da Entidade.<br/>
      3.a.1 O Secretário seleciona a opção “Procurar Entidade”.<br/>
      3.a.2 O Sistema mostra a tela de busca de entidades.<br/>
      3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade.<br/>
      3.a.4 O Secretário seleciona a opção “Buscar”.<br/>
      3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando.<br/>
      3.a.6 O Secretário seleciona a Entidade que está procurando.<br/>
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
       E1-2. Integridade de Dados<br/> 
    </td>
  </tr>
</table>


# 3 Requisitos de Casos de Uso

## 3.1 Casos de Uso

| **Nome do Caso de Uso** | **Prioridade** | **Nº** | **Descrição** |
|-------------------|-----------------------|-------------------|-----------------------|
| **Adicionar Aluno** | E | 1 | Este caso de uso permite ao Secretário adicionar um novo aluno no sistema. |
| **Atualizar Aluno** | E | 2 | Este caso de uso permite ao Secretário atualizar os dados de um aluno. |
| **Apagar Aluno**   | E | 3 | Este caso de uso permite ao Secretário apagar do sistema o registro de um aluno. |
| **Buscar Aluno**  | E | 4 | Este caso de uso permite ao Secretário buscar dados de alunos a partir de seu número de registro. |                                                                                                                                
| **Adicionar Professor** | E | 5 | Este caso de uso permite ao Secretário adicionar um novo professor no sistema. |                                                                                                                                 
| **Atualizar Professor**  | E | 6 | Este caso de uso permite ao Secretário atualizar os dados de um professor. |
| **Apagar Professor**  | E | 7 | Este caso de uso permite ao Secretário apagar do sistema o registro de um professor. |
| **Buscar Professor**  | E | 8 | Este caso de uso permite ao Secretário buscar dados de professor a partir de seu número de registro. |
| **Adicionar Entidade**  | E | 9 | Este caso de uso permite ao Secretário adicionar uma nova entidade no sistema. |
| **Atualizar Entidade**  | E | 10 | Este caso de uso permite ao Secretário atualizar os dados de uma entidade. |
| **Apagar Entidade**  | E | 11 | Este caso de uso permite ao Secretário apagar do sistema o registro de uma entidade. |
| **Buscar Entidade**  | E | 12 | Este caso de uso permite ao Secretário buscar dados de uma entidade a partir de seu CNPJ. |
| **Emitir Relatórios**  | H | 13 | Permite emitir relatórios referentes a Alunos, Professores e Entidades. |
| **Emitir de Carteira de Filiado**  | H | 14 | Permite emissão de primeira ou segunda via da carteira de filiado(Professor ou Aluno). |
| **Lista de aniversariantes do mês**  | H | 15 | Permite a emissão de relatório do filiados que aniversariam no mês corrente. |


## 3.2 Aplicações

| **Nome da Aplicação** | **Descrição** / **Casos de Uso**|
|-------------------|-----------------------|
| FPIJ-App | Aplicação desktop para gerenciar as  transações de inserção, edição, busca e deleção de Filiados e Entidades / Utiliza os Casos de Uso: E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, H13, H14, H15 |

## 3.3 Requisitos detalhados de Casos de Uso

| **Cód. do Requisito** | **Descrição** |
|-------------------|-----------------------|
| E1-1 | O Sistema deve permitir ao Secretário inserir alunos a partir de dados cadastrais fornecidos por estes. |
| E1-2 | O Sistema deve permitir ao Secretário selecionar em listas suspensas, um professor e uma entidade associados ao aluno. |
| E1-3 | No ato do cadastro o sistema deve gerar o número de registro deste aluno na federação. |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E1-4 | Após o cadastro de novo aluno o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |


