# SCB-SAD-001 | arquitetura candidata
C4 contexto: leitor e administrador interagem com SCB; serviço de email transacional externo. Containers: Jornada Expo, Studio React Web, API NestJS, PostgreSQL. HTTPS REST; clientes não acessam banco. Studio é web separado, mesma API e identidade. Form Engine é biblioteca, não serviço.
```mermaid
flowchart LR
 U[USER] --> J[Jornada Expo]
 A[ADMIN] --> S[Studio Web]
 J --> API[NestJS]
 S --> API
 API --> DB[(PostgreSQL)]
 API --> E[Email]
 J -. biblioteca .-> F[Form Core]
 S -. biblioteca .-> F
 API -. biblioteca .-> F
```
Monorepo: apps/jornada, apps/studio, apps/api; packages/form-core, form-renderer-native, form-builder-web, contracts, content, design-tokens. Evite fragmentação prematura; extraia pacotes só quando fronteiras justificarem. API módulos identity, content, publishing, planner, responses, progress, audit. Dependência domínio → nenhuma infraestrutura; aplicação → interfaces; adaptadores implementam portas. Prisma proposto; Docker Compose para PostgreSQL e email local; CI com lint/typecheck/test/build. ADRs: Expo, Nest, PG, monólito, REST, monorepo, server authoritative, motor metadata-driven, versões, privacidade, core puro, registry, adapters, validação compartilhada. Documentar decisões e alternativas na fase 00. Não usar framework de UI no core.
