# Evidências de Testes

## Cenário 1 - Inserção da cédula de valor 2
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/Evidencia_cedula_2.png)

- **Resultado esperado**: Saldo disponível + 2
- **Resultado obtido**: Cédula inválida ❌

## Cenário 2 - Inserção da cédula de valor 5
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/Evidencia_cedula_5.png)
- **Resultado esperado**: Saldo disponível + 5
- **Resultado obtido**: Saldo disponível + 5 ✅

## Cenário 3 - Inserção da cédula de valor 10
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/Evidencia_cedula_10.png)

- **Resultado esperado**: Saldo disponível + 10
- **Resultado obtido**: Cédula inválida ❌

## Cenário 4 - Inserção da cédula de valor 20
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/Evidencia_cedula_20.png)

- **Resultado esperado**: Saldo disponível + 20
- **Resultado obtido**: Cédula inválida ❌

## Cenário 5 - Inserção da cédula de valor 50
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/Evidencia_cedula_50.png)

- **Resultado esperado**: Saldo disponível + 50
- **Resultado obtido**: Cédula inválida ❌

## Cenário 6 - Inserção da cédula de valor 100
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/Evidencia_cedula_100.png)

- **Resultado esperado**: Saldo disponível + 100
- **Resultado obtido**: Cédula inválida ❌

## Cenário 7 - Impressão do bilhete sem saldo
![image](https://github.com/user-attachments/assets/6fc2204c-7411-4d38-92c9-a8f26fcc8ec7)

- **Resultado esperado**: Saldo insuficiente
- **Resultado obtido**: Saldo insuficiente ✅

## Cenário 8 - Imprimir bilhete com saldo
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/evidencia_aumento_valor_ticket.png)
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/evidencia_aumento_valor_ticket_20.png)
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/impressao_bilhete.png)


- **Resultado esperado**: Impressão do bilhete e saldo disponível debitado
- **Resultado obtido**: Foi feita a impressão do saldo e não do valor do bilhete ❌
  - Saldo não foi debitado ❌
  - Valor do bilhete aumentando ❌

## Cenário 9 - Solicitação de troco sem saldo
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/evidencia_erro_sol_troco_sem_saldo.png)
- **Resultado esperado**: "Sem troco disponível"
- **Resultado obtido**: Erro ❌

## Cenário 10 - Solicitação de troco com saldo
![image](https://github.com/amigodrakea/Lab3_CORRECAO_TICKET_MACHINE/blob/master/doc/evidencia_erro_sol_troco_com_saldo.png)
- **Resultado esperado**: Devolução do troco
- **Resultado obtido**: Erro ❌
