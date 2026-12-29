# Planificador de Vida Urbana · ARA 6096

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6096/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6096/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Vida Urbana logo">

**Planificador de la semana en la ciudad.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador de la semana en la ciudad. La demo es offline y determinística: misma entrada, misma salida, siempre.

- Ancla la semana con un placer fijo: mercado el sábado, biblioteca el martes, el banco de la plaza que es tuyo el domingo.
- Agrupa los encargos por barrio, no por urgencia: un viaje al otro lado de la ciudad debe resolver tres cosas, no una.
- Deja una noche deliberadamente vacía: la ciudad recompensa la holgura con invitaciones que no se pueden agendar.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; tu semana nunca sale de esta máquina.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60960> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinística)

Entradas (ver `exemplo/entrada.json`):

- **Planes en la ciudad por agendar este mes** = `35.0`
- **Ya agendados** = `12.0`
- **Agendados por semana** = `5.0`
- **Semanas del plan** = `4.0`

Salidas:

- **Falta agendar**: `23.0`
- **Necesario por semana**: `5.75`
- **Proyección de agendados**: `32.0`
- **Progreso hasta aquí (%)**: `34.29`

```console
$ ./bin/ara6096 demo
Urban Life Planner
{"agent":"ara6096","name":"Urban Life Planner","inputs":[35.0,12.0,5.0,4.0],"result":[23.0,5.75,32.0,34.29]}
$ ./bin/ara6096 calculate 35.0 12.0 5.0 4.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara6096","port":60960}` |
| `GET /api/demo` | Demo determinística en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Salud y emergencia son solo educativos: en una emergencia, llama a los servicios de emergencia. Agrupa los encargos por barrio, no por urgencia: un viaje al otro lado de la ciudad debe resolver tres cosas, no una.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinístico), la demo, diff del gráfico y compilación limpia.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
