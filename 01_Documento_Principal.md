# IA Mentor de Carreira
## Planejamento de produto e especificação do MVP

**Stee — Soluções Tecnológicas Educativas e Empresariais**  
**Proposta de valor:** “Descubra seu potencial. Construa seu futuro.”  
**Versão:** 1.0 · **Data:** 22/12/2026 · **Status:** para revisão e validação

## Controle de versão

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 22/12/2026 | Primeira especificação de planejamento, sem implementação |

## 1. Resumo do projeto
O IA Mentor de Carreira é uma plataforma de exploração profissional em tecnologia. O usuário informa interesses, experiências, conhecimentos, objetivos e preferências de aprendizagem; responde a um questionário; recebe três possibilidades de carreira com justificativas; visualiza competências e lacunas; e organiza um plano inicial de desenvolvimento. Um mentor conversacional com IA apoia dúvidas e estudos com base em conteúdo editorial aprovado.

A plataforma apoia reflexão e tomada de decisão. Não realiza diagnóstico psicológico, não determina aptidão, não garante emprego e não substitui orientação humana especializada.

## 2. Contexto, problema e oportunidade
**Problema a investigar:** pessoas interessadas em tecnologia podem ter dificuldade para compreender a variedade de funções, comparar caminhos, reconhecer competências transferíveis e transformar curiosidade em próximos passos concretos.

**Oportunidade:** reunir exploração guiada, catálogo de carreiras, autoavaliação não clínica, plano de aprendizagem e acompanhamento em uma experiência acessível.

**Premissa:** a existência e intensidade dessas dores em cada segmento precisam ser confirmadas por entrevistas e testes. Não foram utilizados números de mercado nem resultados de pesquisa primária.

## 3. Objetivos e público-alvo
### Objetivo geral
Ajudar pessoas a explorar opções de carreira em tecnologia e transformar uma escolha provisória em um plano de desenvolvimento revisável.

### Objetivos específicos
- Organizar informações profissionais declaradas pelo próprio usuário.
- Apresentar opções diversas e explicáveis.
- Mostrar competências existentes, desejáveis e lacunas percebidas.
- Sugerir ações de aprendizagem e projetos de portfólio.
- Permitir acompanhar metas e revisar preferências.
- Oferecer apoio conversacional delimitado e transparente.

### Segmentos e necessidades
| Segmento | Necessidades e dores a validar | Objetivos | Barreiras possíveis |
|---|---|---|---|
| Ensino médio | desconhecimento das profissões; excesso de opções | explorar áreas e cursos | pouca experiência, acesso limitado, menoridade |
| Técnico/superior | conectar disciplinas e projetos a funções | escolher estágio, especialização ou portfólio | pressão por decisão, informação fragmentada |
| Transição de carreira | reconhecer competências transferíveis | planejar mudança gradual | tempo, renda, confiança e custo de formação |
| Iniciantes | entender pré-requisitos e primeiro projeto | começar com passos realistas | jargão, excesso de conteúdo, falta de orientação |
| Profissionais de TI | comparar especializações e evolução | mudar de área ou aprofundar competências | atualização constante, tempo e vieses de trajetória |

A experiência deve ser mobile-first, com linguagem simples, navegação por teclado, contraste adequado, textos alternativos e compatibilidade com leitores de tela.

## 4. Proposta de valor e diferenciais
**Proposta:** “Descubra seu potencial. Construa seu futuro.”

Diferenciais propostos, sujeitos a validação:
1. Recomendações acompanhadas de razões compreensíveis.
2. Exploração de três alternativas, sem impor uma única carreira.
3. Conexão entre competências, lacunas, projetos e plano de estudos.
4. Recomendações revisáveis conforme o usuário aprende e atualiza o perfil.
5. IA com escopo controlado e base de conhecimento revisada.

## 5. Requisitos funcionais e não funcionais
Os requisitos detalhados e critérios de aceite estão em `03_Requisitos_e_Regras.md`. Em síntese, o MVP inclui conta e consentimento, perfil, questionário, recomendação, mapa de competências, plano, progresso, mentor IA e administração básica.

Requisitos não funcionais prioritários:
- segurança e privacidade desde a concepção;
- responsividade e acessibilidade;
- desempenho adequado em conexões móveis comuns;
- rastreabilidade das versões do questionário, catálogo e algoritmo;
- disponibilidade, backup e recuperação testáveis;
- explicabilidade e possibilidade de corrigir dados.

## 6. Jornadas e fluxos
Ver `04_Jornadas_e_Fluxos.md`. Jornada principal: conhecer o serviço → criar conta e consentir → preencher perfil → responder questionário → revisar resultado → explorar carreiras → escolher uma trilha provisória → executar metas → acompanhar e revisar.

## 7. Catálogo inicial de carreiras
O catálogo inicial contempla Desenvolvimento de Software; Web e Mobile; Ciência e Análise de Dados; IA e Machine Learning; Cibersegurança; Infraestrutura, Cloud e DevOps; Banco de Dados; UX/UI; QA e Testes; Gestão de Projetos e Produtos Digitais; Suporte e Redes. Ver `05_Catalogo_Inicial_Carreiras.md` para atividades, competências essenciais/desejáveis, ferramentas, portfólio e trilhas.

O catálogo deve ser tratado como conteúdo versionado, revisado por especialistas e atualizado periodicamente. Ferramentas citadas são exemplos frequentes, não requisitos universais.

## 8. Lógica de recomendação e uso de IA
Ver `06_Recomendacao_e_IA_Responsavel.md`.

**Recomendação para MVP:** começar com regras e pontuação transparente, não com um modelo treinado para decidir carreira. O algoritmo compara interesses, atividades preferidas, experiências e objetivos com perfis editoriais das carreiras. Exibe três opções, fatores positivos, informações ausentes e ressalva de incerteza.

IA generativa deve ser usada principalmente para explicar conceitos, ajudar a decompor objetivos e responder perguntas com base em conteúdo aprovado. Não deve inventar requisitos, atribuir aptidão ou alterar pontuações sem regra auditável.

## 9. Escopo e backlog do MVP
Ver `07_Escopo_Backlog_MVP.md`.

**Essencial:** página pública; cadastro/autenticação/consentimento; perfil básico; questionário; três recomendações explicadas; mapa de competências; plano inicial; painel simples; mentor IA limitado; administração mínima.

**Próxima versão:** mais trilhas, integrações com plataformas educacionais, exportação de relatório, recomendações adaptativas avançadas e recursos comunitários, após validação.

**Fora do MVP:** recrutamento automatizado, promessa de empregabilidade, avaliação psicológica, matching automático com vagas, rede social, marketplace de cursos e inferência de atributos sensíveis.

## 10. UX/UI e mapa de telas
Ver `08_UX_UI_e_Identidade.md`. Direção: azul-marinho, azul/ciano e branco; cartões arredondados; hierarquia clara; ícones consistentes; linguagem positiva; foco em acessibilidade e dispositivos móveis.

## 11. Arquitetura, dados e integrações
Ver `09_Arquitetura_e_Dados.md`.

Recomendação inicial: aplicação web responsiva com backend modular, banco relacional, autenticação gerenciada ou biblioteca madura, serviço de IA isolado por API e camada de recuperação de conteúdo aprovado. A escolha final depende de competências da equipe, orçamento, requisitos de hospedagem e protótipo.

Entidades centrais: Usuário, Consentimento, Perfil, RespostaQuestionário, QuestionárioVersão, Carreira, Competência, CarreiraCompetência, Recomendação, Plano, EtapaPlano, Meta, Progresso, Conversa, Mensagem, Conteúdo e Auditoria.

## 12. Segurança, privacidade e LGPD
Ver `10_Seguranca_Privacidade_LGPD.md`. Aplicar minimização, finalidade explícita, consentimento quando aplicável, controle de acesso, criptografia, retenção limitada, exportação e exclusão. Não coletar dados sensíveis por padrão. Para menores, desenhar experiência e base legal com análise específica, participação do responsável quando juridicamente exigida e linguagem apropriada. A operação deve passar por validação jurídica especializada.

## 13. Roadmap, riscos e indicadores
Ver `11_Roadmap_Execucao.md` e `13_Riscos_Indicadores_Decisoes.md`.

Indicadores sugeridos: conclusão do questionário, proporção que compreende as justificativas em teste, ativação do plano, retorno ao painel, metas concluídas, satisfação e incidência de respostas inadequadas. Definir metas numéricas somente após linha de base e piloto.

## 14. Hipóteses, decisões pendentes e próximos passos
Hipóteses a validar:
- usuários valorizam três recomendações explicadas em vez de uma classificação única;
- o questionário é compreensível e não excessivamente longo;
- o plano proposto é executável para diferentes disponibilidades de tempo;
- o mentor com conteúdo delimitado agrega valor sem induzir confiança excessiva;
- instituições podem ter interesse em licenciar a solução.

Decisões que a Stee precisa aprovar:
1. Segmento prioritário e faixa etária inicial.
2. Política de acesso de menores e eventual restrição de lançamento inicial a maiores de idade.
3. Carreiras e competências da primeira versão do catálogo.
4. Método, pesos e linguagem da pontuação.
5. Escopo e limites do mentor IA.
6. Stack, hospedagem, provedor de IA e orçamento operacional.
7. Modelo de negócio a testar.
8. Política de retenção, exclusão e atendimento a solicitações LGPD.
9. Responsáveis pela revisão editorial e governança.
10. Critérios de piloto e metas de sucesso.

**Próximo passo recomendado:** realizar descoberta com usuários e especialistas, validar protótipo navegável e revisar este documento antes de autorizar desenvolvimento.
