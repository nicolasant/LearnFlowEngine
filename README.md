📘 LearnFlow Engine

Sistema em Python para modelagem, validação e carregamento de configurações de exercícios educacionais a partir de arquivos JSON e TOML.

🚀 Sobre o projeto

O LearnFlow Engine é uma base estruturada para gerenciamento de exercícios, inspirado em plataformas de ensino como o Exercism.

Ele permite:

📂 Carregar configurações a partir de arquivos (.json e .toml)
🧠 Validar automaticamente os dados
🧱 Organizar exercícios em estruturas bem definidas
⚙️ Trabalhar com metadados, arquivos e testes
🔎 Navegar dinamicamente pelos exercícios
🧩 Funcionalidades
✔️ Uso de dataclasses para tipagem forte
✔️ Validação customizada de entrada
✔️ Suporte a JSON e TOML
✔️ Organização de exercícios (concept e practice)
✔️ Estrutura modular e escalável
✔️ Detecção automática de arquivos (solution, test, etc.)
🏗️ Estrutura do sistema

O projeto é baseado em modelos como:

Config → configuração geral
Exercises → agrupamento de exercícios
ExerciseInfo → dados de cada exercício
ExerciseConfig → configuração individual
TestsTOML → leitura de testes
📂 Exemplo de uso
from pathlib import Path
from config import Config

config = Config.load("config.json")

for exercise in config.exercises.all():
    print(exercise.name)
📦 Tecnologias utilizadas
Python 3.10+
dataclasses
pathlib
json
tomllib / tomli
⚠️ Requisitos
Python 3.11+ (ou instalar tomli para versões anteriores)
📌 Objetivo

Este projeto tem como objetivo servir como base para:

plataformas educacionais
sistemas de correção automática
organização de trilhas de aprendizado
ferramentas internas de ensino
👨‍💻 Autor

Desenvolvido por Nicolas Santana

📄 Licença

Este projeto está sob a licença MIT.
