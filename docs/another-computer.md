# Continuar em outro computador

## Obter o código

```bash
git clone https://github.com/Ckenz0/BattleSim-Simulador-de-Batalhas-RPG.git
cd BattleSim-Simulador-de-Batalhas-RPG
```

## Executar com Docker Compose

Na raiz do clone, execute `docker info` e `docker compose version`. O primeiro deve mostrar a seção **Server**. Use o Docker Desktop em modo de containers Linux ou o Docker Engine com o plugin Compose.

1. Copie `.env.example` para `.env` uma vez. Use `Copy-Item .env.example .env` no PowerShell ou `cp .env.example .env` no Linux/macOS.
2. Abra `.env` em um editor. Substitua o valor de `RABBITMQ_PASSWORD` por uma senha própria, usando letras, números, hífen ou sublinhado. Se a porta 8080 já estiver em uso, altere `APP_PORT` para uma porta livre.
3. Execute na mesma pasta:

```bash
docker compose up --build -d --wait --wait-timeout 180
docker compose ps
```

Abra **http://127.0.0.1:8080/api/health/ready** e confira `status=ok`, `database=true` e `broker_connected=true`. Em **http://127.0.0.1:8080**, crie dois personagens, inicie um duelo na **Arena** e abra **Histórico → Percurso**. Os eventos de aceitação, publicação, processamento e conclusão confirmam que uma batalha atravessou os quatro componentes. Se alterou `APP_PORT`, use essa porta em ambos os endereços.

| Sintoma | Como prosseguir |
| --- | --- |
| Docker informa que não encontrou o daemon | Abra o Docker Desktop ou inicie o Docker Engine. Aguarde `docker info` mostrar a versão do servidor. |
| Compose pede `RABBITMQ_PASSWORD` | Verifique se a cópia está na mesma pasta de `compose.yml`, com nome `.env` (inclusive no Windows). Salve a senha e valide com `docker compose config --quiet`. |
| A porta já está ocupada | Mude `APP_PORT` em `.env`, repita o comando de inicialização e abra a nova porta. |
| O tempo de espera expirou | Consulte `docker compose ps -a` e `docker compose logs --tail=30 rabbitmq service-a service-b nginx`. Em uma instalação existente, o broker continua usando a senha com que seu volume foi inicializado. Recupere essa configuração antes de tentar de novo. |

Para encerrar, use `docker compose down`. O próximo `docker compose up -d --wait` reutiliza os volumes. O frontend é montado diretamente de `frontend/`, portanto alterações nesses arquivos aparecem após recarregar a página.

Credenciais e volumes Docker não são transferidos pelo Git. A nova máquina começa com outra base de personagens, batalhas e aventuras. Os registros JSON em `docs/evidence/` são evidências históricas dos experimentos, não um backup do banco da aplicação.

## Desenvolvimento e testes

Para os testes locais, instale Python 3.11+, uv e Node.js 22 ou superior. As dependências Python são resolvidas pelo `uv.lock`:

```powershell
uv sync --locked
uv run pytest -q
node --test tests/*.test.mjs
```

Os testes de preparação usam PowerShell e são desmarcados quando ele não está disponível. Testes de integração Docker são selecionados explicitamente com `uv run pytest -m integration -v`; eles interrompem componentes e criam registros reais. Use um projeto Compose dedicado. A suíte consulta a porta publicada pelo NGINX do projeto. Para um Docker em outro host, defina `BATTLESIM_URL` com a URL desse mesmo ambiente.

## Kubernetes local

Para reproduzir o ambiente de apresentação no Windows, siga [k8s/local-setup.md](../k8s/local-setup.md) para criar o cluster Docker Desktop, construir as três imagens, instalar os addons e gerar um Secret novo. Selecione o perfil HPA conforme o [roteiro de validação](delivery-validation.md#selecionar-o-perfil-de-elasticidade).

Em outro sistema, o [guia para clusters Kubernetes](../k8s/README.md) descreve como disponibilizar as três imagens aos nós e configurar a StorageClass, o NGINX Ingress Controller e o Metrics Server. Os scripts `.ps1` de geração do Secret e de carga podem ser executados com PowerShell (`pwsh`). Se usar o overlay `docker-desktop-hpa` com o controller do guia local, abra o Ingress em Linux/macOS mantendo este comando em um terminal:

```bash
kubectl --context docker-desktop -n nginx-ingress port-forward service/nginx-ingress 8081:80 --address=127.0.0.1
```

Abra **http://localhost:8081** para corresponder ao host do Ingress. Encerre o encaminhamento com Ctrl+C. No Windows, depois da primeira implantação, o script de preparação abre esse acesso e verifica os componentes:

```powershell
& ./scripts/Prepare-Presentation.ps1 -Start
```

Esse comando verifica os dois ambientes e abre o acesso local ao Ingress, mas não cria um cluster nem troca o perfil HPA. A Sala de Controle do Kubernetes fica em **http://localhost:8081/#control**. Consulte a [certificação técnica](technical-certification.md), o [guia da coleta](elasticity-presentation.md) e o [roteiro de demonstração](presentation-script.md).
