# Arquitetura e dados

## Princípios
MVP modular, baixo acoplamento, APIs documentadas, dados estruturados, segurança por padrão e possibilidade de substituir o provedor de IA.

## Arquitetura lógica
```mermaid
flowchart LR
 U[Browser / Mobile Web] --> FE[Frontend responsivo]
 FE --> API[Backend / API]
 API --> AUTH[Autenticação e autorização]
 API --> DB[(Banco relacional)]
 API --> REC[Motor de recomendação]
 API --> KB[Serviço de conteúdo aprovado]
 KB --> VDB[(Índice de busca vetorial opcional)]
 API --> LLM[Gateway de IA]
 LLM --> EXT[Provedor de modelo]
 API --> OBS[Logs, métricas e auditoria]
```

## Opções tecnológicas
| Camada | Opções | Considerações |
|---|---|---|
| Frontend | React/Next.js; Vue/Nuxt; HTML/CSS/JS | Framework facilita componentes; HTML simples reduz curva inicial, mas pode dificultar evolução |
| Backend | .NET 8/ASP.NET Core; Node.js; Python/FastAPI | .NET oferece tipagem e estrutura; Node compartilha linguagem com frontend; Python tem ecossistema IA |
| Banco | PostgreSQL; MySQL | ambos relacionais maduros; escolher conforme experiência, hospedagem e operação |
| Autenticação | serviço gerenciado; solução madura integrada ao backend | reduzir risco de criar autenticação própria |
| IA | API de provedor com gateway próprio | controlar custos, logs, limites e troca de modelo |
| Hospedagem | cloud gerenciada ou container | comparar região, backup, suporte, custo e operação |

## Recomendação preliminar
Uma aplicação web responsiva, backend modular e PostgreSQL ou MySQL, com motor de recomendação determinístico separado do serviço de IA. A stack definitiva deve ser escolhida após avaliação da experiência da equipe Stee, protótipo, requisitos de hospedagem e custo total. Não é prudente fixar fornecedor antes dessa análise.

## Entidades principais
| Entidade | Campos iniciais |
|---|---|
| Usuario | id, email, hash_credencial/identificador_auth, status, criado_em |
| Consentimento | id, usuario_id, finalidade, versao_aviso, escolha, data |
| Perfil | id, usuario_id, objetivo, experiencia_resumida, disponibilidade, preferencias |
| QuestionarioVersao | id, versao, status, publicado_em |
| Pergunta | id, questionario_versao_id, tipo, texto, ordem |
| Resposta | id, usuario_id, pergunta_id, valor, atualizado_em |
| Carreira | id, slug, nome, descricao, status, versao |
| Competencia | id, nome, categoria, descricao |
| CarreiraCompetencia | carreira_id, competencia_id, nivel_referencia, essencial |
| Recomendacao | id, usuario_id, versao_algoritmo, criada_em, explicacoes |
| RecomendacaoItem | recomendacao_id, carreira_id, indice_correspondencia, fatores |
| Plano | id, usuario_id, carreira_id, status, criado_em |
| EtapaPlano | id, plano_id, titulo, ordem, descricao |
| Meta | id, etapa_id, descricao, prazo_opcional, status |
| Progresso | id, meta_id, status, atualizado_em |
| Conteudo | id, titulo, corpo, fonte, revisao_em, status, versao |
| Conversa/Mensagem | id, usuario_id, contexto_minimo, papel, texto, criado_em |
| Auditoria | id, ator, acao, recurso, data, metadados_minimos |

## Relacionamentos
- Usuário 1:N Respostas, Consentimentos, Recomendações, Planos e Conversas.
- QuestionárioVersão 1:N Perguntas.
- Carreira N:N Competência via CarreiraCompetência.
- Recomendação 1:N RecomendaçãoItem.
- Plano 1:N Etapas; Etapa 1:N Metas; Meta 1:N Progresso.
- Conteúdo pode estar associado a uma ou mais carreiras/competências.

## APIs conceituais
- `POST /auth/...` — autenticação (preferencialmente delegada).
- `GET/PUT /me/profile` — consultar/atualizar perfil.
- `GET /questionnaires/current` e `POST /questionnaires/responses`.
- `POST /recommendations/generate` — gerar resultado versionado.
- `GET /careers` e `GET /careers/{slug}`.
- `GET/POST /plans` e `PATCH /goals/{id}`.
- `POST /mentor/messages` — enviar pergunta ao gateway IA.
- `GET/POST/PATCH /admin/catalog/...` — administração protegida.

Contratos devem incluir validação, paginação, códigos de erro consistentes, idempotência onde necessário e autorização por recurso.

## Operação
- Ambientes separados: desenvolvimento, homologação e produção.
- Segredos em cofre/variáveis protegidas; nunca em repositório.
- Migrações versionadas e revisadas.
- Logs estruturados sem armazenar conversas ou dados pessoais em excesso.
- Métricas: latência, erros, consumo de tokens, custo, disponibilidade.
- Backups automáticos e testes periódicos de restauração.
- Plano de rollback e controle de versões do algoritmo, questionário e catálogo.
