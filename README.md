# Health Bridge

Aplicativo Android para centralizar dados de saúde e bem-estar provenientes de diferentes dispositivos e plataformas, oferecendo uma visão unificada das métricas do usuário.

## Objetivo

Integrar fontes como **Huawei Health**, **Health Connect** e uma **balança inteligente RelaxFit**, reunindo informações de atividade física, composição corporal e outros indicadores em um único lugar. O projeto também prevê recursos próprios para registro de alimentação e hidratação.

## Princípios do projeto

- **Privacidade:** tratar dados de saúde como informações sensíveis, solicitando apenas as permissões necessárias.
- **Local-first:** priorizar o armazenamento e o acesso local aos dados, sem exigir uma conta ou backend próprio para as funções essenciais.
- **Interoperabilidade:** manter integrações isoladas por fonte, evitando acoplamento entre o domínio do aplicativo e SDKs de terceiros.
- **Sincronização confiável:** executar sincronizações incrementais, tratar falhas e evitar registros duplicados.
- **Rastreabilidade:** identificar a origem e o momento de atualização de cada informação.

## Fontes e funcionalidades previstas

- Huawei Health / Huawei Health Kit — dados disponibilizados pelas APIs e permissões oficialmente suportadas.
- Android Health Connect — leitura e, quando aplicável, gravação de tipos de dados autorizados.
- Balança RelaxFit — investigação e implementação da comunicação Bluetooth Low Energy (BLE), conforme protocolo efetivamente disponível.
- Registro local de alimentação e hidratação.
- Histórico e visualização consolidada dos indicadores.
- Sincronização em segundo plano.

> **Nota sobre validação:** a existência de um SDK, API ou protocolo documentado não significa que a integração esteja validada no aplicativo. Cada fonte deverá ter sua compatibilidade, permissões, limites e comportamento testados em dispositivos reais antes de ser considerada concluída.

## Diretrizes de arquitetura

O domínio do aplicativo deve permanecer independente dos provedores externos. Cada integração deve atuar como um adaptador, convertendo os dados de origem para modelos internos comuns. A sincronização deve preservar identificadores de origem, timestamps e proveniência, além de aplicar regras explícitas de deduplicação.

## Etapas iniciais

1. Definir arquitetura, modelos internos e estratégia de persistência.
2. Implementar a base Android e a camada de armazenamento.
3. Integrar Health Connect.
4. Investigar e integrar Huawei Health Kit.
5. Investigar o protocolo BLE da balança RelaxFit.
6. Implementar registros de alimentação e hidratação.
7. Construir histórico consolidado e sincronização em segundo plano.
8. Validar privacidade, recuperação de falhas e deduplicação.

## Status

Projeto em fase inicial de estruturação. As integrações ainda precisam ser verificadas tecnicamente; nenhuma delas deve ser tratada como concluída apenas por estar listada neste documento.
