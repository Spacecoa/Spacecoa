# COLOSSO

**Tecnologia aberta que transfere poder para quem mais precisa.**
Robôs de utilidade pública, feitos para o Brasil, que qualquer coletivo
pode instalar de graça — sem pagar API, sem depender de empresa estrangeira.

```
   RECEBER                ENTENDER                 AGIR
┌────────────┐      ┌────────────────┐      ┌──────────────────┐
│ Carta do   │      │ Robô lê,       │      │ Explicação       │
│ INSS,      │ ───► │ confere na lei │ ───► │ simples +        │
│ diário     │      │ e nos dados    │      │ recurso pronto   │
│ oficial... │      │ públicos       │      │ ou pergunta LAI  │
└────────────┘      └────────────────┘      └──────────────────┘
        Tudo pelo WhatsApp. Tudo conferido antes de responder.
```

## Os projetos, na ordem

| # | Projeto | O que faz | Para quem |
|---|---------|-----------|-----------|
| 0 | [**colosso-core**](https://github.com/Spacecoa/colosso-core) | A caixa de ferramentas comum (IA local, WhatsApp, auditoria) | Quem quer criar um robô novo |
| 1 | [**leia-por-mim**](https://github.com/Spacecoa/leia-por-mim) | Lê cartas do INSS e explica em linguagem simples, com prazo e recurso | Associações de aposentados |
| 2 | [**radar-municipal**](https://github.com/Spacecoa/radar-municipal) | Vigia os gastos da prefeitura e transforma suspeita em pergunta cidadã — agora com emendas federais da CGU e exportação CSV/JSON do recorte visível | Observatórios e jornalistas locais |
| 3 | [**trabalho-justo**](https://github.com/Spacecoa/trabalho-justo) | Mostra quanto o trabalhador de app ganha de verdade e calcula a rescisão | Sindicatos e movimentos de app |
| 4 | [**campo-digno**](https://github.com/Spacecoa/campo-digno) | Verifica aposentadoria rural e híbrida, guia de provas do tempo de campo e seguro-defeso | Sindicatos rurais, colônias de pescadores, assentamentos |
| 5 | [**emendas-rastreaveis**](https://github.com/Spacecoa/emendas-rastreaveis) | Rastreia emendas parlamentares federais até o município: escada empenhado→liquidado→pago, valor por habitante (Censo 2022), URL+data+hash por registro | Jornalistas, observatórios, conselhos de transparência |

**Novato por aqui?** Comece pelo **Leia por Mim** (projeto 1) — é o mais
completo e o README tem passo a passo numerado para instalar.
Prefere ver a apresentação? O site do projeto mora em
[**colosso-site**](https://github.com/Spacecoa/colosso-site) — com a seção
"Fale com um robô", que leva direto ao WhatsApp de cada bot.
O painel do Radar, com as emendas federais dos municípios monitorados,
está em [**radar-municipal-site**](https://github.com/Spacecoa/radar-municipal-site).

## As regras da casa

- **Tripla verificação** — nenhuma resposta sai sem ser conferida na lei
  oficial; se não confere, um humano revisa
- **Código aberto (AGPL-3.0)** — pode copiar, usar e melhorar; não pode fechar
- **Privacidade por desenho (LGPD)** — documento apagado após a leitura,
  telefone vira código irreconhecível
- **Soberania** — a IA roda na sua máquina (modelos abertos via Ollama);
  nenhum dado sai do país
- **Linguagem simples** — feito para trabalhador entender e instalar

## Stack (tudo aberto)

`Python` · `FastAPI` · `Ollama (Qwen)` · `Qdrant` · `PostgreSQL` ·
`Evolution API (WhatsApp)` · `whisper.cpp` · `Docker`

---

*Ecossistema em construção, um eixo por vez. Feito no Brasil, para o Brasil.* 🇧🇷
