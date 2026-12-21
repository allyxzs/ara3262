# Cestería · Control de inventario · ARA 3262

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Controla la cobertura de inventario de haz de mimbre, el punto de reorden y el tamaño del pedido en un taller de cestería.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Controla la cobertura de inventario de haz de mimbre, el punto de reorden y el tamaño del pedido en un taller de cestería. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Reordena al llegar al punto, no con el estante vacío.
- El plazo es la promesa del proveedor; la seguridad, tu seguro.
- Cuenta el inventario el mismo día; el ritmo vence a la precisión.
- El inventario parado ata dinero: pide menos, más seguido.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:32620> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Inventario actual (bundles)** = `40.0`
- **Uso por semana** = `6.0`
- **Plazo del proveedor (semanas)** = `2.0`
- **Cobertura de seguridad (semanas)** = `1.0`

Salidas:

- **Semanas de cobertura**: `6.67`
- **Punto de reorden**: `18.0`
- **Pedido sugerido (bundles)**: `2.0`
- **Valor en riesgo**: `288.0`

```console
$ ./bin/ara3262 demo
Basketry Stock Keeper
{"agent": "ara3262", "name": "Basketry Stock Keeper", "inputs": [40.0, 6.0, 2.0, 1.0], "result": [6.67, 18.0, 2.0, 288.0]}
$ ./bin/ara3262 calculate 40.0 6.0 2.0 1.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3262","port":32620}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda de planificación, no sustituye la experiencia de taller: rendimientos, pérdidas y precios son tus entradas, y el material real varía. Verifica las cifras críticas con una pieza de prueba antes de comprometer material caro. La moneda no tiene unidad: usa la tuya.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
