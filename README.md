# 🎵 StreamFlow

Sistema de streaming desenvolvido em Java com foco na prática de Programação Orientada a Objetos (POO), Interfaces, Polimorfismo e Coleções.

## 📖 Sobre o Projeto

O StreamFlow é uma aplicação de console que simula uma plataforma de streaming capaz de reproduzir diferentes tipos de conteúdo, como músicas, podcasts e audiobooks.

O objetivo principal do projeto é aplicar conceitos fundamentais da Programação Orientada a Objetos, explorando herança, interfaces, polimorfismo, composição e gerenciamento de coleções.

---

## 🎯 Objetivos de Aprendizado

* Aplicar Programação Orientada a Objetos na prática
* Utilizar interfaces para abstrair comportamentos
* Explorar polimorfismo sem utilização de condicionais desnecessárias
* Trabalhar com coleções (`List`)
* Modelar relacionamentos entre classes
* Praticar organização e separação de responsabilidades
* Desenvolver pensamento arquitetural para sistemas orientados a objetos

---

## 🚀 Funcionalidades

### Usuários

* Cadastrar usuário
* Listar usuários

### Playlists

* Criar playlists
* Associar playlists a usuários
* Listar playlists
* Remover playlists

### Conteúdos

* Cadastrar músicas
* Cadastrar podcasts
* Cadastrar audiobooks
* Listar conteúdos

### Reprodução

* Reproduzir conteúdo individual
* Reproduzir playlist completa
* Registrar histórico de reprodução

### Histórico

* Listar histórico de conteúdos reproduzidos
* Consultar reproduções realizadas pelo usuário

---

## 🏗️ Conceitos Aplicados

### Interfaces

O sistema utiliza interfaces para definir comportamentos comuns entre diferentes tipos de conteúdo.

Exemplos:

* Conteúdos reproduzíveis
* Conteúdos favoritados
* Conteúdos baixáveis

### Polimorfismo

Músicas, podcasts e audiobooks são tratados de forma genérica durante a reprodução, permitindo que o sistema execute comportamentos específicos sem depender de estruturas condicionais.

### Coleções

Utilização de listas para armazenamento de:

* Usuários
* Playlists
* Conteúdos
* Histórico de reproduções

### Composição

Relacionamento entre:

* Usuário → Playlists
* Playlist → Conteúdos
* Usuário → Histórico

---

## 📂 Estrutura do Projeto

```text
src
├── model
├── service
├── interfaces
├── enums
└── application
```

---

## 🧠 Desafios Técnicos

Durante o desenvolvimento foram explorados problemas comuns encontrados em sistemas reais:

* Definição de responsabilidades entre classes
* Gerenciamento de relacionamentos entre objetos
* Reutilização de código através de abstrações
* Uso correto de interfaces
* Aplicação de polimorfismo
* Controle de histórico de execução
* Busca de objetos já existentes em vez de recriação desnecessária

---

## 🔮 Melhorias Futuras

* Persistência de dados em arquivos
* Integração com banco de dados
* Tratamento de exceções personalizadas
* Sistema de busca avançada
* Ordenação de playlists
* Estatísticas de reprodução
* Interface gráfica
* API REST com Spring Boot

---

## 🛠️ Tecnologias Utilizadas

* Java
* IntelliJ IDEA
* Git
* GitHub

---

## 📚 Conhecimentos Exercitados

* Classes e Objetos
* Encapsulamento
* Herança
* Polimorfismo
* Interfaces
* Classes Abstratas
* Coleções (`List`)
* Organização em camadas
* Boas práticas de programação

---

## 👨‍💻 Autor

Projeto desenvolvido para consolidar conhecimentos em desenvolvimento backend com Java e aplicação de boas práticas de programação.
