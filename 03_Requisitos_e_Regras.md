# Requisitos funcionais, não funcionais e regras de negócio

## Requisitos funcionais

| ID | Requisito | Prioridade | Critério de aceite resumido |
|---|---|---|---|
| RF01 | Página inicial e explicação do serviço | Essencial | Explica propósito, limites, privacidade e CTA |
| RF02 | Cadastro, autenticação e recuperação | Essencial | Fluxos seguros, mensagens claras e validação |
| RF03 | Consentimento e preferências | Essencial | Registra versão, finalidade, data e escolha |
| RF04 | Perfil profissional básico | Essencial | Usuário cria, edita e revisa dados declarados |
| RF05 | Questionário de exploração | Essencial | Salva progresso e permite revisar respostas |
| RF06 | Três recomendações explicadas | Essencial | Exibe fatores, afinidade estimada e ressalvas |
| RF07 | Mapa de competências | Essencial | Separa declaradas, relevantes e lacunas |
| RF08 | Plano inicial de desenvolvimento | Essencial | Gera etapas, metas e projetos ajustáveis |
| RF09 | Painel de progresso | Essencial | Registra estado e conclusão de metas |
| RF10 | Mentor IA limitado | Essencial | Responde dentro do escopo e referencia conteúdo |
| RF11 | Administração básica | Essencial | Perfis autorizados gerenciam catálogo e conteúdo |
| RF12 | Exportar relatório | Próxima versão | Usuário baixa resumo acessível |
| RF13 | Integração com cursos | Próxima versão | Links e status integrados após análise |
| RF14 | Comunidade/mentoria humana | Fora do MVP | Exige moderação, segurança e operação própria |

## Regras de negócio
- O usuário pode explorar carreiras sem aceitar uma recomendação como decisão final.
- A recomendação deve apresentar três alternativas quando houver dados suficientes; se não houver, solicitar complementação ou informar baixa confiança.
- A pontuação é indicativa, não probabilidade de sucesso nem medida de capacidade.
- O usuário pode corrigir respostas e recalcular recomendações.
- Competência não declarada significa “não informada”, não “ausente”.
- O catálogo e algoritmo possuem versão registrada.
- O plano deve ser editável e respeitar disponibilidade e objetivo informados.
- Conteúdo do mentor deve vir de fontes aprovadas e indicar quando não houver base suficiente.
- Nenhuma recomendação deve usar atributos sensíveis ou proxies deliberados desses atributos.

## Requisitos não funcionais
- **Acessibilidade:** buscar conformidade WCAG 2.2 AA, com testes manuais e automatizados.
- **Responsividade:** suportar telas pequenas, médias e grandes.
- **Segurança:** autenticação robusta, autorização por função, proteção contra vulnerabilidades web comuns.
- **Privacidade:** coletar o mínimo necessário e permitir exercício de direitos.
- **Desempenho:** definir orçamento de desempenho após protótipo e medir em dispositivos/rede representativos.
- **Confiabilidade:** backups, monitoramento e plano de recuperação testado.
- **Manutenibilidade:** módulos claros, documentação, testes e versionamento.
- **Observabilidade:** logs sem conteúdo sensível desnecessário e métricas operacionais.

## Critérios globais de aceite
- Fluxos essenciais concluídos sem bloqueios críticos.
- Não existem vulnerabilidades críticas/altas sem mitigação aprovada.
- Testes de teclado, leitor de tela e contraste realizados.
- Explicações das recomendações compreendidas por participantes do piloto.
- Exclusão, exportação e correção de dados verificadas.
- Conteúdo e respostas do mentor revisados em cenários de teste.
