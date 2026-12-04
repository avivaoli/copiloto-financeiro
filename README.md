# Copiloto Financeiro · v0.0.1 beta

Antes de parcelar, saiba quanto da sua renda **já tem dono**.

Protótipo funcional (web app mobile) do Copiloto Financeiro, projeto Startup One do MBA em Empreendedorismo e Inovação da FIAP. Esta é uma versão **0.0.1 beta**: serve para testes e ajustes, não é a versão 1.0.

## Como abrir

- Pelo GitHub Pages (depois de ativado): `https://crizatip.github.io/copiloto-financeiro/`
- Ou baixe o `index.html` e abra em qualquer navegador, inclusive no celular.

Funciona em qualquer tela a partir de 320 px de largura. No computador, o app aparece numa coluna do tamanho de um celular.

## O que já funciona

| Processo | Telas |
|---|---|
| 1 · Cadastro | Boas-vindas, conta, sobre você, renda, gastos fixos, parcelas e dívidas, reserva e limite, primeiro raio-X |
| 2 · Nova compra ou dívida | Pergunta em texto livre (ou ditado), detalhes, veredito, impacto mês a mês, alternativas, decisão e registro |
| 3 · Consulta do comprometimento | Início, Carteira, mês detalhado, projeção 12 meses, detalhe do compromisso, adicionar compromisso, Metas, Perfil |

**Vereditos:** Pode ir · Vai com calma · Segura um pouco.

- **Pode ir:** as parcelas ficam dentro do limite escolhido (padrão 25% da renda) em todos os meses.
- **Vai com calma:** em algum mês as parcelas passam do limite.
- **Segura um pouco:** em algum mês a renda não fecha.

Para testar sem cadastrar nada, use **Explorar com dados de exemplo** (persona Camila: renda de R$ 5.200, 4 parcelas).

## Limitações desta versão

- Os dados ficam só no navegador do aparelho (localStorage). Não há login, servidor nem sincronização.
- Open Finance, leitura de fatura e foto de etiqueta aparecem como "em breve".
- O ditado por voz depende do navegador (funciona no Chrome para Android).
- Os cálculos são estimativas e não são recomendação financeira.

## Estrutura

Um único arquivo `index.html` (HTML, CSS e JavaScript, sem dependências além da fonte Inter do Google Fonts).
