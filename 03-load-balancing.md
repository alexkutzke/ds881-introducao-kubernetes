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

## Outros testes

Faça testes com os deployments `podinfo-lb.yaml` e `api-blocking`.
