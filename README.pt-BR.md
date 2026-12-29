# Planejador de Vida Urbana · ARA 6096

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6096/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6096/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Vida Urbana logo">

**Planejador da semana na cidade.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador da semana na cidade. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ancore a semana com um prazer fixo: feira no sábado, biblioteca na terça, o banco da praça que é seu no domingo.
- Agrupe tarefas por bairro, não por urgência: uma ida ao outro lado da cidade deve resolver três coisas, não uma.
- Deixe uma noite deliberadamente vazia: a cidade recompensa folga com convites que não dá para agendar.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; sua semana nunca sai desta máquina.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60960> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Planos na cidade a agendar neste mês** = `35.0`
- **Já agendados** = `12.0`
- **Agendados por semana** = `5.0`
- **Semanas do plano** = `4.0`

Saídas:

- **Falta agendar**: `23.0`
- **Necessário por semana**: `5.75`
- **Projeção de agendados**: `32.0`
- **Progresso até aqui (%)**: `34.29`

```console
$ ./bin/ara6096 demo
Urban Life Planner
{"agent":"ara6096","name":"Urban Life Planner","inputs":[35.0,12.0,5.0,4.0],"result":[23.0,5.75,32.0,34.29]}
$ ./bin/ara6096 calculate 35.0 12.0 5.0 4.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6096","port":60960}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Agrupe tarefas por bairro, não por urgência: uma ida ao outro lado da cidade deve resolver três coisas, não uma.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
