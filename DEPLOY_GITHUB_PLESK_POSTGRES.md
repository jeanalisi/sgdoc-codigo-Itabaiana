# Deploy SGDOC: código no GitHub e banco no servidor próprio

Este guia implementa exatamente o cenário desejado:

- **Código-fonte versionado no GitHub**
- **Aplicação publicada no Plesk**
- **Banco PostgreSQL hospedado no seu servidor** (fora do GitHub)

## 1) Arquitetura recomendada

- Repositório GitHub: `sgdoc-codigo-Itabaiana`
- Servidor web (Plesk): `cac.itabaiana.pb.gov.br`
- Servidor de banco: PostgreSQL 10.23 no seu ambiente
- Conexão app -> banco por rede privada/VPN ou IP liberado por firewall

> O banco **não** fica no GitHub. No GitHub fica apenas o código e versionamento.

## 2) Fluxo operacional (dia a dia)

1. Desenvolver e versionar no GitHub (branch + PR).
2. Homologar no Plesk (ambiente de teste).
3. Publicar em produção no Plesk via pull/tag.
4. Banco permanece no servidor próprio, com backup e controle local.

## 3) Publicação no Plesk usando GitHub

### 3.1 Preparar o repositório

- Definir branch de produção (ex.: `main`).
- Proteger branch (`require PR`, revisão, status checks).
- Criar tags de release (`vYYYY.MM.DD-n`).

### 3.2 Conectar Git no Plesk

No Plesk:

- **Domains** -> `cac.itabaiana.pb.gov.br` -> **Git**
- Adicionar URL do repositório GitHub (HTTPS ou SSH)
- Branch: `main`
- Deployment path: diretório da aplicação (ex.: `httpdocs/sgdoc`)
- Habilitar auto-deploy (opcional) ou deploy manual por release

## 4) Configuração para banco no seu servidor

No arquivo `cfg/configuration.ini`, ajustar no bloco de produção `[prd]`:

- `database.default.host` = IP/FQDN do seu servidor PostgreSQL
- `database.default.database` = nome da base
- `database.default.user` = usuário dedicado do SGDOC
- `database.default.password` = senha forte
- `database.default.driver` = `pgsql`
- `database.default.schema` = schema (ex.: `SGDOC`)
- `config.url` = `https://cac.itabaiana.pb.gov.br`
- `config.basepath` e `config.appfiles` conforme caminho real no Plesk

## 5) Segurança mínima obrigatória

1. **Nunca** subir senha real no GitHub.
2. Restringir acesso ao PostgreSQL por IP do servidor Plesk.
3. Exigir TLS/SSL na conexão do banco (quando disponível).
4. Usuário de banco sem privilégios administrativos globais.
5. Backups diários do banco com teste de restauração.

## 6) Estratégia de banco de dados

- Versionar scripts SQL no repositório (sem dados sensíveis).
- Manter rotina de migração por versão.
- Em produção:
  1. backup
  2. aplicar script
  3. validar
  4. liberar deploy

## 7) Rotina de backup e recuperação

- Backup full diário + retenção (ex.: 15/30 dias)
- Backup lógico antes de cada release
- Teste mensal de restore em homologação

## 8) Checklist de Go-Live

- DNS apontando para `cac.itabaiana.pb.gov.br`
- SSL ativo
- `APPLICATION_ENV=prd`
- Conectividade do Plesk ao PostgreSQL validada
- Permissões de escrita em `documento_virtual` e `cache`
- Login, protocolo, tramitação e upload testados
- Backup do banco validado

## 9) Modelo de governança

- Código: GitHub (PR, revisão, histórico)
- Infra web: Plesk
- Dados: servidor PostgreSQL municipal
- Mudanças: janela controlada + rollback

Com isso, você mantém o que pediu: **sistema no GitHub** e **banco exclusivamente no seu servidor**.
