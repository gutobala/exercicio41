# Exercício 4.1 — API REST de uma aplicação de TODO list (POST/GET/PUT)

**Aluno:** Gustavo Salvador Ferraz Ferreira
**Disciplina:** IDP-TD 2026
**Framework usado:** FastAPI + Uvicorn

---

## O que esta API faz

API REST que serve de **backend de uma aplicação de TODO list** — gerencia
**tarefas** (`{id, titulo, concluida}`), com armazenamento em memória, rodando em
`http://localhost:8000`. Implementa POST (criar), GET (ler) e
PUT (atualizar), seguindo o contrato do [tutorial_4.1.md](tutorial_4.1.md#3-contrato-da-api-obrigatório--o-autograder-depende-disto).

## Estrutura

- [app/main.py](app/main.py) — implementação da API
- [requirements.txt](requirements.txt) — dependências (`fastapi`, `uvicorn`)
- [`.autograde-exercise`](.autograde-exercise) — marcador do autograder (conteúdo: `4.1`)

## Como rodar

```bash
pip install -r requirements.txt 
ou 
python -m pip install -r requirements.txt 
uvicorn app.main:app --port 8000
```

## Como validar

Com a API rodando (recém-reiniciada, store vazio), em outro terminal dentro do repo:

```bash
autograde validar 4.1
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | liveness — `{"status":"ok"}` |
| POST | `/tarefas` | cria tarefa a partir de `{"titulo": "..."}` |
| GET | `/tarefas/{id}` | lê uma tarefa (404 se não existe) |
| GET | `/tarefas` | lista todas |
| PUT | `/tarefas/{id}` | atualiza `titulo` e `concluida` |

## Decisões de implementação

Usei FastAPI por ser um framework simples e direto para criar APIs REST em
Python, com validação automática dos dados de entrada usando modelos Pydantic.
O armazenamento foi modelado em memória com um dicionário (`_tarefas`), usando
o `id` inteiro como chave e outro dicionário com `id`, `titulo` e `concluida`
como valor. O próximo identificador é controlado pela variável `_proximo_id`.

Quando uma rota recebe um `id` inexistente, a API lança `HTTPException` com
status `404`, retornando uma resposta clara para indicar que a tarefa não foi
encontrada. Como o store é em memória, os dados são perdidos sempre que o
processo da API é reiniciado. 
