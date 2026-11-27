# Baseline consolidada (VIS/SRS/WBS)
Produto gratuito complementar ao e-book Empreendedorismo em Enfermagem, pt-BR. 20 capítulos, três trilhas, planner, exercícios, checklists, progresso e caderno de decisões. Backend desde início. Android/iOS/Web. IA futura, sem monetização, teoria integral, prontuário, atendimento clínico ou marketplace. USER realiza atividades próprias; ADMIN administra conteúdo e contas, sem leitura de respostas alheias. Editor visual e publicação dinâmica são propostas incluídas no cenário de implementação. Não criar capítulos além dos 20 no MVP sem aprovação; motor deve suportar expansão.
## Requisitos rastreáveis (grupos do SRS)
| IDs | Entrega |
|---|---|
| RF-001–009 | Cadastro, login, recuperação, logout, perfil, aceites, RBAC, exclusão; login externo opcional |
| RF-010–020 | Planner: objetivo, frequência, dias, período, duração, obstáculo, retomada, ritual, sessões, notas, último capítulo |
| RF-021–029 | Catálogo, instruções, exemplos, navegação, leitura, versões, publicação homologada |
| RF-030–035 | Três trilhas, associação, alternância, resposta única, progresso e todos os capítulos |
| RF-036–055 | Motor: tipos do catálogo, grupos, tabelas, cálculos, validação, rascunho, edição, avisos, conclusão e compatibilidade |
| RF-056–066 | Progresso por dimensão, capítulo, trilha, global, leitura, sessões, recálculo, indisponibilidade; histórico opcional |
| RF-067–073 | Caderno, consulta, atualização; exportações opcionais fora do esforço-base |
| RF-074–084 | Persistência, autosave, recuperação, estado, falhas, retry, concorrência, versões; offline persistente opcional |
| RF-085–094 | Importar, validar, versionar, homologar, publicar, histórico, contas, papéis; editor visual promovido a proposta MVP |
| RF-095–103 | Privacidade, avisos, direitos, auditoria, isolamento, logs e canal |
| REC-001–020 | Um requisito por capítulo; fonte detalhada: catalog.json e SCB-CNT-001.md |
## Regras
Resposta única ativa por usuário/capítulo, compartilhada entre trilhas; versão histórica preservada. Rascunho parcial válido; conclusão depende de critérios homologados. Edição reabre conclusão. Progresso = .2 reflexão + .6 prática + .2 checklist; médias sem duplicar capítulos; leitura e sessões independentes. Sem redistribuição de peso; indicador indisponível se dimensão não homologada. Não confundir preenchimento com competência. Backend deriva identidade da sessão, valida e calcula. Revisão otimista; conflito não sobrescreve. Publicação imutável, somente após aprovação registrada. Dois papéis, sem terceiro gestor. Não registrar dados identificáveis de pacientes; aviso não garante detecção.
## EAP de referência (horas, não compromisso)
| Pacote | Horas |
|---|---:|
| 1.1 Gestão e requisitos | 96 |
| 1.2 Arquitetura e infraestrutura | 104 |
| 1.3 Backend | 268 |
| 1.4 Form Engine | 328 |
| 1.5 Studio | 296 |
| 1.6 Jornada | 336 |
| 1.7 Conteúdo | 112 |
| 1.8 Segurança | 108 |
| 1.9 Qualidade | 240 |
| 1.10 Operação | 136 |
| Total dos subtotais anteriores | 2024 |
Reserva 20%, 2428,8h. O detalhamento anterior contém divergências aritméticas a reconciliar antes de orçamento. Oito sprints de duas semanas são cenário, não prazo garantido. Dependências: contratos → núcleo → adaptadores/API → integração → homologação → submissão. Não confundir submissão com aprovação nas lojas.
