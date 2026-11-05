# Guia de Desenvolvimento — Serviço de IA

Este documento reúne instruções de desenvolvimento, arquitetura, testes e convenções do microserviço de IA do GameEducator.

Serviço de IA do GameEducator desenvolvido em Python 3.12 com FastAPI. Código, comentários e identificadores em português sem acentos.

- `app/main.py` rotas; `app/modelos.py` contrato JSON (camelCase via alias - mantenha igual aos records em
  `gameeducator-backend/.../ia/`); `app/recomendacao/` (RF03); `app/assistente/` (RF04, RAG).
- Testes: `.venv/bin/python -m pytest` (gate 90% em `pytest.ini`). Um teste: `.venv/bin/python -m pytest tests/test_assistente.py -k nome`.
- Mudou o contrato? Atualize os records do Core, `ClienteHttpIaTest` e o smoke do `Jenkinsfile` juntos.
- Stateless por decisao (ADR-B1-003): nao acessar o banco do Core.
