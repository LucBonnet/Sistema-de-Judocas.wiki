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


