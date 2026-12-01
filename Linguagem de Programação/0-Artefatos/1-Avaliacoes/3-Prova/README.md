# Avaliação 4 - JavaScript (Classes)

**Objetivo:** Nesta avaliação você vai aplicar o que vimos sobre classes: escrever a classe e o `constructor`, controlar o acesso a uma propriedade com `get`, `set` e campo privado, e criar um método que muda o estado do objeto respeitando a regra. A questão roda no terminal, com `node`. Crie o arquivo `ex-1.js`.

## (10,0) Questão Única - A Caixa d'Água da Escola

A caixa d'água tem uma capacidade máxima, e ninguém pode gravar nela um valor impossível — nem negativo, nem acima da capacidade. O nível em porcentagem não fica guardado em lugar nenhum: é calculado na hora em que alguém pergunta.

### O que você deve fazer

1. **A classe e o campo privado:** Crie a classe `CaixaDagua`. Ela começa com o campo privado `#litros = 0;`, escrito antes do `constructor`. O `constructor(capacidade)` guarda `this.capacidade`.
2. **Ler:** Crie o `get litros()`, que apenas retorna `this.#litros`.
3. **Gravar com regra:** Crie o `set litros(valor)`:
   - se `valor` for **menor que zero** ou **maior que `this.capacidade`**, imprima `Valor inválido: 1500. A caixa guarda no máximo 1000 litros.` e não altere nada;
   - senão, grave o valor e imprima `Caixa com 800 litros.`
4. **Nível calculado:** Crie o `get nivel()`, que devolve a porcentagem de água, assim: `80%`. A conta é `litros / capacidade * 100`, e o `toFixed(0)` tira as casas decimais. Repare: a caixa não guarda nenhum `#nivel` — o valor é calculado na hora.
5. **Consumir:** Crie o método `consumir(valor)`, que tira `valor` litros da caixa **passando pelo setter** (`this.litros = this.litros - valor`), para que a regra do item 3 valha também aqui.
6. **Testar:** Crie uma caixa de 1000 litros e teste nesta ordem: grave 800 litros, mostre o nível, consuma 300, mostre o nível, tente gravar 1500 e tente consumir 900.
