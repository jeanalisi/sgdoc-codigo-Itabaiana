# Plano de Modernização do SGDOC para Itabaiana-PB

Este documento define uma atualização completa e progressiva do SGDOC, preservando a essência funcional (protocolo, tramitação, gestão documental, controle de prazos, histórico e auditoria), mas elevando segurança, usabilidade, governança e sustentabilidade técnica.

## 1. Princípios

1. Preservar regras de negócio e histórico documental.
2. Evoluir com baixo risco (fases, homologação e rollback).
3. Aderir à LGPD e necessidades do Município de Itabaiana-PB.
4. Garantir operação em Plesk + PostgreSQL com observabilidade.

## 2. Fases de atualização

### Fase 0 — Estabilização (curto prazo)
- Corrigir incompatibilidades críticas com PHP moderno.
- Padronizar conexão de banco em PDO.
- Endurecer segurança de sessão, cookies, headers e uploads.
- Configurar trilha de auditoria técnica e funcional.

### Fase 1 — Segurança e conformidade
- Revisão de autenticação e perfis de acesso por secretaria.
- Políticas de senha e ciclo de bloqueio/desbloqueio.
- Mapeamento LGPD (base legal, minimização, retenção, descarte).
- Logging de ações sensíveis (consulta, exportação, impressão, exclusão).

### Fase 2 — Funcional municipal
- Estruturar unidades conforme organograma de Itabaiana-PB.
- Parametrizar tipos documentais municipais.
- Definir fluxos por secretaria (RH, Finanças, Compras, Saúde, Educação, Jurídico).
- SLA por classe de processo e alertas de atraso.

### Fase 3 — UX e produtividade
- Dashboard por perfil (atendente, gestor, protocolo, administrador).
- Busca unificada com filtros salvos.
- Fluxos guiados para abertura e tramitação.
- Simplificação de telas legadas com padronização de componentes.

### Fase 4 — Qualidade contínua
- Pipeline CI com lint + testes de fumaça.
- Estratégia de releases versionadas e changelog.
- Indicadores de operação (tempo médio, gargalos, backlog por unidade).

## 3. Backlog técnico prioritário

1. Eliminar pontos de quebra em PHP moderno.
2. Remover uso de APIs descontinuadas e legado inseguro.
3. Uniformizar tratamento de erro e notificação.
4. Revisar SQLs com foco em performance (índices, paginação, filtros).
5. Criar suíte mínima de testes de regressão.

## 4. Entregáveis

- Guia de implantação Plesk + PostgreSQL para produção.
- Matriz de perfis/acessos por secretaria.
- Catálogo de fluxos municipais prioritários.
- Plano de treinamento por perfil de usuário.
- Plano de continuidade (backup, restauração e rollback).

## 5. Critérios de sucesso

- Redução do tempo médio de tramitação.
- Aumento de SLA cumprido por unidade.
- Redução de retrabalho e de erros de protocolo.
- Aumento de satisfação dos usuários internos.
- Evidências de aderência LGPD e auditoria.
