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

## CSU02 – Solicitar bilhete

Tabela de Cenário  

| Cenário  | Fluxo Principal       | Fluxo de Exceção 1                                |
|----------|-----------------------|---------------------------------------------------|
| Cenário 1| Fluxo Principal        | -                                                 |
| Cenário 2| Fluxo Principal        | 2a. O saldo é insuficiente para emissão do bilhete |


Tabela de Decisão   

| ID Cenário: | 1          | 2                  |
|-------------|------------|--------------------|
| Verifica Saldo | Valido   | Invalido           |
| Pós-Condição   | Informa Saldo | Saldo Insuficiente |

Caso de Teste

| Caso de Teste:      | Solicitar bilhete                                                                                      |
|---------------------|------------------------------------------------------------------------------------------------------|
| **Descrição**       | Após inserir uma cédula na máquina, o usuário solicita o seu bilhete com o saldo disponível, que é impresso logo em seguida. |
| **Pré-Condições**   | **Ações do usuário**           | **Pós-condições**                                                                      |
| Ter saldo disponível na máquina | O usuário solicita o bilhete | - O sistema imprime o bilhete, conforme o saldo disponível <br> - O saldo restante torna-se 0 |
| **Critério de Sucesso** | - O bilhete foi impresso com sucesso <br> - O saldo é zerado |

## CSU03 – Solicitar troco

Tabela de cenário

| ID  | Fluxo                      | Detalhes                                                                    |
|-----|----------------------------|-----------------------------------------------------------------------------|
| 1   | Fluxo Principal             | O cliente solicita a devolução do saldo como troco, e o sistema devolve em notas. |
| 2   | Fluxo de Exceção            | O sistema não tem saldo disponível para devolver ao cliente.                |


Tabela de Decisão   

| ID Cenário:   | 1        |
|---------------|----------|
| Verifica Saldo | Válido   |
| Pós-Condição   | Devolve o Troco |


Caso de Teste

| Caso de Teste:      | Solicitar troco                                                                                           |
|---------------------|---------------------------------------------------------------------------------------------------------|
| **Descrição**       | Usuário tem sucesso ao solicitar seu troco e receber o valor                                              |
| **Pré-Condições**   | **Ações do usuário**             | **Pós-condições**                                                           |
| - O usuário precisa ter saldo disponível na máquina | - O cliente seleciona a opção para solicitar o troco <br> - O cliente aguarda a devolução | - A máquina zera o saldo disponível <br> - O dinheiro é devolvido ao usuário |
| **Critério de Sucesso** | - O troco foi devolvido corretamente <br> - O saldo foi zerado corretamente |



