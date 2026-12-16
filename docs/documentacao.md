# Documentação do projeto

## Mapa de navegação
```mermaid
flowchart TD
  H[Início] --> HA[Habilidades e Rotina]
  H --> M[Materiais e Mercado]
  H --> S[Sobre o Projeto e FAQ]
  H --> L[Guia grátis: landing page]
  L --> F[Formulário] --> P[PDF do guia]
  L --> H
```

## Casos de uso
```mermaid
flowchart LR
  V([Visitante / Estudante])
  A([Administrador])
  subgraph Portal
    U1(Explorar trilhas)
    U2(Consultar perguntas frequentes)
    U3(Baixar guia)
    U4(Preencher formulário)
    U5(Atualizar conteúdo)
    U6(Publicar site)
  end
  V --- U1
  V --- U2
  V --- U3
  A --- U5
  A --- U6
  U3 -. "include" .-> U4
  U5 -. "include" .-> U6
```

## Kanban
| Tarefa | Responsável | Status |
|---|---|---|
| Conteúdo das páginas | preencher | preencher |
| Visual e responsividade | preencher | preencher |
| Formulário e guia em PDF | preencher | preencher |
| SEO, sitemap e publicação | preencher | preencher |
| Diagramas e apresentação | preencher | preencher |
