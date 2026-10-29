![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Luna Sentia required](https://img.shields.io/badge/Luna_Sentia-required-111111?logo=ollama&logoColor=white)
![PostgreSQL in Luna Sentia](https://img.shields.io/badge/PostgreSQL-in_Luna_Sentia-4169E1?logo=postgresql&logoColor=white)
![CLAP on CPU](https://img.shields.io/badge/CLAP-on_CPU-FFD21E?logo=huggingface&logoColor=black)
![Status: early](https://img.shields.io/badge/Status-early-D29922)

## Store, describe, and find music with LLMs

> **Work in progress:** Luna Vibia is a local-first music library under active development. It
> can already play its tracks on the host's speakers when an LLM asks.

Luna Vibia is the music counterpart of [Luna Visia](https://github.com/pranjallk1995/Luna_Visia)
(images) and [Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia) (documents). An
assistant that generates music stores it here; every track is listened to, measured,
captioned, and tagged locally, and embedded so that a request such as "something for
evening coffee" finds the tracks that sound right, even when no stored word matches.
The listening is done by [CLAP](https://huggingface.co/laion/clap-htsat-unfused)
(`laion/clap-htsat-unfused`), a model that puts music and text in one embedding space;
it runs on the CPU inside Vibia, so only the captions use Luna Sentia's model.
Cover art comes from Luna Visia.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Vibia/raw/main/docs/showcase.png" alt="Luna Vibia library playing a looped sleep playlist on an Echo Dot, started from a chat assistant">
</p>

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Vibia/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Vibia/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Vibia/wiki/MCP-Tools)
- [Operations](https://github.com/pranjallk1995/Luna_Vibia/wiki/Operations)
- [Development](https://github.com/pranjallk1995/Luna_Vibia/wiki/Development)
