<div align="center">

# 🛠️ Base de Conhecimento | ERP Sankhya

**Portfólio de suporte técnico: diagnóstico, causa raiz e resolução**

![Sankhya](https://img.shields.io/badge/ERP-Sankhya-00875A) ![SQL](https://img.shields.io/badge/SQL-Filtros-336791) ![Fiscal](https://img.shields.io/badge/Fiscal-NF--e%20%7C%20MDF--e-orange) ![Chamados](https://img.shields.io/badge/Chamados-9-blue)

**Autor:** MARCELINO ALBUQUERQUE · [LinkedIn]([https://www.linkedin.com/in/SEU-USUARIO](https://www.linkedin.com/in/marcelino-albuquerque-developer/))

</div>

## 📌 Sobre

Este repositório reúne 9 chamados em que atuei no ERP Sankhya, envolvendo os módulos Comercial, Financeiro, Estoque, Fiscal, Transporte, Acessos e Infraestrutura.

> 🔒 Nomes, empresas e identificadores de documentos foram omitidos para preservar a confidencialidade.

## 🎯 Competências

- Diagnóstico de causa raiz a partir de logs e mensagens de erro
- Rotinas fiscais: NF-e, MDF-e, DANFE e devoluções
- SQL em filtros personalizados
- Cadastros, estoque, permissões e dicionário de dados

## 📑 Índice

| # | Chamado | Módulo | Status |
|---|---|---|---|
| 01 | [Falha no envio de boleto via API bancária](#chamado-01) | Financeiro / API | Diagnosticado e encaminhado |
| 02 | [Filtro dinâmico por filial na Gerência de Vendedores](#chamado-02) | Comercial / SQL | Resolvido |
| 03 | [Rejeição 612 na emissão de MDF-e](#chamado-03) | Transporte / Fiscal | Resolvido |
| 04 | [Erro nos metadados da entidade Produto-pt_BR](#chamado-04) | Infra / Dicionário de Dados | Resolvido |
| 05 | [Proporção de peso e composição de kit](#chamado-05) | Comercial / Estoque | Resolvido |
| 06 | [Estoque físico vs. em trânsito e discriminação em fatura](#chamado-06) | Estoque / Fiscal | Análise de viabilidade concluída |
| 07 | [Criação de natureza analítica de Outras Receitas](#chamado-07) | Financeiro | Resolvido |
| 08 | [Devolução de venda não autorizada (CORE_E01567)](#chamado-08) | Comercial / Fiscal | Diagnosticado e orientado |
| 09 | [Permissões de pedido, NF-e e DANFE](#chamado-09) | Segurança / Acessos | Resolvido |

---

<a id="chamado-01"></a>

## Chamado 01: Falha no envio de boleto via API bancária

**Módulo:** Financeiro / API · **Solicitante:** Gerência · **Status:** Diagnosticado e encaminhado

**Competências:** Análise de logs, integração bancária

### 🔍 Situação-problema

Três boletos não foram registrados no banco via API. A gerência solicitou o diagnóstico do bloqueio.

![Problema do chamado 01](images/chamado-01-problema.png)

### ✅ Resolução

1. **Análise do retorno bancário:** no histórico de boletos, inspecionei a coluna **Retorno do Banco**:

   ```text
   Você precisa contratar um plano para realizar essa requisição.
   ```

2. **Causa raiz:** a integração do Sankhya e os dados dos títulos estavam íntegros. O bloqueio era externo, ligado ao plano de emissão via API no banco/provedor.
3. **Encaminhamento:** orientei a gerência e o financeiro a regularizar o plano. Após a ativação, basta reenviar os títulos pendentes, sem cancelar as notas fiscais.

![Resolução do chamado 01](images/chamado-01-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-02"></a>

## Chamado 02: Filtro dinâmico por filial na Gerência de Vendedores

**Módulo:** Comercial / SQL · **Solicitante:** Área comercial · **Status:** Resolvido

**Competências:** SQL, filtros personalizados, suporte remoto

### 🔍 Situação-problema

Era necessário consultar os indicadores por filial ou no consolidado geral, mas os **Filtros Rápidos** nativos não permitiam adicionar campos.

![Problema do chamado 02](images/chamado-02-problema.png)

### ✅ Resolução

1. **Acesso remoto:** acessei a estação do usuário via AnyDesk, pois a tela não dispõe de compartilhamento direto do filtro.
2. **Filtro personalizado:** criei o filtro **Por Filial (Vazio = Geral)** em **+ Filtro**.
3. **Parâmetro dinâmico (Modo avançado):**

   ```sql
   Empresa->CODEMP = ?:{desc=Filial;tipo=I}
   ```

4. **Validação:** para uma filial, informar o código e aplicar. Para o geral, deixar em branco e usar **Desconsiderar não informados** (ou desativar o filtro).

![Resolução do chamado 02](images/chamado-02-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-03"></a>

## Chamado 03: Rejeição 612 na emissão de MDF-e

**Módulo:** Transporte / Fiscal · **Solicitante:** Compras / Logística · **Status:** Resolvido

**Competências:** MDF-e, regras da SEFAZ, cadastro de cidades

### 🔍 Situação-problema

A SEFAZ rejeitou o manifesto, que ficou em *Aguardando Correção*:

```text
612 - Código de Município diverge da UF de descarga do MDF-e
```

![Problema do chamado 03](images/chamado-03-problema.png)

### ✅ Resolução

1. **Diagnóstico:** verifiquei a relação entre o município de descarga dos documentos e a UF informada na aba **Geral** (PE).
2. **Auditoria:** orientei a validação em **MDF-e > Documentos MDF-e** e conferi a UF e o código IBGE no cadastro da cidade.
3. **Autorização:** após a correção dos documentos vinculados pela usuária, o manifesto foi retransmitido e **autorizado**.

![Resolução do chamado 03](images/chamado-03-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-04"></a>

## Chamado 04: Erro nos metadados da entidade Produto-pt_BR

**Módulo:** Infra / Dicionário de Dados · **Solicitante:** Equipes Comercial e Compras · **Status:** Resolvido

**Competências:** Dicionário de dados, servidor de aplicação

### 🔍 Situação-problema

Vários usuários não conseguiam abrir Portal de Vendas, Portal de Compras e Produtos:

```text
Erro interno: Não foi possível resolver os metadados da entidade 'Produto-pt_BR'
Erro ao carregar os metadados da entidade Produto: null (NullPointerException)
```

![Problema do chamado 04](images/chamado-04-problema.png)

### ✅ Resolução

1. **Recarga pontual:** no Dicionário de Dados, executei **Reiniciar esta unidade de dados** na instância Produto (`TGFPRO`).
2. **Análise:** o erro persistiu junto com `No transaction scope for SessionContext.setRollbackOnly()`, indicando falha no cache em memória do servidor de aplicação (WildFly/JBoss).
3. **Correção:** reiniciei o serviço do Sankhya e atualizei o ambiente.
4. **Liberação:** validei as telas e orientei os usuários a atualizar o navegador (`Ctrl + F5`).

![Resolução do chamado 04](images/chamado-04-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-05"></a>

## Chamado 05: Proporção de peso e composição de kit

**Módulo:** Comercial / Estoque · **Solicitante:** Área comercial · **Status:** Resolvido

**Competências:** Cadastro de produtos, kits, controle de estoque

### 🔍 Situação-problema

Na venda do produto em caixa (kit), o sistema tentava baixar mais de 6 kg do componente por caixa, bloqueando por saldo insuficiente (`CORE_E00001`).

![Problema do chamado 05](images/chamado-05-problema.png)

### ✅ Resolução

1. **Análise:** confirmei que o produto em caixa era um **kit** que consumia o estoque do produto em quilo.
2. **Composição:** ajustei o consumo do componente para **6,0000 kg por caixa** e conferi as unidades alternativas.
3. **Pesos:** em **Medidas e Estoque**, preenchi peso bruto e líquido com **6 kg**, regularizando a baixa.

![Resolução do chamado 05](images/chamado-05-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-06"></a>

## Chamado 06: Estoque físico vs. em trânsito e discriminação em fatura

**Módulo:** Estoque / Fiscal · **Solicitante:** Operações · **Status:** Análise de viabilidade concluída

**Competências:** TOPs, locais de estoque, levantamento de requisitos

### 🔍 Situação-problema

Mercadorias em pedido ou em trânsito somavam-se ao estoque físico (ex.: 500 físicos + 500 em pedido exibidos como 1.000), distorcendo saldos e faturas.

![Problema do chamado 06](images/chamado-06-problema.png)

### ✅ Análise

1. **Estoque:** avaliei alterar a **Atualização do Estoque** na TOP de Pedido de Compra para *Nenhuma* e/ou separar **Locais de Estoque** (físico e em trânsito).
2. **Faturamento:** avaliei separar **Venda Normal** de **Venda para Entrega Futura**, ou discriminar por item (`infAdProd`) na fatura/DANFE.
3. **Entrega:** apresentei a viabilidade e o checklist de definições de negócio para um futuro chamado de implantação.

![Resolução do chamado 06](images/chamado-06-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-07"></a>

## Chamado 07: Criação de natureza analítica de Outras Receitas

**Módulo:** Financeiro · **Solicitante:** Gerência · **Status:** Resolvido

**Competências:** Plano de naturezas, cadastros financeiros

### 🔍 Situação-problema

Uma natureza de receita que a gerência informou ter criado não havia sido gravada na base.

![Problema do chamado 07](images/chamado-07-problema.png)

### ✅ Resolução

1. **Auditoria:** revisei a estrutura `3.00.00.00 - OUTRAS RECEITAS` e fiz a busca por `%consorcio%`.
2. **Cadastro:** criei a natureza `3.60.00.00 - BB Consórcio-Carta Crédit`, respeitando a máscara hierárquica.
3. **Ativação:** marquei **Ativa**, **Analítica** e **Incide no resultado**.

![Resolução do chamado 07](images/chamado-07-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-08"></a>

## Chamado 08: Devolução de venda não autorizada (CORE_E01567)

**Módulo:** Comercial / Fiscal · **Solicitante:** Área comercial · **Status:** Diagnosticado e orientado

**Competências:** Devoluções, TOPs, Simples Nacional

### 🔍 Situação-problema

A nota de devolução permanecia como *Não enviada*. Ao gerar o lote:

```text
Nota não possui os valores de ICMS para SIMPLES NACIONAL (CORE_E01567)
```

![Problema do chamado 08](images/chamado-08-problema.png)

### ✅ Resolução

1. **Diagnóstico:** em **Origem do documento**, constatei que a devolução foi lançada manualmente, sem vínculo com a venda original.
2. **Impacto:** sem o vínculo, não havia herança tributária nem a chave de referência exigida pela SEFAZ.
3. **Orientação:** excluir o rascunho (ainda sem numeração) e gerar a devolução a partir da nota original (**Faturar / Devolver**), ajustando a quantidade.

![Resolução do chamado 08](images/chamado-08-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

<a id="chamado-09"></a>

## Chamado 09: Permissões de pedido, NF-e e DANFE

**Módulo:** Segurança / Acessos · **Solicitante:** Gerência · **Status:** Resolvido

**Competências:** Perfis, grupos e controle de acesso

### 🔍 Situação-problema

A usuária não conseguia emitir pedidos, faturar nem imprimir em uma das empresas:

```text
Imprimir DANFE - O usuário logado não tem permissão para executar esta operação!
```

![Problema do chamado 09](images/chamado-09-problema.png)

### ✅ Resolução

1. **Auditoria:** na rotina **Acessos**, revisei o usuário e seu grupo.
2. **Liberação:** ajustei as permissões em **Portal de Vendas**, **Portal de Vendas > Notas** (incluindo Imprimir/Reimprimir) e **Envio de Notas**.
3. **Sessão:** orientei logoff e novo login para recarregar as permissões.

![Resolução do chamado 09](images/chamado-09-resolucao.png)

<p align="right"><a href="#-índice">⬆️ Voltar ao índice</a></p>

---

## 📁 Estrutura do repositório

```text
.
├── README.md
└── images/
    ├── chamado-01-problema.png
    ├── chamado-01-resolucao.png
    └── ...
```
