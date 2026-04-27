# Cenário 3: Balanceamento de Carga com Services

Neste laboratório, provaremos que o Kubernetes distribui o tráfego de rede entre todas as réplicas de um Deployment utilizando um objeto do tipo `Service`.

## Pré-requisitos
* Ferramenta `kind` instalada.
* Os arquivos `kind-config.yaml` e `app-lb.yaml` presentes no diretório.

## Passo a Passo

### 1. Preparação da Infraestrutura de Rede
Para podermos acessar o cluster localmente pelo navegador, precisamos recriá-lo mapeando as portas através do arquivo de configuração do Kind.

No seu terminal, execute:
```bash
kind delete cluster
kind create cluster --config kind-config.yaml
```

### 2. Implantação da Aplicação
Aplique o manifesto que contém o Deployment (3 réplicas) e o Service (fixado na porta 30000):
```bash
kubectl apply -f app-lb.yaml
```
*Aguarde até que os 3 pods estejam com o status `Running` (`kubectl get pods`).*

### 3. Personalização das Réplicas (A Identidade)
Como todas as réplicas retornam a mesma página inicial padrão do Nginx, não saberíamos qual delas está respondendo. O comando abaixo injeta o nome único de cada Pod dentro do seu respectivo arquivo `index.html`:

```bash
for pod in $(kubectl get pods -l app=nginx-lb -o name); do
  kubectl exec $pod -- /bin/sh -c "hostname > /usr/share/nginx/html/index.html"
done
```

### 4. Teste de Balanceamento (Stress Test)
Agora, enviaremos 10 requisições seguidas para o Service através da ponte de rede que criamos (`localhost:8080`).

Execute no terminal:
```bash
for i in {1..10}; do curl -s http://localhost:8080; done
```

### 5. Análise do Resultado
A saída exibirá uma lista de nomes dos Pods. Você notará que o Service do Kubernetes interceptou as chamadas e distribuiu as conexões de forma alternada entre os três diferentes Workers em execução no cluster.

## 🧪 Experimentos Adicionais: Testando os Limites do Balanceamento

Para consolidar o aprendizado, vamos realizar testes avançados comparando duas abordagens diferentes: a observação visual de concorrência com o `podinfo` e a medição de tempo com a `api-pesada`.

### 1. Teste de Distribuição Visual (Podinfo)
Como a aplicação `podinfo` é altamente otimizada, ela processa requisições simultâneas em milissegundos. Para testar o balanceamento aqui, mediremos a **distribuição** do tráfego.

Certifique-se de que o deployment do Podinfo está rodando e dispare 30 requisições em lote:
```bash
for i in {1..30}; do curl -s http://localhost:8080 | grep '"hostname"'; done | sort | uniq -c
```
*Resultado esperado: Uma lista mostrando que o Service dividiu as 30 requisições entre os Pods disponíveis, embora a divisão possa não ser perfeitamente simétrica devido ao algoritmo estatístico padrão.*

### 2. O Gargalo do Service Padrão (API Pesada)
Agora, vamos testar uma aplicação de *single-thread* que retém a requisição por 2 segundos. Garanta que a `api-pesada` está rodando com 3 réplicas.

Meça o tempo de resposta disparando 6 requisições simultâneas:
```bash
time (for i in {1..6}; do curl -s http://localhost:8080 & done; wait)
```
*Análise: Você notará que o tempo total pode ser frustrante. O motor de rede padrão do Kubernetes (`iptables`) é probabilístico. Ele pode acabar mandando requisições novas para um Pod que já está bloqueado calculando a requisição anterior.*

### 3. O Balanceamento Perfeito: Round-Robin Nativo (IPVS)
Para resolver o problema acima e forçar uma distribuição perfeitamente sequencial sem instalar ferramentas de terceiros (como um Ingress), alteraremos o motor de rede do cluster para o **IPVS**.

**Passo A: Alteração da Arquitetura do Cluster**
Destrua o cluster atual e crie um novo utilizando o arquivo de configuração de baixo nível que ativa o IPVS:
```bash
kind delete cluster
kind create cluster --config kind-ipvs-config.yaml
```

**Passo B: Implantação e Novo Teste**
Reaplique o manifesto da aplicação pesada e aguarde os pods iniciarem:
```bash
kubectl apply -f api-pesada.yaml
```

Repita o teste de tempo:
```bash
time (for i in {1..6}; do curl -s http://localhost:8080 & done; wait)
```
*Análise: Agora o IPVS aplicará o Round Robin rigoroso (Pod 1, 2, 3, 1, 2, 3). O tempo de resposta para as 6 requisições cairá drasticamente de forma previsível (próximo a 4 segundos).*

**Passo C: Escalabilidade em Tempo Real**
Para provar matematicamente a eficiência do algoritmo, altere o número de réplicas e repita o teste de tempo com o comando `time` acima:

```bash
# Simulando o pior cenário (Tempo esperado: ~12 segundos)
kubectl scale deployment api-pesada --replicas=1

# Simulando o melhor cenário: 1 pod por requisição (Tempo esperado: ~2 segundos)
kubectl scale deployment api-pesada --replicas=6
```
