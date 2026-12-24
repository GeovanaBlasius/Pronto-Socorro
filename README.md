# Sistema de Pronto-Socorro

Sistema em Java, de terminal, que simula o atendimento de um pronto-socorro: cadastro com validação, triagem por pontuação e fila de pacientes ordenada por prioridade.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Trabalho da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul). Esta é a **versão entregue**. Existe também o repositório [pronto-socorro-testes](https://github.com/GeovanaBlasius/pronto-socorro-testes), com rascunhos de refatoração feitos no mesmo dia (ver [Relação com pronto-socorro-testes](#relação-com-pronto-socorro-testes)).

## Funcionalidades

Menu principal:

1. **Inserir novo paciente na fila**: valida o nome completo (mínimo 5 letras, nome e sobrenome) e o CPF (11 dígitos, aceita pontos e traço, recusa todos os dígitos iguais) e faz a triagem
2. **Mostrar fila de pacientes**, já ordenada por prioridade
3. **Atender paciente**: chama o próximo da fila e registra o atendimento no médico
4. **Mostrar histórico de atendimentos** (paciente, médico e hora)
0. Sair

Ao iniciar, carrega 20 pacientes e 3 médicos fictícios de exemplo (`DadosExemplo`). O atendimento é feito pelo primeiro médico da lista.

### Triagem

Quatro perguntas de sim/não somam pontos: dor muito forte (+1), sangramento (+2), febre alta (+1), falta de ar (+2).

| Pontuação | Classificação | Ordem na fila |
|---|---|---|
| 4 ou mais | VERMELHO | 1º |
| 2 ou 3 | AMARELO | 2º |
| 1 | VERDE | 3º |
| 0 | AZUL | 4º |

## Classes

| Classe | Responsabilidade |
|---|---|
| `Pessoa` | Base com nome e CPF |
| `Paciente` | Classificação, hora de chegada e de atendimento |
| `Medico` | Especialidade e histórico de `Atendimento` |
| `Triagem` | Calcula a classificação a partir das respostas |
| `FilaAtendimento` | Lista de pacientes ordenada pela prioridade |
| `Atendimento` | Registro paciente + médico + horário |
| `DadosExemplo` | Pacientes e médicos carregados ao iniciar |
| `Main` | Menu e leitura do teclado |

## Pré-requisitos

- JDK 17 ou superior (usa `switch` com `->`; testado com JDK 21)

## Como rodar

```bash
cd ProntoSocorro
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

O menu usa emojis; se aparecerem caracteres estranhos no terminal do Windows, rode antes `chcp 65001`.

## Estrutura

```
ProntoSocorro/
└── src/   Main, Pessoa, Paciente, Medico, Triagem, FilaAtendimento, Atendimento, DadosExemplo
```

## Relação com pronto-socorro-testes

O repositório `pronto-socorro-testes` tem duas variações deste mesmo sistema: uma cópia desta versão com um começo de refatoração (enum `ClassificacaoRisco`, fila com `PriorityQueue`) e uma versão alternativa com a lógica centralizada em `SistemaAtendimento`. Nenhuma das duas compila como está (há arquivos de rascunho com classes duplicadas). Esta aqui é a versão completa e que compila.

## Status e próximos passos

Entregue. Ideias:

- Tratar resposta não numérica na triagem (hoje `nextInt()` lança `InputMismatchException` e encerra o programa)
- Trocar as strings "VERMELHO"/"AMARELO"... por um `enum` com prioridade (o rascunho em `pronto-socorro-testes` já começou isso)
- Validar os dígitos verificadores do CPF
- Testes JUnit para `Triagem.classificar` e para a ordem da `FilaAtendimento`

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
