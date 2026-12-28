# 🧪 Prompt Estruturado: Geração de Casos de Teste (Anulação de Zonas)

![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)
![DIO](https://img.shields.io/badge/DIO-Desafio%20Criativo-blue?style=for-the-badge)
![Foco](https://img.shields.io/badge/Foco-Engenharia%20de%20Prompt%20%7C%20QA-0ea5e9?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Formato-Markdown-1e293b?style=for-the-badge&logo=markdown)

Repositório criado para o **Desafio Criativo da DIO**, com um prompt reutilizável capaz de transformar a descrição de uma funcionalidade em uma matriz completa e auditável de **casos de teste**.

O exemplo prático foi construído sobre um cenário real de operação: **anulação temporária de zona em painel de alarme (`zone bypass`)** em centrais de monitoramento eletrônico.

---

## 🎯 Objetivo do Projeto

Evitar casos de teste genéricos ou invenções da IA (campos, botões e mensagens inexistentes), estruturando o prompt em três pilares:

1. **Contexto e Caminho Principal:** quem usa, em que situação e o fluxo passo a passo.
2. **Regras de Negócio e Restrições:** validações obrigatórias, limites numéricos, permissões e o que a IA *não* deve inventar.
3. **Cobertura Obrigatória e Formato:** caminho feliz, caminho alternativo, erro/validação, valores de borda e levantamento prévio de ambiguidades.

---

## 📂 Estrutura do Repositório

```text
prompt-casos-de-teste-anulacao-zonas/
├── README.md
└── prompt-casos-de-teste-anulacao-zonas.md
```

* **[`prompt-casos-de-teste-anulacao-zonas.md`](./prompt-casos-de-teste-anulacao-zonas.md):** documento completo contendo o Passo 1, Passo 2, Passo 3 (prompt final consolidado) e checklist de refinamento.

---

## 🚀 Como Usar e Adaptar para Outras Features

1. Abra o arquivo [`prompt-casos-de-teste-anulacao-zonas.md`](./prompt-casos-de-teste-anulacao-zonas.md).
2. Copie o bloco do **Passo 3 — Prompt Final Consolidado**.
3. Substitua apenas a **Funcionalidade**, o **Caminho principal** e as **Regras de negócio** pelos dados da feature que você deseja testar.
4. Cole na IA de sua preferência para receber:
   * Lista de **pontos ambíguos** que precisam ser alinhados com produto/operação.
   * **Tabela Markdown** com `ID`, `Título`, `Tipo`, `Pré-condição`, `Passos` e `Resultado esperado`.

---

## ✅ Checklist de Qualidade do Prompt

- [x] Cada regra de negócio gera pelo menos um caso de erro/validação.
- [x] Casos de borda utilizam limites concretos (`12h` vs. `12h01min` e `10 caracteres` vs. `9 caracteres`).
- [x] Exige apontamento de ambiguidades antes da tabela.
- [x] Proíbe a invenção de campos, botões, telas ou mensagens não descritas.

---

## 👤 Autor

**Maike Simoncini da Silva** — Desenvolvedor & `@Dev_Excelente`

* GitHub: [github.com/Maike-Simoncini](https://github.com/Maike-Simoncini)
* LinkedIn: [linkedin.com/in/maike-simoncini-da-silva-9769b2287](https://www.linkedin.com/in/maike-simoncini-da-silva-9769b2287/)

---

Long live and prosper! 🖖 #MaikeSimonciniDaSilva
