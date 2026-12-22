# Segurança, privacidade e LGPD

## Privacy by design
Privacidade incorporada desde requisitos, UX, arquitetura e operação. Definir finalidade e necessidade antes de coletar cada dado.

## Dados e minimização
- Coletar apenas informações necessárias à exploração profissional.
- Não solicitar dados sensíveis por padrão.
- Evitar CPF, endereço completo, contatos de terceiros e documentos se não houver necessidade demonstrada.
- Não enviar perfil identificável completo ao modelo de IA.
- Separar dados de conta, respostas, telemetria e conteúdo de conversa quando possível.

## Transparência e consentimento
Explicar: quais dados são tratados, por quê, por quanto tempo, com quem são compartilhados, quais recursos usam IA e como exercer direitos. Consentimentos devem ser específicos quando essa for a base legal adequada; consentimento não deve ser usado automaticamente como base para todo tratamento.

## Controles técnicos
- TLS em trânsito e criptografia em repouso conforme recursos da infraestrutura.
- Hash seguro de senhas se a autenticação não for delegada.
- MFA para administração.
- RBAC (controle de acesso por função) e princípio do menor privilégio.
- Proteção contra CSRF, XSS, SQL injection, abuso de API e força bruta.
- Gestão de segredos, rotação e revisão de permissões.
- Auditoria de ações administrativas.
- Limites de requisição e proteção contra abuso/custos de IA.
- Testes de segurança e dependências atualizadas.

## Retenção e direitos
Definir tabela de retenção por categoria. Permitir correção, acesso, portabilidade quando aplicável, oposição e eliminação conforme a LGPD e obrigações legais. A exclusão deve alcançar cópias operacionais e ser refletida em fornecedores conforme contratos e prazos técnicos documentados.

## Menores de idade
A presença de estudantes do ensino médio exige decisão explícita. Antes de abrir a menores, avaliar melhor interesse, base legal, transparência adequada à idade, participação de responsáveis quando exigida, minimização reforçada e revisão jurídica. Uma alternativa prudente é limitar o piloto inicial a maiores de 18 anos até que o fluxo para menores esteja validado.

## Dados sensíveis e inferências
Não coletar nem inferir saúde, religião, raça, opinião política, orientação sexual ou outros dados sensíveis para recomendar carreiras. Não usar respostas de perfil como diagnóstico psicológico.

## IA e terceiros
- Informar quando o usuário interage com IA.
- Avaliar contrato, localização, retenção, treinamento e subprocessadores do provedor.
- Enviar apenas contexto mínimo e, quando possível, pseudonimizado.
- Definir mecanismo para incidentes e exclusão junto ao fornecedor.
- Não usar conversas para treinar modelos sem base legal, transparência e escolha apropriadas.

## Governança
Nomear responsável por privacidade, manter inventário de dados, registro das operações, avaliação de riscos e plano de incidentes. Realizar validação jurídica especializada antes da operação; este documento não é parecer jurídico.
