# Evidências de Testes

## Cenário 1 - Inserção da cédula de valor 2

- **Resultado esperado**: Saldo disponível + 2
- **Resultado obtido**: Cédula inválida ❌

## Cenário 2 - Inserção da cédula de valor 5
- **Resultado esperado**: Saldo disponível + 5
- **Resultado obtido**: Saldo disponível + 5 ✅

## Cenário 3 - Inserção da cédula de valor 10
- **Resultado esperado**: Saldo disponível + 10
- **Resultado obtido**: Cédula inválida ❌

## Cenário 4 - Inserção da cédula de valor 20
- **Resultado esperado**: Saldo disponível + 20
- **Resultado obtido**: Cédula inválida ❌

## Cenário 5 - Inserção da cédula de valor 50
- **Resultado esperado**: Saldo disponível + 50
- **Resultado obtido**: Cédula inválida ❌

## Cenário 6 - Inserção da cédula de valor 100
- **Resultado esperado**: Saldo disponível + 100
- **Resultado obtido**: Cédula inválida ❌

## Cenário 7 - Impressão do bilhete sem saldo
- **Resultado esperado**: Saldo insuficiente
- **Resultado obtido**: Saldo insuficiente ✅

## Cenário 8 - Imprimir bilhete com saldo
- **Resultado esperado**: Impressão do bilhete e saldo disponível debitado
- **Resultado obtido**: Foi feita a impressão do bilhete ✅
  - Saldo não foi debitado ❌

## Cenário 9 - Solicitação de troco sem saldo
- **Resultado esperado**: "Sem troco disponível"
- **Resultado obtido**: Erro ❌

## Cenário 10 - Solicitação de troco com saldo
- **Resultado esperado**: Devolução do troco
- **Resultado obtido**: Erro ❌
