![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Luna Sentia required](https://img.shields.io/badge/Luna_Sentia-required-111111?logo=ollama&logoColor=white)
![PostgreSQL in Luna Sentia](https://img.shields.io/badge/PostgreSQL-in_Luna_Sentia-4169E1?logo=postgresql&logoColor=white)
![CLAP included](https://img.shields.io/badge/CLAP-included-FFD21E?logo=huggingface&logoColor=black)
![NVIDIA GPU optional](https://img.shields.io/badge/NVIDIA_GPU-optional-76B900?logo=nvidia&logoColor=white)
![Status: v1.9](https://img.shields.io/badge/Status-v1.9-2EA043)

## Store, describe, and find music with LLMs

> Luna Vibia is a local-first music library. It can play its tracks on the host's speakers
> when an LLM asks.

Luna Vibia is the music counterpart of [Luna Visia](https://github.com/pranjallk1995/Luna_Visia)
(images) and [Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia) (documents). An
assistant that generates music stores it here; every track is listened to, measured,
captioned, and tagged locally, and embedded so that a request such as "something for
evening coffee" finds the tracks that sound right, even when no stored word matches.
The listening is done by [CLAP](https://huggingface.co/laion/clap-htsat-unfused)
(`laion/clap-htsat-unfused`), a model that puts music and text in one embedding space.
It ships inside Vibia's image, so there is nothing to install. It uses an NVIDIA GPU
when there is one and the CPU otherwise; Luna Sentia's model writes only the captions.
Cover art comes from Luna Visia. **Add cover** offers **Upload a picture** or **Draw it**: Luna Sentia's image model draws it on this machine's GPU, in one to four minutes, in the background, with the song's title on it, and keeps it in Visia (`draw_track_cover` in chat; needs Luna Sentia 2.3.0 or later).

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Vibia/raw/main/docs/showcase.png" alt="Luna Vibia library playing a looped sleep playlist on an Echo Dot, started from a chat assistant">
</p>

> **Work in progress:** Luna Vibia is a local-first music library under active development. It
> can already play its tracks on the host's speakers when an LLM asks.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Vibia/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Vibia/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Vibia/wiki/MCP-Tools)
- [Operations](https://github.com/pranjallk1995/Luna_Vibia/wiki/Operations)
- [Development](https://github.com/pranjallk1995/Luna_Vibia/wiki/Development)
