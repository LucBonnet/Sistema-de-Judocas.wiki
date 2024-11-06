# 1 Introdução

## 1.1 Propósito 
Esta página define os requisitos específicos para o Sistema para a Federação Piauiense de Judô e detalha as especificações das funcionalidades, capacidades, atributos críticos e outras características do sistema proposto. 


## 1.2 Escopo 
O Sistema prosposto irá ajudar na parte adminstrativa da Federação Piauiense de Judô (FPIJ), sendo responsável por manter dados cadastrais de alunos e professores filiados à mesma, bem como das entidades e outras entidades que oferecem prática de Judô no estado do Piauí. Será responsável também por gerenciar e emitir a carteira de filiado da Federação. 
Atualmente a FPIJ já utiliza um pequeno banco de dados desenvolvido com a tecnologia Microsoft Access que armazena do registro dos filiados da federação. Este projeto visa realizar uma remodelagem do sistema existente e a migração dos dados já existentes, minimizando a inconsistência e a redundância de dados do sistema atual. 


## 1.3 Stakeholders Principais
Durante as entrevistas foram encontrados os seguites Stakeholders: 
 - Presidente da Federação Pauiense de Judô;
 - Secretário da Federação Pauiense de Judô;
 - Os atletas e professores filiados à Federação;


## 1.4 Acrônimos e Abreviações 

| **Acrônimos/Abreviações** | **Termo Expandido** |
|-------------------|-----------------------|
| **FPIJ** | Federação Piauiense de Judô do Piauí |
| **SGBD** | Sistema Gerenciador de Banco de Dados |
| **RF** | Requisito Funcional  |
| **RNF** | Requisito Não Funcional |                                                                                                                                
| **Banco de Dados Embarcado** | Banco de dados embutido na aplicação, sem a necessidade de uma instalação à parte |                                                                                                                                 
| **GUI** | Interface Gráfica de Usuário (Graphic User Interface) | 

# 2 Restrições   

## 2.1 Restrições de Equipe e Processo de Desenvolvimento 
Uma restrição é o fato de a equipe ser formada por apenas dois desenvolvedores, que ficaram responsáveis tanto pela parte de projeto do sistema, quanto pela administração do banco de dados e pela implementação do sistema.

  
## 2.2 Restrições Ambientais e de Tecnologia 
Pelo fato de a Federação não poder bancar os custos da compra de ambientes integrados para desenvolvimento e sistemas de gerenciamento de banco de dados proprietários, a implementação do sistema proposto deverá ser baseada em software livre. 


## 2.3 Restrições de Entrega e Implantação 
Deve-se preferencialmente optar pela utilização de um SGBD embarcado, evitando assim que o usuário tenha necessidade de instalar e configurar o mesmo além da própria instalação da aplicação. 


# 3. Riscos


## 3.1 Riscos Tecnológicos 
O principal risco é a migração de dados, sujeita a conflitos de generalização (quando um atributo ou classe assume valor de muitos atributos ou representa várias classes em outro banco de dados) e conflitos de tipos de dados (um tipo de dado difere de outro tipo de dado do atributo com mesmo significado em outro banco de dados). A aplicação atual é totalmente baseada no Microsoft Access que é uma tecnologia proprietária. O Sistema proposto deverá utilizar um Sistema Gerenciador de Banco de Dados (SGBD) livre que melhor se adeque ao problema. As adaptações podem representar também riscos no que diz respeito ao prazo de entrega. 


## 3.2 Riscos de Habilidades e Recursos 
Apesar do time de desenvolvedores ter familiaridade com Java, existe o fato de não terem antes executado migração de dados de tabelas não normalizadas. 


# 4. Requisitos Funcionais 


## 4.1 Funcionalidades Principais 


### 4.1.1 Características Essenciais 
 - Cadastro de Alunos (Inserção, Atualização, Busca e Deleção)
 - Cadastro de Professores (Inserção, Atualização, Busca e Deleção) 
 - Cadastro de Entidades (Inserção, Atualização, Busca e Deleção) 
### 4.1.2 Características de Alto Valor 
 - Emissão de relatórios de Alunos, Entidades e Professores 
 - Emissão da Carteira de Filiado 
 - Relatório de aniversariantes do mês 

## 4.2 Atores 

| **Nome do Ator** | **Descrição** |
|-------------------|-----------------------|
| **Secretário** | Responsável pela utilização direta do sistema, cadastrando aluno, professores, entidades e emitindo carteira de filiados. |
| **Professor** | Informa seus dados para que o Secretário possa cadastrá-lo e recebe a carteira de filiado gerada pelo sistema. |
| **Aluno** | Informa seus dados para que o Secretário possa cadastrá-lo e recebe a carteira de filiado gerada pelo sistema. |

### 4.2.1 Ator: Secretário
Esta pessoa é responsável pela utilização direta do sistema, cadastrando alunos, professores, entidades e emitindo carteira de filiados. 


A esta pessoa não é necessário ter um alto grau de escolaridade, bastando um grau equivalente ao Ensino Médio. Mas é preciso que tenha familiaridade com o sistema operacional Microsoft Windows, além de habilidades de digitação. Esta pessoa será treinada para utilizar o sistema.

### 4.2.2 Ator: Professor

Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.


### 4.2.3 Ator: Aluno

Esta pessoa não irá interagir diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.


# 5 Requisitos Não-Funcionais


Este Sistema não demanda grande capacidade de processamento

## 5.1 Usabilidade

| **Cód. Do Requisito** | **Descrição**|
|-------------------|-----------------------|
| E1-101 | Os formulários de cadastro, alteração e busca devem abrir em abas, para que o Secretário possa executar mais de uma tarefa (ex.: buscar os dados de um professor enquanto cadastra um novo aluno em outra aba). |
| E2-101 | Os dados da busca feita antes da alteração devem ser passados para o formulário de alteração. |
| E4-101 | Os formulários de cadastro, alteração e busca devem abrir em abas, para que o Secretário possa executar mais de uma tarefa. |
