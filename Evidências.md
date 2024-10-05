# Evidências de Testes

## Cenário 1 - Inserção da cédula de valor 2

![image](https://github.com/user-attachments/assets/2bf95a3f-be04-4681-968f-cf12bd8cc894)

- **Resultado esperado**: Saldo disponível + 2
- **Resultado obtido**: Cédula inválida ❌

## Cenário 2 - Inserção da cédula de valor 5
![image](https://github.com/user-attachments/assets/4c5961e6-6098-4931-bbf3-6d89e95cfa32)

- **Resultado esperado**: Saldo disponível + 5
- **Resultado obtido**: Saldo disponível + 5 ✅

## Cenário 3 - Inserção da cédula de valor 10
![image](https://github.com/user-attachments/assets/ce43c3e4-6d4a-4c56-92c4-f101c759eb18)

- **Resultado esperado**: Saldo disponível + 10
- **Resultado obtido**: Cédula inválida ❌

## Cenário 4 - Inserção da cédula de valor 20
![image](https://github.com/user-attachments/assets/390c2fd7-59ec-401c-a48a-05ca1ca9a5da)

- **Resultado esperado**: Saldo disponível + 20
- **Resultado obtido**: Cédula inválida ❌

## Cenário 5 - Inserção da cédula de valor 50
![image](https://github.com/user-attachments/assets/d399fbbe-1b9d-404d-aa1f-0a918831f971)

- **Resultado esperado**: Saldo disponível + 50
- **Resultado obtido**: Cédula inválida ❌

## Cenário 6 - Inserção da cédula de valor 100
![image](https://github.com/user-attachments/assets/3c398a0b-675d-4a52-8a86-79ef9125f0d8)

- **Resultado esperado**: Saldo disponível + 100
- **Resultado obtido**: Cédula inválida ❌

## Cenário 7 - Impressão do bilhete sem saldo
![image](https://github.com/user-attachments/assets/6fc2204c-7411-4d38-92c9-a8f26fcc8ec7)

- **Resultado esperado**: Saldo insuficiente
- **Resultado obtido**: Saldo insuficiente ✅

## Cenário 8 - Imprimir bilhete com saldo
![image](https://github.com/user-attachments/assets/9428f19c-dc6a-4768-a2bc-6f003a4dfcef)


- **Resultado esperado**: Impressão do bilhete e saldo disponível debitado
- **Resultado obtido**: Foi feita a impressão do saldo e não do valor do bilhete ❌
  - Saldo não foi debitado ❌

## Cenário 9 - Solicitação de troco sem saldo
- **Resultado esperado**: "Sem troco disponível"
- **Resultado obtido**: Erro ❌

## Cenário 10 - Solicitação de troco com saldo
- **Resultado esperado**: Devolução do troco
- **Resultado obtido**: Erro ❌
