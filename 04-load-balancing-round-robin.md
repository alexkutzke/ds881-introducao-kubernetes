# Cenário 4: Ingress e Balanceamento de Carga (Round Robin)
Este experimento demonstra como um Ingress Controller (Camada 7) gerencia o tráfego de forma mais eficiente que um Service simples (Camada 4), utilizando uma aplicação Node.js propositalmente "lenta" para expor o paralelismo.

## Pré-requisitos
* Cluster Kind configurado com mapeamento para porta 80 e Ingress Controller instalado.
* Arquivo `api-ingress.yaml` presente no diretório.

## Passo a Passo

### 1. Preparação do Cluster
Se o seu cluster não possui o Ingress Controller, recrie-o com o arquivo de configuração adequado e instale o controlador oficial:
```bash
# Aplique a instalação do NGINX Ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

### 2. Implantação
Aplique o manifesto da aplicação pesada:
```bash
kubectl apply -f api-ingress.yaml
```

### 3. Teste de Referência
Para entender o impacto, reduza para apenas 1 réplica e meça o tempo de 6 requisições simultâneas:
```bash
kubectl scale deployment api-pesada --replicas=1
time (for i in {1..6}; do curl -s http://localhost:8080 & done; wait)
```
*Tempo esperado: ~12 segundos (Node.js processa um por um).*

### 4. Teste com Escala
Aumente para 3 réplicas e repita o teste:
```bash
kubectl scale deployment api-pesada --replicas=3
# Aguarde os pods ficarem prontos
time (for i in {1..6}; do curl -s http://localhost:8080 & done; wait)
```

### 5. Análise do Resultado
Com o algoritmo Round Robin do Ingress, cada um dos 3 Pods receberá aproximadamente 2 requisições. Como elas rodam em paralelo em contêineres separados, o tempo total cairá para aproximadamente **4 segundos**.

A saída do console mostrará os diferentes hostnames dos Pods, confirmando que o Ingress distribuiu a carga de forma equitativa.
