![Diagrama de Domínio](https://github.com/user-attachments/assets/b3f7ac30-6e6e-4f2e-84b4-f857c775dce8)
# Observações:
1. No Sistema haverá cadastro de alunos e professores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.
2. Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com várias entidades, enquanto um aluno só pode se associar com uma.
