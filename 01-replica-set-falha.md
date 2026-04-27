# Cenário 1: Auto-recuperação de Pods (Atuação do ReplicaSet)

Este experimento demonstra a capacidade do Kubernetes de manter o estado desejado da infraestrutura. O objeto `ReplicaSet` (gerenciado pelo `Deployment`) garante que o número exato de Pods solicitados esteja sempre em execução.

## Pré-requisitos
* Um cluster Kubernetes em execução (Kind ou Minikube).
* Dois terminais abertos.

## Passo a Passo

### 1. Monitoramento Contínuo
No **Terminal 1**, execute o comando abaixo para monitorar o status dos Pods em tempo real. Deixe esta janela visível.
```bash
kubectl get pods -w
```

### 2. Criação do Deployment
No **Terminal 2**, crie um Deployment solicitando 3 réplicas do servidor web Nginx:
```bash
kubectl create deployment nginx-falha --image=nginx --replicas=3
```
*Aguarde até que os 3 Pods apareçam com o status `Running` no Terminal 1.*

### 3. Simulação de Falha (Deleção de Nó/Pod)
Ainda no **Terminal 2**, liste os pods, copie o nome de um deles e force a sua deleção:
```bash
kubectl get pods
kubectl delete pod <nome-do-pod-copiado>
```

### 4. Análise do Resultado
Observe o **Terminal 1**. Você verá a seguinte sequência ocorrer em milissegundos:
1. O Pod que você deletou muda para o status `Terminating`.
2. Imediatamente, o Control Plane detecta a ausência e provisiona um novo Pod (`Pending` -> `ContainerCreating`).
3. O novo Pod assume o status `Running`, restaurando a contagem de 3 réplicas exigida pelo Deployment.

---
**Limpeza do laboratório:**
```bash
kubectl delete deployment nginx-falha
```
