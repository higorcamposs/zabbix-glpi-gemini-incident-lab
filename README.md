# Do alerta no Zabbix ao chamado no GLPI

Este laboratório de IA aplicada a operações de TI compara dois chamados gerados a partir do mesmo tipo de alerta. Um fluxo registra os dados técnicos. O outro usa o Gemini para propor uma análise que a equipe de suporte pode validar.

**Zabbix 7 → webhook → API Python → Gemini → GLPI**

## O que observar na demonstração

Exemplo ilustrativo para uma utilização de CPU de 95% nos dois hosts de teste.

| Fluxo tradicional | Fluxo com Gemini |
|---|---|
| `srv-linux-traditional` · `cpu.util=95` | `srv-linux-ai` · `cpu.util=95` |
| O chamado registra host, indicador e valor. | O chamado inclui um resumo, hipóteses de impacto e verificações para N1 e N2. |
| O analista decide o que verificar primeiro. | O analista valida a sugestão, por exemplo, conferir quais processos consomem mais CPU. |

A utilização alta, sozinha, não identifica o processo responsável. O modo `mock` simula a análise e deve ser identificado separadamente nas comparações.

[Avalie os dois fluxos em dez cenários](docs/avaliacao-de-incidentes.md).\n\n## 🚀 Primeiro uso — Passo a passo completo

Para uma experiência real, siga esta ordem:

1. **Clonar e Configurar**:
   ```bash
   git clone https://github.com/higorcamposs/zabbix-glpi-gemini-incident-lab.git
   cd zabbix-glpi-gemini-incident-lab
   cp .env.example .env
   ```

2. **Preencher Credenciais**:
   Edite o `.env` e preencha obrigatoriamente:
   - `GEMINI_API_KEY`: Obtenha em Google AI Studio.
   - Garanta que `AI_PROVIDER=gemini` e `GEMINI_MODEL=gemini-2.5-flash-lite`.
   - Garanta que `AUTO_TRIGGER_DEMO_ALERTS=false` (recomendado para a primeira subida).

3. **Subir o Lab**:
   ```bash
   docker compose up -d --build
   ```

4. **GLPI configurado e funcional**:
   - O laboratório utiliza bootstrap automático. O usuário de integração (`zabbix-integration`) e a API já estarão configurados. 
   - O uso de `GLPI_USER_TOKEN` é uma alternativa opcional para configurações personalizadas.

5. **Validar e Reiniciar**:
   Aguarde os logs de `glpi-bootstrap` e `zabbix-bootstrap` terminarem.
   `curl -s http://localhost:8000/health | jq .`

6. **Disparar Alertas Manuais**:
   ```bash
   ./examples/send_cpu_high_traditional.sh
   ./examples/send_cpu_high_ai.sh
   ```

7. **Comparar**: Abra o GLPI e veja a diferença entre o ticket técnico puro e o ticket com análise do Gemini.

---

## 🤖 Demo automática após configuração

Se o seu ambiente já estiver configurado e funcional (API Gemini e GLPI), você pode ativar alertas automáticos na subida:
`AUTO_TRIGGER_DEMO_ALERTS=true` no seu `.env`.

---

## 1. O que é este projeto

Repositório único para palestras e workshops que demonstra:

| Cenário | Host | Fluxo | Resultado no GLPI |
|---------|------|-------|-------------------|
| Automação tradicional | `srv-linux-traditional` | Zabbix → API → GLPI | Chamado técnico simples |
| Operação inteligente | `srv-linux-ai` | Zabbix → API → **Gemini** → GLPI | Chamado com análise operacional |

Os hosts são simulados com itens Zabbix trapper. O laboratório dispensa um servidor Linux externo.

## 2. Arquitetura

```mermaid
flowchart LR
    Zabbix[Zabbix 7]
    API[gemini-incident-api]
    Gemini[Gemini API]
    GLPI[GLPI]
    Zabbix -->|webhook plain| API
    Zabbix -->|webhook gemini| API
    API -->|fluxo tradicional| GLPI
    API -->|fluxo inteligente| Gemini
    Gemini --> API
    API --> GLPI
```

Detalhes em [docs/architecture.md](docs/architecture.md).

## 3. Fluxo tradicional vs fluxo com Gemini

| Etapa | Tradicional | Com Gemini |
|-------|-------------|------------|
| Trigger Zabbix | Sim | Sim |
| Webhook | `POST /webhook/zabbix/plain` | `POST /webhook/zabbix/gemini` |
| IA | Não | Gemini interpreta alerta |
| Título GLPI | `[Zabbix] ...` | `[AI/Zabbix] ...` |
| Conteúdo | Dados técnicos do alerta | Dados + resumo, impacto, causa, passos N1/N2 |
| Governança | Automação simples | Aviso: validar antes de agir em produção |

## 4. Pré-requisitos

- Docker e Docker Compose v2
- ~4 GB RAM livres
- Conta Google (para chave Gemini no AI Studio)
- Portas locais: `8080` (Zabbix), `8081` (GLPI), `8000` (API)

## 5. Como obter uma GEMINI_API_KEY gratuita

1. Acesse [Google AI Studio](https://aistudio.google.com/apikey)
2. Faca login com sua conta Google
3. Clique em **Create API key**
4. Copie a chave e cole em `GEMINI_API_KEY` no `.env`
5. Mantenha `GEMINI_MODEL=gemini-2.5-flash-lite`

Guia detalhado: [docs/gemini-api-setup.md](docs/gemini-api-setup.md)

**Aviso Free Tier:** Os limites e condicoes do Free Tier podem mudar. Este projeto nao se responsabiliza por custos caso o usuario altere modelo, habilite billing ou rode uso em alto volume.

## 6. Como configurar .env

```bash
cp .env.example .env
```

Configure as variáveis abaixo no `.env` local. Use valores exclusivos para o webhook e para cada senha. Mantenha as credenciais dos serviços e do bootstrap sincronizadas.

```env
WEBHOOK_SHARED_SECRET=
AI_PROVIDER=gemini
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash-lite
GLPI_API_USERNAME=zabbix-integration
GLPI_API_PASSWORD=
ZABBIX_DB_PASSWORD=
ZABBIX_DB_ROOT_PASSWORD=
GLPI_DB_PASSWORD=
GLPI_DB_ROOT_PASSWORD=
```

## 7. Como subir o lab

```bash
docker compose up -d
docker compose ps
```

Ordem de inicializacao:

1. Bancos e servicos Zabbix / GLPI
2. `gemini-incident-api`
3. `zabbix-bootstrap` (hosts, template, webhooks, actions)
4. `glpi-bootstrap` (instalacao/configuracao automatica do GLPI + categoria)
5. `demo-trigger` (se `AUTO_TRIGGER_DEMO_ALERTS=true`)

Reexecutar bootstrap Zabbix:

```bash
docker compose run --rm zabbix-bootstrap
```

Desativar alertas automaticos na subida:

```env
AUTO_TRIGGER_DEMO_ALERTS=false
```

## 8. Como acessar o Zabbix

| Item | Valor |
|------|-------|
| URL | http://localhost:8080 |
| Usuario | valor de `ZABBIX_USER` no `.env` |
| Senha | valor de `ZABBIX_PASSWORD` no `.env` |

Objetos criados pelo bootstrap:

- Hosts `srv-linux-traditional` e `srv-linux-ai`
- Template `Template Lab Fake Linux Trapper`
- Itens trapper: `cpu.util`, `memory.util`, `disk.util`, `service.status`
- Media Types: `GLPI Traditional Webhook`, `GLPI Gemini Enriched Webhook`

## 9. Como acessar o GLPI

| Item | Valor |
|------|-------|
| URL | http://localhost:8081 |

No fluxo padrao deste repositorio, o GLPI ja sobe instalado e com API habilitada pelo bootstrap.

Consulte `GLPI_API_USERNAME` e `GLPI_API_PASSWORD` no `.env` local para identificar a conta de integração.

Se quiser reexecutar o bootstrap do GLPI manualmente:

```bash
docker compose run --rm glpi-bootstrap
```

## 10. Como disparar alertas

Scripts em `examples/` (enviam valores trapper via `zabbix-sender` no container):

| Cenário | Tradicional | Com Gemini |
|---------|-------------|------------|
| CPU alta | `send_cpu_high_traditional.sh` | `send_cpu_high_ai.sh` |
| Memória alta | `send_memory_high_traditional.sh` | `send_memory_high_ai.sh` |
| Disco cheio | `send_disk_full_traditional.sh` | `send_disk_full_ai.sh` |
| Serviço indisponível | `send_service_down_traditional.sh` | `send_service_down_ai.sh` |

Valores de alerta: `cpu.util=95`, `memory.util=95`, `disk.util=95`, `service.status=0`

## 11. Como comparar os tickets

Abra dois chamados no GLPI:

| Aspecto | Tradicional | Gemini |
|---------|-------------|--------|
| Título | `[Zabbix] High - ...` | `[AI/Zabbix] High - ...` |
| Conteúdo | Host, trigger, item, valor, link Zabbix | + resumo executivo, impacto, causa, passos N1/N2 |
| Triagem N1 | Interpretação manual | Rascunho estruturado para validar |
| IA | Nenhuma | Gemini (ou aviso se JSON falhar) |

## 12. Como fazer recovery

```bash
./examples/recover_traditional.sh
./examples/recover_ai.sh
```

Valores de recovery:

```text
cpu.util=20
memory.util=35
disk.util=40
service.status=1
```

## 13. Como usar modo mock (opcional)

Apenas se **nao** tiver chave Gemini:

```env
AI_PROVIDER=mock
GEMINI_API_KEY=
```

```bash
docker compose restart gemini-incident-api
```

A API registra aviso nos logs de que o fluxo enriquecido nao usa Gemini real.

## 14. Troubleshooting

| Sintoma | Causa comum | Acao |
|---------|-------------|------|
| `/health` com `gemini_configured=false` | `GEMINI_API_KEY` vazia | Preencher chave ou usar `AI_PROVIDER=mock` |
| Fluxo Gemini retorna 503 | `AI_PROVIDER=gemini` sem chave | Ver secao 5 |
| `glpi_configured=false` | Credenciais GLPI ausentes (`GLPI_USER_TOKEN` ou `GLPI_API_USERNAME/GLPI_API_PASSWORD`) | Conferir `.env` |
| Hosts do lab ausentes | Bootstrap falhou | `docker compose logs zabbix-bootstrap` |
| Script de alerta falha | `zabbix-sender` parado | `docker compose up -d` |
| Ticket nao aparece | GLPI API / bootstrap | `docker compose logs glpi-bootstrap gemini-incident-api` |
| Dois tickets na subida | `AUTO_TRIGGER_DEMO_ALERTS=true` | Definir `false` no `.env` |

## 15. Segurança e governança

- Nunca versione `.env` com credenciais reais (ja esta no `.gitignore`)
- `GEMINI_API_KEY` e credenciais/tokens GLPI nunca sao logados
- Webhook protegido por `WEBHOOK_SHARED_SECRET` (header `X-Webhook-Token`)
- Chamados enriquecidos incluem: *"Analise gerada por IA para apoio operacional. Validar antes de executar acoes em produção."*
- IA apoia triagem; decisoes operacionais exigem validacao humana

## 16. Roteiro de demonstracao para palestra

Roteiro passo a passo para o apresentador: [docs/demo-script.md](docs/demo-script.md)

## 17. Testes e Qualidade

Para validar a lógica de integração e segurança:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r app/requirements.txt -r requirements-dev.txt
pytest app/tests -v
```

## Licença
Este projeto é disponibilizado sob a licença MIT para fins educacionais, estudos e demonstrações.

---

## API Python

| Metodo | Endpoint | Uso |
|--------|----------|-----|
| `GET` | `/health` | Status e configuracao |
| `POST` | `/webhook/zabbix/plain` | Chamado simples |
| `POST` | `/webhook/zabbix/gemini` | Chamado com Gemini |
| `POST` | `/demo/send-sample/plain?name=` | Demo sem Zabbix (fluxo plain) |
| `POST` | `/demo/send-sample/gemini?name=` | Demo sem Zabbix (fluxo Gemini) |

Teste direto:

```bash
set -a
source .env
set +a

curl -s http://localhost:8000/health | jq .

curl -X POST "http://localhost:8000/demo/send-sample/plain?name=cpu_high" \
  -H "X-Webhook-Token: ${WEBHOOK_SHARED_SECRET:?Defina a variável no terminal}"
```

## Estrutura do repositório

```text
.
├── app/                    # FastAPI + Gemini + GLPI client
│   ├── main.py
│   ├── config.py
│   ├── models.py
│   ├── services/
│   ├── prompts/
│   └── utils/
├── docs/
├── examples/               # Scripts e payloads JSON
├── scripts/
│   ├── bootstrap_zabbix.py
│   ├── bootstrap_glpi.sh
│   └── auto_trigger_demo.py
├── docker-compose.yml
└── .env.example
```

## Documentação adicional

- [docs/gemini-api-setup.md](docs/gemini-api-setup.md) — Chave Gemini
- [docs/glpi-api-setup.md](docs/glpi-api-setup.md) — Configuracao manual avancada do GLPI (opcional)
- [docs/zabbix-webhook-setup.md](docs/zabbix-webhook-setup.md) — Webhooks Zabbix
- [docs/architecture.md](docs/architecture.md) — Arquitetura
- [docs/demo-script.md](docs/demo-script.md) — Roteiro da palestra
- [docs/docker-venv-setup.md](docs/docker-venv-setup.md) — Setup portavel com Docker + venv
