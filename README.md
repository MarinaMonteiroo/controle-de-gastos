UnB - Universidade de Brasília<br>
FCTE - Faculdade de Ciências e Tecnologias em Engenharia<br>
OO - Orientação por Objetos<br>
Prof. André Luiz Peron Martins Lanna

## Trabalho Prático de Orientação por Objetos

---

### Controle de Gastos

Aplicação de console em Java para controle financeiro pessoal.

- **Autoras:** Bruna Medeiros Assunção Gomes - 251006764 <br>
                        Eloah Vieira Vasconcelos Avila - 252004370<br> 
                        Marina Monteiro Mota - 252024005<br>
- **Turma:** 01
- **Semestre:** 2026.2
- **Linguagem:** Java (JDK 17 ), utilizando a biblioteca padrão

### Descrição

O sistema registra receitas e despesas de uma conta, classifica cada transação em um plano de contas, mantém o saldo atualizado e emite o extrato. O saldo nunca fica negativo: operações inválidas são recusadas por exceções próprias, e a conta permanece exatamente como estava.

### Funcionalidades

- Inserção, atualização e remoção de transações
- Consulta do saldo atual
- Extrato com saldo acumulado após cada transação
- Extrato filtrado por categoria, por período ou pelos dois
- Plano de contas com categorias de receita e de despesa
- Tratamento de erros por quatro exceções próprias, sem encerrar o programa

### Conceitos de POO aplicados

| Conceito | Onde aparece |
|---|---|
| Classes e objetos | `Transacao`, `Receita`, `Despesa`, `Categoria`, `Titular`, `Conta` |
| Encapsulamento | Pacotes, interface `Registravel`, modificadores de acesso, elementos estáticos e dinâmicos |
| Herança simples | `Receita` e `Despesa` estendem `Transacao`; as exceções estendem `ControleGastosException` |
| Sobrescrita | `efeitoNoSaldo()` e `getTipo()` em `Receita` e `Despesa` |
| Sobrecarga | `extrato(...)` com quatro assinaturas; dois construtores em `Titular` |
| Coerção | Conversões `int`/`double` e cast com `instanceof` |
| Inclusão | `Transacao` e `Registravel` referenciando objetos das subclasses |
| Paramétrico | `Repositorio<T extends Transacao>` |
| Exceções | `ValorInvalidoException`, `NomeInvalidoOuNuloException`, `CategoriaNaoDefinidaException`, `SaldoInsuficienteException` |

### Estrutura do projeto

```
src/controlegastos/
├── modelo/      Transacao, Receita, Despesa, Categoria, Titular
├── excecoes/    Exceções do sistema
├── servico/     Registravel, Conta, Repositorio
└── principal/   Main (roteiro de demonstração)
docs/            Diagrama de classes, roteiro de testes e relatório
```

### Como compilar e executar

Requisito: JDK 17 ou superior. Execute os comandos na pasta raiz do projeto.

Windows (Prompt de Comando):

```
dir /s /b src\*.java > fontes.txt
javac -encoding UTF-8 -d out @fontes.txt
java -cp out controlegastos.principal.Main
```

Linux e macOS:

```
javac -encoding UTF-8 -d out $(find src -name "*.java")
java -cp out controlegastos.principal.Main
```

O programa executa o roteiro de demonstração (inserções, atualização, remoção e as sete situações de exceção) e termina conferindo o saldo final esperado, R$ 2.499,60. A última linha da saída é:

```
OK: saldo final R$ 2499,60 confere com o esperado R$ 2499,60
```

Se os acentos aparecerem errados no Prompt de Comando do Windows, execute chcp 65001 e rode o programa com java -Dfile.encoding=UTF-8 -cp out controlegastos.principal.Main.

### Documentação

![Diagrama de classes](docs/diagrama-de-classes.png)

- [Roteiro de testes](docs/tabela-de-testes.pdf)
- [Relatório](docs/relatorio.pdf)

### Uso de ferramentas de apoio

Foi utilizada a ferramenta de inteligência artificial como ferramenta para sanar possíveis dúvidas dos conceitos de orientação por objetos, e auxilio para ajustar possiveis erros no codigo . Conforme exigido no enunciado o código foi  elaborado, executado e testado pelas autoras.