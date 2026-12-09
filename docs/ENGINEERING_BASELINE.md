# Baseline de engenharia: Sentinela das Águas Web

> Documento de manutenção baseado nos artefatos e no escopo descritos no repositório. Não equivale a certificação, auditoria de segurança ou validação independente.

## Identificação e maturidade
- **Projeto:** Sentinela das Águas Web
- **Maturidade observada:** Aplicação web em desenvolvimento
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/sentinela-das-aguas-app

## Escopo verificável
Aplicação web com cliente React/Vite, servidor Express/tRPC e schema Drizzle. A Home contém conteúdo de exemplo; integrações de alertas e sensores devem ser verificadas separadamente.

## Arquitetura observável
TypeScript; React; Vite; Express; tRPC; Drizzle.

## Instalação e execução
Use os pré-requisitos e comandos do [README](../README.md). Se algum passo não estiver documentado, registre-o como pendência em vez de presumir uma instalação funcional.

## Plano mínimo de validação
Instalar dependências com lockfile; executar typecheck, lint, testes e build; testar rotas, mapa, filtros e estados vazios; verificar migrações em banco descartável.

## Segurança, privacidade e limites
Não emitir alertas reais sem fonte validada; proteger geolocalização; documentar dados simulados e limites de previsão.

## Critérios de versão
- [ ] Instalação limpa reproduzível.
- [ ] Testes automatizados executados, com resultado registrado.
- [ ] Configuração e segredos documentados com segurança.
- [ ] Dados de demonstração e dependências externas identificados.
- [ ] Changelog, versão e rollback preparados.
- [ ] Evidências de execução sem credenciais ou dados pessoais.

## Manutenção
Atualize este documento quando houver mudanças verificadas. Separe sempre o que está **planejado**, **implementado**, **testado** e **validado externamente**.
