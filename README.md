# Nexus — Portfólio público

> Aplicativo para apoiar a rotina de igrejas e ministérios, reunindo gestão de pessoas, organização institucional, comunicação, financeiro e experiências de apresentação em um mesmo ecossistema.

**Status:** Projeto privado em desenvolvimento e refinamento contínuos.

**[Abrir apresentação visual](./index.html)** · **[GitHub do desenvolvedor](https://github.com/luka8013)**

## Sobre o projeto

Desenvolvimento de aplicativo de gestão institucional para Android, com integrações e módulo desktop em evolução. A experiência precisa atender usuários com diferentes níveis de permissão e preservar o isolamento dos dados de cada instituição.

## Problema

Rotinas administrativas e de comunicação costumam ficar espalhadas entre planilhas, mensagens e ferramentas separadas. Isso dificulta a organização e o acompanhamento por equipes com responsabilidades distintas.

## Solução

Centralizar fluxos relevantes em uma interface acessível, com autenticação, papéis de acesso e módulos específicos para pessoas, agenda, avisos e registros financeiros.

## Funcionalidades

- **Perfis e permissões:** Organização de acesso por responsabilidades institucionais, com regras de autorização no backend.
- **Pessoas e comunidade:** Cadastros, convites, perfis e informações vinculadas à instituição.
- **Agenda e avisos:** Recursos para eventos, comunicados e organização das atividades.
- **Gestão financeira:** Registros de dízimos, ofertas e acompanhamento financeiro institucional.
- **Mídia e projeção:** Experiência para apresentação de músicas e letras; sincronização automática em aperfeiçoamento.
- **Experiência multiplataforma:** Aplicativo Android e fluxos de uso no Windows desenvolvidos como partes do ecossistema.

## Tecnologias e arquitetura

React Native, Expo SDK 58, TypeScript, Supabase, PostgreSQL / RLS, Cloudinary.

- **Interface:** React Native, Expo e TypeScript para telas, navegação e componentes.
- **Dados e identidade:** Supabase Auth, PostgreSQL e RLS para organização de acesso e dados.
- **Serviços e mídia:** Edge Functions e Cloudinary para operações e imagens com controle de acesso.
- **Qualidade:** Testes de regras, verificações TypeScript e evolução incremental de módulos.

## Aprendizados técnicos

- Modelagem de permissões por perfil e instituição
- Divisão de responsabilidades entre frontend, banco e funções de servidor
- Construção de fluxos multiplataforma e componentes reutilizáveis

## Privacidade e acesso ao código

O código-fonte original está em um **repositório privado**. Este repositório público publica somente a apresentação do projeto; não contém código de produção, dados de usuários ou clientes, chaves, configurações de banco ou APKs.

A prévia de interface na página é **ilustrativa**, e não uma captura real. Módulos e integrações em evolução. A apresentação é demonstrativa, não uma tela real do aplicativo.

## Autor

[GitHub: @luka8013](https://github.com/luka8013)
