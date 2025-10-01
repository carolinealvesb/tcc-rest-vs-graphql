# Changelog

Todas as mudanças nessa adição no git serão documentadas neste arquivo.

---

## [1.4.0] - 2025-09-13

### Added

- Evolução da API GraphQL com ajustes em `api/graphql/app.py` e `api/graphql/schema.py`.
- Refinamento de `api/common/models.py` para melhor suporte às consultas.

### Changed

- Atualizações em `anotacoes.mkd` para registro interno.

---

## [1.3.0] - 2025-09-13

### Added

- Reorganização da camada `common`:
  - Criados: `db_connection.py`, `models.py`, `queries.py`.
- Evolução em `api/rest/app.py` e `api/graphql/schema.py`.

### Removed

- Removidos os arquivos obsoletos: `db.py`, `queries.sql`.

---

## [1.2.0] - 2025-09-09

### Added

- Estrutura inicial das APIs:
  - REST → `api/rest/app.py`, `requirements.txt`.
  - GraphQL → `api/graphql/app.py`, `schema.py`, `requirements.txt`.
- Queries SQL em `api/common/sql/queries.sql`.
- Utilitário de conexão com banco em `api/common/db.py`.
- Dockerfiles: `docker/Dockerfile.rest` e `docker/Dockerfile.graphql`.
- Arquivo `.env` para variáveis sensíveis.
- Dados de exemplo em `/data` (CAR e IBAMA) e `.gitkeep`.

### Changed

- Estrutura do repositório atualizada para suportar a camada de APIs.

---

## [1.1.0] - 2025-09-09

### Added

- Disponibilização dos arquivos de logs no Git.
- Novos scripts para validação de desempenho das views:
  - `scripts/check_views.sh`
  - `docker/infra/check_views.sql`.

### Changed

- Renomeação de tabelas:
  - `car_propriedades_sp` → `car_properties_sp`.
  - `ibama_embargos_sp` → `ibama_embargoes_sp`.
- Inserção das tabelas no schema `api`.
- Melhorias na formatação do README.

### Removed

- Arquivo `anotacoes.mkd` removido do versionamento.

---

## [1.0.0] - 2025-08-25

### Added

- Configuração inicial de ambiente com Docker (PostGIS + GDAL + Importer).
- Criação do banco `tcc_database` com extensões e roles (`tcc_owner`, `tcc_rw`, `tcc_ro`).
- Criação do schema `api`.
- Importação de dados públicos base (CAR e IBAMA) com normalização.
- Criação de índices espaciais GIST.
- Automação com scripts `.sh` (`db_setup.sh`, `import_car.sh`, `import_ibama.sh`, `post_import.sh`).
- Configurações Git: `.env.sample`, `.gitignore`.
