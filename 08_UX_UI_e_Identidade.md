# UX/UI e identidade visual

## Direção visual
- **Base:** azul-marinho para confiança e profundidade.
- **Destaques:** azul e ciano para ações, progresso e elementos interativos.
- **Contraste:** branco e tons neutros para leitura.
- Cartões com cantos arredondados, espaçamento consistente e ícones coerentes.
- Evitar excesso de gradientes, brilho ou elementos que prejudiquem legibilidade.
- Tipografia sem serifa, tamanhos responsivos e foco visível.

## Mapa do site
```mermaid
flowchart TD
 A[Site público] --> B[Cadastro / Login]
 B --> C[Consentimento]
 C --> D[Perfil]
 D --> E[Questionário]
 E --> F[Resultado]
 F --> G[Carreiras]
 F --> H[Mapa de competências]
 H --> I[Plano de desenvolvimento]
 I --> J[Painel de progresso]
 J --> K[Mentor IA]
 L[Administração] --> M[Catálogo e competências]
 L --> N[Conteúdos e parâmetros]
```

## Telas
1. **Início:** proposta, como funciona, limites e chamada para ação.
2. **Cadastro/login:** campos mínimos, recuperação e erros claros.
3. **Privacidade/consentimento:** finalidades separadas e escolhas compreensíveis.
4. **Perfil:** objetivo, experiência, conhecimentos, disponibilidade e preferências.
5. **Questionário:** progresso, salvar, voltar, “não sei” e explicação contextual.
6. **Resultado:** três cartões com razões, afinidade qualitativa, lacunas e ressalva.
7. **Detalhe da carreira:** tarefas, competências, ferramentas, projeto inicial e trilha.
8. **Mapa de competências:** declaradas, em desenvolvimento e não informadas.
9. **Plano:** etapas, estimativa de esforço editável, metas e projetos.
10. **Painel:** progresso, próximas ações e revisão.
11. **Mentor IA:** conversa, fontes, aviso de limites e feedback.
12. **Administração:** catálogo, competências, conteúdo, versão e auditoria.

## Estados de interface
- **Vazio:** explicar o que falta e oferecer ação clara, sem culpabilizar.
- **Carregamento:** indicador acessível, texto de status e prevenção de duplo envio.
- **Erro:** explicar o problema, preservar dados e permitir tentar novamente.
- **Sucesso:** confirmar ação e informar próximo passo.
- **Sem conexão:** manter respostas locais temporárias quando seguro e informar sincronização.
- **Sem base para IA:** dizer que não há conteúdo aprovado suficiente e sugerir explorar catálogo.

## Acessibilidade e conteúdo
- Navegação completa por teclado.
- Labels explícitos, mensagens associadas aos campos e foco gerenciado.
- Contraste conforme WCAG 2.2 AA como meta.
- Não depender apenas de cor para comunicar estado.
- Linguagem direta, frases curtas, glossário de termos técnicos.
- Evitar cronômetros e pressão desnecessária.
- Testar com pessoas com diferentes níveis de letramento digital e necessidades de acessibilidade.

## Referências visuais
O prompt identifica dois conceitos visuais por nome de arquivo, mas os arquivos não foram recebidos como anexos acessíveis nesta sessão. Assim que forem enviados, devem ser guardados em `referencias_visuais/` e avaliados como inspiração, não como telas finais nem evidência de usabilidade.
