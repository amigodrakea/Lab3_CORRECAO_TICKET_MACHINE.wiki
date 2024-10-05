# Casos de uso

## CSU01 – Inserir dinheiro

Tabela de cenário

| Cenário  | Fluxo principal | Fluxo de Exceção 1                               |
|----------|-----------------|--------------------------------------------------|
| Cenário 1| Fluxo principal  |                                                  |
| Cenário 2| Fluxo principal  | O Sistema não valida a nota de papel-moeda.      |

Tabela de decisão

| ID cenário   | 1        | 2     |
|-------------------|-------------------|-----------------------|
| Nota válida       | Sim               | Não                    |
| Pós condição      | Nota inserida na máquina | Nota devolvida ao cliente |

| Casos de Teste                                                      |
|---------------------------------------------------------------------|
| **Identificador do caso de teste**: Inserir dinheiro                |
| **Descrição**: Uma quantia de dinheiro é inserida na máquina.       |
| **Pré-Condições**: | **Ações do usuário**:            | **Pós-condições**:                                   |
| Ter uma cédula válida | Inserir cédula na máquina     | - O valor inserido é adicionado ao saldo total disponível.  |
|                        |                             | - Exibe mensagem de sucesso                                  |
| **Critério de Sucesso**:                                                                                  |
| - O Sistema deve somar o valor da nota inserida com o saldo disponível (inicialmente 0) e deixar na tela o saldo disponível corretamente |

