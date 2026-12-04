# ConectaFood — TP5 (Projeto de Bloco)

Plataforma de dados e APIs para organizações sociais, com **FastAPI**, **Streamlit**, coleta **Selenium**, **análise de sentimento** local (Hugging Face) e **agente ESG na Groq** que recomenda organizações a partir de `projetos_sociais.csv`.

O agente usa `openai/gpt-oss-120b`. Se a Groq responder que esse modelo não existe (HTTP 404), o serviço chama `models.list()` e refaz a recomendação com o primeiro modelo de texto ativo da conta. Nesta entrega, `qwen/qwen3.8-27b` já cumpriu esse papel.

## Pré-requisitos

- Python 3.9+
- Google Chrome (para o script Selenium)

## Instalação

Na **raiz** deste repositório:

```bash
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Na primeira execução da API, o modelo NLP é baixado para o cache local do Hugging Face (~670 MB).

### Configuração das variáveis de ambiente (`.env`)

O agente ESG precisa da chave da API da Groq definida em um arquivo `.env` na **raiz do projeto**. Por segurança, o arquivo `.env` **não é versionado** no repositório (está listado no `.gitignore`).

1. Crie o arquivo `.env` na raiz a partir do modelo `.env.example`:

```bash
cp .env.example .env
# Windows (PowerShell): Copy-Item .env.example .env
```

2. Abra o arquivo `.env` criado e substitua o placeholder pela sua chave real da Groq:

```env
GROQ_API_KEY=sua_chave_aqui
```

> A variável opcional `GROQ_MODEL` também pode ser configurada no `.env` caso queira sobrescrever o modelo padrão (`openai/gpt-oss-120b`).

## Executar a aplicação

Use **dois terminais**, sempre com o ambiente virtual ativado e a **raiz do projeto** como diretório atual.

### Terminal 1 — API FastAPI

Na raiz do projeto (com o `venv` ativo):

```bash
uvicorn --app-dir 04_Deployment api:app --reload
```

É o equivalente funcional de `uvicorn 04_Deployment.api:app --reload`: o nome da pasta começa com `04`, o que impede importar o módulo exatamente nesse formato no Python.

Documentação: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

### Terminal 2 — App Streamlit

```bash
streamlit run 04_Deployment/app.py
```

## Coleta de dados (Selenium)

Enriquece o CSV usado pela API (`02_Data_Ingestion_Understanding/projetos_sociais.csv`):

```bash
cd 02_Data_Ingestion_Understanding
python coleta_selenium.py
```

## Evidências do Dashboard

Capturas de tela das duas abas principais do dashboard Streamlit em execução:

### Aba de Dados (gráficos interativos em Plotly e indicador de ODS)

![Aba de Dados com gráficos em Plotly e indicador de ODS](docs/dashboard_dados.png)

### Aba do Agente ESG (recomendação gerada a partir do catálogo)

![Aba do Agente ESG exibindo recomendação gerada](docs/dashboard_agente.png)

## Estrutura principal

| Pasta / Arquivo | Conteúdo |
|-----------------|----------|
| `01_Business_Understanding/` | Project Charter |
| `02_Data_Ingestion_Understanding/` | CSV, Selenium, Data Summary Report |
| `03_Modeling/` | Justificativa do modelo NLP (TP4) |
| `04_Deployment/` | `api.py`, `app.py`, serviço NLP e agente ESG |
| `docs/` | Evidências visuais (capturas de tela do dashboard) |
| `.env.example` | Modelo de variáveis de ambiente para criar o `.env` local |

## Rotas úteis

- `GET /ongs` — lista ONGs do CSV
- `POST /ongs` — inclui ONG no CSV
- `POST /processar_texto` — sentimento 1–5 estrelas (modelo local)
- `POST /agente_recomendacao` — agente ESG: recomenda organizações para o interesse informado