# Jornadas e fluxos

## Jornada principal
1. Visitante conhece a proposta e os limites do produto.
2. Cria conta ou inicia demonstração sem dados pessoais, se essa opção for aprovada.
3. Lê aviso de privacidade e registra escolhas.
4. Preenche perfil básico: objetivo, experiência, conhecimentos e disponibilidade.
5. Responde questionário de interesses e preferências.
6. Revisa respostas antes de calcular.
7. Recebe três caminhos, com razões, fatores ausentes e alternativas.
8. Abre uma carreira e consulta atividades, competências e projeto inicial.
9. Escolhe uma trilha provisória e ajusta o ritmo.
10. Registra progresso e revisa metas.
11. Atualiza perfil e solicita nova recomendação.

## Fluxo textual — recomendação
```mermaid
flowchart TD
 A[Perfil e respostas] --> B[Validar completude]
 B --> C{Dados suficientes?}
 C -- Não --> D[Solicitar complemento ou explicar limite]
 C -- Sim --> E[Aplicar regras e pesos versionados]
 E --> F[Ordenar carreiras compatíveis]
 F --> G[Selecionar até três alternativas]
 G --> H[Gerar justificativas baseadas nos fatores]
 H --> I[Exibir ressalvas e permitir exploração]
 I --> J[Usuário escolhe uma trilha provisória]
```

## Jornada por segmento
- **Estudante:** explorar atividades → conhecer funções → comparar com disciplinas/projetos → conversar com orientador/educador quando disponível.
- **Transição:** registrar experiências transferíveis → identificar funções adjacentes → montar plano gradual → revisar restrições de tempo e orçamento.
- **Iniciante:** compreender fundamentos → executar projeto pequeno → registrar evidências de aprendizagem → avançar para projeto mais completo.
- **Profissional de TI:** mapear experiência atual → comparar especializações → identificar lacunas → definir plano de aprofundamento.

## Pontos de atenção
- Não forçar o usuário a responder perguntas que não entende.
- Explicar por que cada dado é solicitado.
- Permitir “não sei” e “prefiro não responder” quando aplicável.
- Não tratar abandono do questionário como falha pessoal.
- Evitar linguagem de aprovação/reprovação.
