# 🎯 Desafio Criativo DIO: Prompt para Geração de Casos de Teste de uma Feature

**Autor:** Maike Simoncini da Silva (`@Dev_Excelente`)  
**GitHub:** [github.com/Maike-Simoncini](https://github.com/Maike-Simoncini)  
**Contexto:** Central de Monitoramento Eletrônico de Alarmes (Semelc Sistemas Eletrônicos Ltda.)  
**Feature:** Anulação temporária de zona em painel de alarme (`zone bypass`)

---

## 🧩 Passo 1 — Descrição da Feature e Saída Esperada

```text
Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: Anulação temporária de zona em painel de alarme
Produto: Central de monitoramento eletrônico de alarmes e rastreamento (Semelc)
Quem executa essa ação: Operador Central de Monitoramento autenticado, durante turno (inclusive 12x36 noturno), após validação de protocolo com cliente ou técnico de campo

O caminho principal, passo a passo:
1. O operador localiza a conta do cliente e abre o painel de zonas ativas.
2. O sistema exibe o status atual das zonas, alertas pendentes e tempo de anulação disponível.
3. O operador seleciona a zona alvo, informa o motivo e confirma a anulação.
4. O sistema registra o evento no log auditável, atualiza o status da zona para anulada e exibe confirmação na tela.

Quero receber 10 casos de teste, cada um com: identificador, título, pré-condição, passos, resultado esperado.
```

---

## 🧱 Passo 2 — Regras de Negócio, Tipos de Caso, Formato e Restrições

```text
Regras de negócio que valem para essa funcionalidade:
- A anulação só é permitida para contas com permissão ativa de operação e motivo obrigatório preenchido (mínimo de 10 caracteres).
- Cada anulação temporária tem duração máxima de 12 horas por ciclo, salvo autorização expressa de supervisão.
- Zonas críticas de pânico/incêndio não podem ser anuladas por operador padrão.

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: operador aplica anulação em lote para zonas de um mesmo setor autorizado ou estende o prazo dentro do limite.
- Erro e validação: uma tentativa que viola cada regra listada acima.
- Borda: duração exatamente em 12 horas, duração em 12 horas e 1 minuto, motivo com 10 caracteres e motivo com 9 caracteres.

Formato da resposta: tabela em Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago como "o sistema funciona corretamente". Diga o que aparece na tela.
```

---

## 🚀 Passo 3 — Prompt Final Consolidado

```text
Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: Anulação temporária de zona em painel de alarme
Produto: Central de monitoramento eletrônico de alarmes e rastreamento (Semelc)
Quem executa essa ação: Operador Central de Monitoramento autenticado, durante turno (inclusive 12x36 noturno), após validação de protocolo com cliente ou técnico de campo

O caminho principal, passo a passo:
1. O operador localiza a conta do cliente e abre o painel de zonas ativas.
2. O sistema exibe o status atual das zonas, alertas pendentes e tempo de anulação disponível.
3. O operador seleciona a zona alvo, informa o motivo e confirma a anulação.
4. O sistema registra o evento no log auditável, atualiza o status da zona para anulada e exibe confirmação na tela.

Regras de negócio que valem para essa funcionalidade:
- A anulação só é permitida para contas com permissão ativa de operação e motivo obrigatório preenchido (mínimo de 10 caracteres).
- Cada anulação temporária tem duração máxima de 12 horas por ciclo, salvo autorização expressa de supervisão.
- Zonas críticas de pânico/incêndio não podem ser anuladas por operador padrão.

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: operador aplica anulação em lote para zonas de um mesmo setor autorizado ou estende o prazo dentro do limite.
- Erro e validação: uma tentativa que viola cada regra listada acima.
- Borda: duração exatamente em 12 horas, duração em 12 horas e 1 minuto, motivo com 10 caracteres e motivo com 9 caracteres.

Quero receber 10 casos, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago. Diga o que aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
```

---

## ✅ Checklist de Refinamento Aplicado

- [x] Cada regra de negócio gera ao menos um caso de erro/validação.
- [x] Os casos de borda utilizam valores concretos (`12h` vs. `12h01min` e `10 caracteres` vs. `9 caracteres`).
- [x] O prompt exige identificação prévia de pontos ambíguos antes da tabela.
- [x] O prompt restringe invenção de campos, botões, telas ou mensagens não descritas.

---

Long live and prosper! 🖖 #MaikeSimonciniDaSilva
