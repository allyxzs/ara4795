# Planejador de Produção Teatral · ARA 4795

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4795/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4795/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Produção Teatral logo">

**Planejador local de produção teatral com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de produção teatral com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Data de estreia vira número semanal: cenas restantes divididas pelas semanas de ensaio. Ajuste o ritmo, nunca o aquecimento ou o dia de descanso.
- Produção é hospitalidade com planilha: orce as linhas chatas primeiro, confirme direitos e espaço por escrito e pague as pessoas na data prometida.
- Progresso é informação, não pressão: uma semana de ensaio mais lenta é dado para o plano, e descanso e aquecimento vêm antes da pressa para a estreia.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas produções ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:47950> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Tarefas de produção planejadas** = `58.0`
- **Já feito** = `14.5`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `10.0`

Saídas:

- **Falta fazer**: `43.5`
- **Necessário por semana**: `4.35`
- **Projeção no prazo**: `24.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4795 demo
Theatre Production Planner
{"agent": "ara4795", "name": "Theatre Production Planner", "inputs": [58.0, 14.5, 1.0, 10.0], "result": [43.5, 4.35, 24.5, 25.0]}
$ ./bin/ara4795 calculate 58.0 14.5 1.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4795","port":47950}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de palco nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Peças e textos protegidos só aparecem em trechos curtos com crédito; confira os direitos de encenação antes de montar qualquer obra que não seja sua. Produção é hospitalidade com planilha: orce as linhas chatas primeiro, confirme direitos e espaço por escrito e pague as pessoas na data prometida.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (47xx · Teatro, Palco & Performance).
