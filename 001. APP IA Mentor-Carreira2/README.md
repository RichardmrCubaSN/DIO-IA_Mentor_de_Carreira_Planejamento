# IA Mentor de Carreira

Assistente baseado em Inteligência Artificial projetado para ajudar iniciantes e profissionais em transição a descobrirem caminhos na área de tecnologia, identificarem seus interesses e montarem um plano objetivo de desenvolvimento de habilidades.

## Objetivo
Reduzir a paralisia de escolha em TI oferecendo recomendações fundamentadas, com critérios claros de aderência, lacunas de conhecimento e roteiro prático de 30/60/90 dias.

## Como executar o App localmente
Este repositório já inclui uma aplicação web pronta (**HTML + CSS + JavaScript puro**, sem necessidade de backend ou instalação de dependências).
1. Extraia o arquivo `ia-mentor-carreira.zip`.
2. Abra o arquivo `index.html` diretamente no navegador (ou utilize uma extensão como *Live Server*).
3. Preencha o diagnóstico rápido de perfil, afinidades e habilidades atuais.
4. Clique em **Gerar Recomendação** para ver as trilhas com maior aderência, análise de lacunas e o plano 30/60/90 dias.
5. Você também pode **exportar o resultado em JSON** (pronto para uso em LLMs ou integração com outros projetos).

## Estrutura do projeto
```text
ia-mentor-carreira/
├── index.html                  # Aplicação web interativa (App pronto)
├── README.md                   # Documentação principal
├── docs/
│   ├── catalogo-trilhas.json   # Fonte de verdade das trilhas suportadas
│   └── prompt-sistema.md       # System prompt calibrado para LLMs
├── schemas/
│   ├── entrada-usuario.json    # Esquema JSON do diagnóstico do usuário
│   └── saida-mentor.json       # Esquema JSON padronizado da recomendação
└── examples/
    └── exemplo-sessao.json     # Exemplo completo de entrada e saída
```

## Trilhas suportadas (MVP)
- Desenvolvimento Backend
- Desenvolvimento Frontend
- Análise / Engenharia de Dados
- Qualidade de Software (QA)
- Infraestrutura / DevOps
- Produto / Gestão de Projetos em TI

## Integração planejada
- Conexão futura com o **IA Entrevistador** para gerar simulações de entrevistas técnicas alinhadas à trilha escolhida.
