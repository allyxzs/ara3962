# Entrenador de la Primera Venta · ARA 3962

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Entrenador de la Primera Venta logo">

**Entrenador práctico de ingresos extra con desafíos semanales y registro de progreso.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Entrenador práctico de ingresos extra con desafíos semanales y registro de progreso. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Un desafío semanal funciona cuando el valor es lo bastante pequeño para repetirse cada semana.
- Registra el progreso el mismo día: el porcentaje de adherencia solo es honesto con registros reales.
- ¿Perdiste una semana? Reinicia la cuenta, mantén el valor: la racha se reconstruye más rápido que el presupuesto.
- Sube el valor semanal solo tras dos semanas completas en el nivel actual.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:39620> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Valor del desafío semanal** = `200`
- **Semanas del desafío** = `12.0`
- **Semanas completadas hasta aquí** = `6.0`
- **Tasa de acierto hasta aquí (%)** = `75.0`

Salidas:

- **Meta total del desafío**: `2400.0`
- **Apartado hasta aquí**: `900.0`
- **Adherencia hasta aquí (%)**: `50.0`
- **Aún falta**: `1500.0`

```console
$ ./bin/ara3962 demo
First Sale Coach
{"agent": "ara3962", "name": "First Sale Coach", "inputs": [200, 12.0, 6.0, 75.0], "result": [2400.0, 900.0, 50.0, 1500.0]}
$ ./bin/ara3962 calculate 200 12.0 6.0 75.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3962","port":39620}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números financieros nunca salen de esta máquina; la exportación e importación son archivos JSON locales que tú controlas.

## Límites honestos

Herramienta educativa de organización solamente: sin recomendación financiera personalizada, sin conectar cuenta bancaria, sin promesa de retorno y sin recomendación de producto, inversión, préstamo, impuesto o seguro para tu caso. Cada número lo escribes tú, las tasas son supuestos que eliges y los escenarios son aritmética, no previsión. Las decisiones reales piden tu propia investigación y, cuando importa, un profesional cualificado y fuentes oficiales (extractos, contratos, hacienda, aseguradora).

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso financiero verificado a mano, variante, validación, límites educativos en los tres idiomas, exportación/importación locales, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
