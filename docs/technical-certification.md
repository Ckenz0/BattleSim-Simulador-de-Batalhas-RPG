# Certificação técnica da implementação

Registro das verificações da arquitetura e dos comportamentos do BattleSim, realizadas em novembro e dezembro de 2026 no Docker Desktop, com Compose e Kubernetes. Os resultados se aplicam às configurações e execuções documentadas; não representam certificação externa, alta disponibilidade ou previsão de desempenho em produção.

Os relatórios distinguem configuração estática, observação em execução e evidência histórica. Uma conferência de arquivo não constitui nova execução do experimento. O estado atual deve ser consultado com `scripts/Prepare-Presentation.ps1`.

## Requisitos do Projeto Integrador

As seções abaixo correspondem ao PDF *Projeto – Serviços de Nuvem*. Cada linha indica o que observar durante a apresentação e onde conferir o resultado registrado.

| Seção | O que demonstrar | Evidência disponível |
| --- | --- | --- |
| 0.1–0.2 · Entrada e rede | Em `docker compose ps`, apenas NGINX tem mapeamento de porta do host (`->`). A API recebe `POST /api/battles` por esse endereço e responde 202. | [Portas e log do NGINX em 02/12](evidence/compose-trace-2026-12-02.json) e [redes da composição](../compose.yml). |
| 0.1–0.2 · Comunicação A/B | Siga o `request_id` do NGINX até `battle_accepted` e `battle_published` da API. O worker registra `battle_processing` com esse ID. Use o `battle_id` para localizar `battle_finished` e o evento terminal recebido pela API. | [Logs e percurso da mesma batalha](evidence/compose-trace-2026-12-02.json). No [fluxo implementado](architecture.md), A e B só trocam tarefas e eventos pelo broker. |
| 0.2 · Consumidor interrompido | Pare apenas B, solicite um duelo e observe `battles.requests.v1`. Em 02/12, havia **1 mensagem pronta e 0 consumidores**. Ao iniciar B, a fila voltou a 0 com 1 consumidor e o mesmo duelo terminou. | [Três observações em `queue_samples` e resultado em `trace`](evidence/compose-trace-2026-12-02.json). [Passos para repetir](demo.md). |
| 0.3 · Kubernetes e persistência | Siga o Ingress até o frontend e a API. Mostre Deployments A/B, Services internos e o StatefulSet do RabbitMQ com PVC. O broker de instância única depende do nó e de seu volume. | [Recursos e decisões de migração](../k8s/README.md) e [observações no cluster](kubernetes-validation.md). |
| 0.3 · Reposição | Com vários workers, remova um Pod. Compare o UID removido com o do substituto e confira as réplicas prontas. Na falha sob carga, 20 batalhas tiveram nova tentativa e os 100 IDs originais terminaram. | [Pod removido, substituto e resultados individuais](evidence/requirements-results.json), campos `failure.victim`, `failure.replacements` e `failure.completed_rows`. |
| 0.4 · Escala manual | Fixe 1, 3 e 5 workers e compare a distribuição do mesmo volume de trabalho. As medianas para 100 batalhas foram 84,67 s, 28,69 s e 18,56 s neste ambiente. | [Nove rodadas, condições e limites](requirements-results.md). |
| 0.4 · Elasticidade por CPU | Gere carga, retire-a e acompanhe o HPA sem alterar réplicas durante a coleta. As 32 amostras de 13/11 mostram **1 → 3 → 5 → 4 → 3 → 2 → 1**. O worker voltou ao mínimo aos 470 s. | [CPU, horários e réplicas observadas](evidence/hpa-evidence-2026-11-13.json), [carga e resultado de 637 batalhas](delivery-validation.md). |
| 0.5 · Entrega em grupo | Parta de um clone, acompanhe uma batalha e explique quem aceita, publica, executa e persiste. Use `git log --format=full` para consultar autoria, coautorias e evolução. | [Primeira execução](another-computer.md), [roteiro de demonstração em grupo](presentation-script.md) e [esquemas das mensagens](../contracts/schemas/). |

![Dois gráficos das mesmas 32 amostras. A CPU supera a meta antes do aumento até cinco workers. Após a queda da CPU, o HPA reduz as réplicas em degraus até uma aos 470 segundos.](evidence/hpa-2026-11-13.png)

A linha tracejada registra o número de réplicas desejadas em cada amostra. Os pontos azuis mostram quantas réplicas existiam naquele instante. Aos 152 s, o trabalho pendente já havia escoado. A janela de estabilização e a política de redução ajudam a explicar por que os cinco workers ainda aparecem por vários minutos. [Amostras originais](evidence/hpa-evidence-2026-11-13.json) e [política do HPA](../k8s/base/worker-hpa.yaml).

### Como o material de apoio se aplica ao BattleSim

O *Material de apoio – Processamento assíncrono* usa pedidos, estoque, Node.js, PostgreSQL e Minikube como exemplo. O enunciado permite escolher o domínio e exige a arquitetura das seções 0.1 a 0.5. Aqui o pedido é uma batalha, a API FastAPI registra sua aceitação no SQLite e só os workers executam o combate.

- **Disponibilidade do broker.** A criação grava batalha e outbox na mesma transação. A API tenta publicar até receber confirmação do RabbitMQ. Um ACK do worker só ocorre após a publicação do evento terminal.
- **Duplicação.** A persistência aceita um único resultado por `battle_id` mesmo com reentrega. A API de duelos livres não implementa a `Idempotency-Key` do exemplo de pedidos. Repetir um POST pode criar uma segunda batalha.
- **Filas e falhas.** A topologia declara filas duráveis, mensagens persistentes e descarte de mensagens inválidas em `battles.dead.v1`. Ela usa o tipo padrão do broker e não configura o conjunto quorum + limite de entregas do exemplo. Falhas transitórias de transporte podem provocar novas tentativas.
- **Estado e escala.** Só a API grava no SQLite. O projeto conserva uma réplica da API e do broker. O HPA atua no worker usando CPU. A profundidade da fila é observada na Sala de Controle. Escalar pela profundidade da fila é uma atividade avançada do enunciado.

### Verificação em clone limpo de 02/12/2026

A revisão `3509358` foi clonada em outra pasta no mesmo computador Windows. A instalação usou Docker Desktop com Engine 29.9.2, Compose 5.6.1, duas imagens construídas com cache local, senha própria, porta 64308 e volumes novos. A suíte de integração revisada também foi executada nesse clone, com descoberta automática da porta do NGINX.

| Verificação | Resultado |
| --- | --- |
| `docker compose up --build -d --wait --wait-timeout 180` | Quatro serviços iniciados. O endpoint de prontidão confirmou banco e broker. O [registro de uma batalha](evidence/compose-trace-2026-12-02.json) preserva a aceitação enquanto o worker estava parado e a conclusão após a retomada. |
| `uv sync --locked`, `uv run pytest -q` e `uv run pytest -m integration -v` | 177 testes na suíte padrão e oito na integração com containers aprovados. Houve um aviso de depreciação em Starlette/httpx. |
| `node --test tests/*.test.mjs` e `node tests/browser.mjs` | 41 testes JavaScript aprovados e 20 verificações no navegador, incluindo as cinco fases da aventura e a persistência após recarregar. |
| Kubernetes | Cinco perfis renderizados. O servidor aceitou o dry-run do perfil HPA. No cluster já instalado, Ingress respondeu com banco e broker disponíveis, os dois PVCs estavam vinculados e a API de métricas retornou CPU/memória do worker. Os ensaios de reposição, escala manual e ciclo completo do HPA são os de novembro, indicados acima. |

## Arquitetura e isolamento

| Propriedade técnica | Verificação e evidência |
| --- | --- |
| Quatro componentes no Compose | NGINX, Serviço A, Serviço B e RabbitMQ em [compose.yml](../compose.yml), com Dockerfiles separados para API e worker. |
| Entrada externa exclusiva pelo NGINX | Somente NGINX publica porta no host. API, worker e broker usam a rede interna; exporter RabbitMQ não possui porta publicada. |
| Comunicação assíncrona entre API e worker | Tarefas em `battles.requests.v1` e eventos em `battles.events.v1`; não há chamada HTTP direta entre A/B no processamento da batalha. [Arquitetura](architecture.md) e [contratos](../contracts/battle_contracts/models.py). |
| Aceitação transacional | API persiste a batalha e sua intenção de publicação na outbox na mesma transação SQLite. [Persistência](../service-a/api/database.py). |
| Durabilidade e confirmações | Filas duráveis, mensagens persistentes, publicação obrigatória e publisher confirms. O worker confirma a tarefa após publicar o resultado; a API confirma o evento após persistir. [Broker](../contracts/battle_contracts/broker.py). |
| Deduplicação e resultado idempotente | Reentregas não criam um segundo resultado aceito nem duplicam recompensas da aventura. Testes de banco, eventos, worker e trace cobrem esses comportamentos. |
| Correlação e percurso persistido | `request_id`, `battle_id`, `worker_id`, tentativas e observações disponíveis nos logs e no [Percurso](control-room.md). Registros anteriores ao trace mantêm cobertura explicitamente parcial. |
| Credenciais fora dos arquivos versionados | `.env` ignorado; exemplo com placeholder e geração de Secret por [New-Secret.ps1](../k8s/New-Secret.ps1). Não há Secret com valores reais nos manifests. |

## Implantação, recuperação e escala

| Propriedade técnica | Resultado observado |
| --- | --- |
| Consumidor interrompido e retomada | Oito testes reais de integração Compose aprovados em 13/11, incluindo consumidor parado, recuperação do broker, persistência e escala de workers. [Registro da execução](delivery-validation.md). |
| Kubernetes declarativo | Deployments de API/worker/frontend, Services internos, Ingress NGINX e RabbitMQ StatefulSet com PVC. Os cinco perfis Kustomize passaram nos guardrails estáticos. [Configuração](../k8s/README.md). |
| Persistência local | PVCs `api-data` e `data-rabbitmq-0` Bound, preservados durante as atualizações e verificações. A API permanece em uma réplica com estratégia Recreate e SQLite. |
| Reposição automática de Pod | Substituição com UID novo documentada na [validação Kubernetes](kubernetes-validation.md). O ensaio de falha sob carga registrou 100 resultados únicos, zero falhas e 20 reexecuções após remoção de worker. [Resultados](requirements-results.md). |
| Escala manual controlada | Três medições por cenário de 1, 3 e 5 workers. Medianas de 84,67 s, 28,69 s e 18,56 s por lote de cem batalhas, com a mesma configuração entre cenários. [Método e limites](requirements-results.md). |
| HPA por CPU | `autoscaling/v2`, alvo de 60% do request de 250m, mínimo 1 e máximo 5; carga real PBKDF2 no worker. [Manifesto](../k8s/base/worker-hpa.yaml). |
| Aumento e redução automáticos | Execução de 13/11 observou 1 → 3 → 5 → 4 → 3 → 2 → 1, com 637 batalhas concluídas, zero falhas e backlog final zero. [32 amostras brutas](evidence/hpa-evidence-2026-11-13.json). |
| Integridade das evidências HPA | 31 amostras originais e 32 amostras da revalidação preservadas com hashes SHA-256; Git mantém os bytes originais. [Origem e hashes](evidence/README.md). |
| Telemetria com acesso restrito | Exporter interno e ServiceAccount de observação com permissões de leitura no namespace. Ausência de métricas é indicada como indisponibilidade, sem criar valores zero. [Fontes e RBAC](control-room.md). |
| Histórico visual de elasticidade | Coleta limitada, lacunas explícitas, gráficos e downloads JSON/CSV verificados no navegador em Compose e Kubernetes, com viewports de 1440 e 390 px. [Registro](evidence/presentation-validation-2026-11-13.json). |

## Verificação consolidada de 13/11/2026

| Verificação | Resultado |
| --- | --- |
| `uv run pytest -q` | 177 testes aprovados; oito de integração não selecionados nessa rodada. Um aviso de depreciação Starlette/httpx. |
| `node --test tests/*.test.mjs` | 41 testes aprovados. |
| `& ./k8s/Test-Manifests.ps1` | Cinco perfis aprovados; inclui rede, PVC, HPA, imagens, concorrência, RBAC, NGINX e sintaxe PowerShell. Não substitui validação pelo servidor nem ensaio de execução. |
| `docker compose config --quiet` | Configuração aceita. |
| Preparação e prontidão | 12 verificações reais aprovadas nos modos de consulta e `-Start`. [Snapshot](evidence/readiness-validation-2026-11-13.json). |

Os resultados de integração, recuperação, desempenho e HPA pertencem às execuções datadas indicadas. A rodada final de testes unitários/estáticos não repetiu esses experimentos. As instruções reproduzíveis estão no [roteiro de execução](delivery-validation.md), no [ensaio de recuperação/escala](requirements-experiments.md) e no [guia da coleta](elasticity-presentation.md).

## Limites técnicos

- API com uma réplica e SQLite local; não escalar a API usando arquivos de banco independentes.
- RabbitMQ com uma instância e cluster local de um nó. Persistência e reposição de Pod não comprovam tolerância à perda do nó.
- Medições de desempenho locais, com recursos e concorrência documentados; ganho não universal nem necessariamente linear.
- O perfil de cem batalhas usa HPA fixo 5/5 e vinte slots por worker. O ensaio HPA 1–5 usa um slot por worker; os tempos desses perfis não são diretamente comparáveis.
- Contagem de concluídas é global, fontes de métricas possuem horários distintos e os gráficos não provam causalidade do HPA isoladamente. Consulte limites e condições do controlador para atribuir as mudanças observadas.
