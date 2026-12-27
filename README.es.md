# 🖍️ ARA 5412 · Cronista · Dibujo Infantil

[![CI](https://github.com/allyxzs/ara5412/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5412/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5412/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5412/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5412/)

## Acerca de
Agente local-first y trilingüe para **Dibujo Infantil** en el rol de **Cronista**. Conduce el día: guion, bienvenida y plan B.

- 🖍️ Metas de dibujo infantil
- 🖍️ Kit de dibujo infantil
- 🖍️ Calendario de dibujo infantil
- 🖍️ Favoritos de dibujo infantil

## Captura
![ARA 5412 screenshot](docs/screenshot.png)

## Demostración
![ARA 5412 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Ningún dato de niños sale de este dispositivo; contenido educativo según seguridad infantil.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5412.cr` with specs in `spec/ara5412_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
