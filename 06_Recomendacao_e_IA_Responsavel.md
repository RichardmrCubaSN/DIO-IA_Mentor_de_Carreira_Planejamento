# Método de recomendação e IA responsável

## Princípio
A plataforma sugere caminhos para explorar; não mede potencial humano nem prevê sucesso. O usuário mantém controle sobre dados, interpretação e decisão.

## Pontuação explicável para o MVP
Criar uma matriz editorial por carreira com dimensões como:
- interesse por tipos de atividade;
- preferência por trabalhar com pessoas, sistemas, dados ou criação;
- experiências/projetos declarados;
- conhecimentos que o usuário afirma possuir;
- objetivos e contexto de aprendizagem.

Uma configuração inicial possível é pontuar cada dimensão em escala normalizada e aplicar pesos documentados. Os pesos são hipótese de produto e devem ser calibrados com especialistas e testes, não apresentados como ciência validada. Não usar idade, gênero, raça, religião, saúde, deficiência ou outros dados sensíveis na pontuação.

**Exibição:** “Afinidade estimada: maior / moderada / exploratória” ou escala qualitativa equivalente. Se for exibido percentual, deixar explícito que é índice interno de correspondência de respostas, não probabilidade de adequação ou sucesso. Recomenda-se evitar percentuais na primeira versão.

## Justificativa
Para cada recomendação, mostrar:
- respostas que contribuíram;
- experiências relacionadas;
- competências já declaradas;
- competências que podem ser desenvolvidas;
- informações que ainda não foram fornecidas;
- por que a carreira pode ou não combinar com preferências relatadas.

## Regras de segurança
- Permitir “não sei”, “não se aplica” e edição de respostas.
- Não excluir opções por uma única resposta.
- Não transformar falta de experiência em incapacidade.
- Não usar linguagem determinista (“você nasceu para”, “não serve para”).
- Oferecer explorar todas as carreiras.
- Guardar versão de questionário, matriz e algoritmo.
- Auditar mudanças e testar efeitos desiguais entre grupos quando houver dados e base legal para tal; não coletar atributos sensíveis apenas para medir.

## Onde usar regras e onde usar IA generativa
| Tarefa | Abordagem MVP |
|---|---|
| Cálculo e ordenação de afinidade | regras determinísticas e pesos versionados |
| Identificação de lacunas | comparação estruturada com competências do catálogo |
| Montagem do plano inicial | templates e regras ajustáveis |
| Explicação de termos e conceitos | IA generativa ancorada em base aprovada |
| Apoio a dúvidas de estudo | IA generativa com recuperação de conteúdo |
| Decisão de carreira | nunca delegar à IA |

## Redução de respostas inventadas
- Base de conhecimento editorial com fontes, responsável, data e versão.
- Recuperação de trechos relevantes antes da geração.
- Instruir o modelo a responder somente com suporte recuperado; quando faltar suporte, dizer que não sabe.
- Exibir referências internas/links de conteúdo utilizado.
- Restringir perguntas fora do escopo e oferecer encaminhamento.
- Testes adversariais, amostragem e revisão humana.
- Não enviar ao provedor de IA dados pessoais desnecessários; usar identificadores e contexto mínimo.
- Não permitir que o texto gerado altere diretamente registros de pontuação.

## Fora de escopo do mentor
Diagnóstico psicológico, aconselhamento clínico, aconselhamento jurídico/financeiro individual, seleção de candidatos, garantia de emprego, classificação de pessoas e decisões de alto impacto.

## Supervisão editorial
Um responsável de conteúdo aprova descrições, competências, trilhas e fontes. Registrar autor/revisor, data, versão, alterações e próxima revisão. Incidentes de conteúdo devem permitir despublicação rápida.
