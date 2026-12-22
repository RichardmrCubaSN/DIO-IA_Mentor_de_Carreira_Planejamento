# Escopo e backlog do MVP

## Escopo por horizonte

### Essencial
- Página inicial e explicação transparente.
- Cadastro, autenticação, recuperação e consentimento.
- Perfil profissional básico.
- Questionário com salvamento e revisão.
- Três recomendações com justificativas e ressalvas.
- Mapa de competências declaradas e lacunas de desenvolvimento.
- Plano inicial de estudos com etapas e projetos.
- Painel simples de progresso.
- Mentor IA com escopo controlado e base aprovada.
- Administração básica de carreiras, competências e conteúdos.

### Importante para próxima versão
- Exportação de relatório.
- Mais questionários e trilhas por nível.
- Integração com cursos e plataformas educacionais.
- Recomendações adaptativas com histórico.
- Painel institucional agregado, com privacidade.
- Recursos de mentoria humana e acompanhamento educacional.

### Fora do MVP
- Matching automatizado com vagas ou recrutadores.
- Promessa de colocação profissional.
- Diagnóstico psicológico ou teste de aptidão.
- Rede social, ranking público e competição entre usuários.
- Marketplace de cursos ou pagamentos complexos.
- Inferência de dados sensíveis.
- Aplicativos nativos separados antes de validar web responsiva.

## Backlog priorizado
| Prioridade | Épico | Entrega | Dependência |
|---|---|---|---|
| P0 | Fundamentos | arquitetura, ambientes, autenticação, autorização | decisões de stack |
| P0 | Privacidade | aviso, consentimento, preferências e exclusão | revisão jurídica |
| P0 | Catálogo | carreiras, competências e conteúdo versionado | revisão editorial |
| P0 | Exploração | perfil e questionário | modelo de dados |
| P0 | Recomendação | regras, explicações e testes | catálogo e questionário |
| P0 | Desenvolvimento | mapa, plano e metas | catálogo |
| P0 | Acompanhamento | painel e atualização | plano/progresso |
| P1 | Mentor IA | chat com recuperação e limites | base aprovada e provedor |
| P1 | Administração | CRUD e trilha de auditoria | autorização |
| P2 | Relatórios | exportação e análises ampliadas | piloto e privacidade |

## Critérios objetivos de MVP pronto
- Todos os fluxos P0/P1 definidos para o piloto funcionam em homologação.
- Testes automatizados e manuais cobrem fluxos críticos.
- Não há falhas críticas ou altas de segurança sem plano de mitigação aprovado.
- Usuário pode revisar, corrigir e excluir dados conforme política.
- Recomendação sempre mostra justificativa, ressalva e alternativa.
- Mentor recusa ou redireciona perguntas fora de escopo e sinaliza ausência de fonte.
- Conteúdo do catálogo passou por revisão editorial.
- Acessibilidade básica testada por teclado, leitor de tela e contraste.
- Backups e restauração foram testados.
- Suporte, monitoramento e resposta a incidentes têm responsáveis definidos.

## Dependências críticas
Definição de público/faixa etária, validação jurídica, catálogo revisado, provedor de IA, stack e hospedagem, política de conteúdo, orçamento e plano de piloto.
