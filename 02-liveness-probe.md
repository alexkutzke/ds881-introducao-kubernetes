# Cenário 2: Auto-recuperação Interna (Atuação do Liveness Probe)

Este experimento demonstra como o Kubernetes reage quando a aplicação dentro do contêiner trava ou apresenta um erro irreversível, mesmo que o processo do sistema operacional continue rodando.

## Pré-requisitos
* O arquivo `nginx-liveness.yaml` presente no diretório.
* Dois terminais abertos.

## Passo a Passo

### 1. Monitoramento Contínuo
No **Terminal 1**, inicie o monitoramento em tempo real:
```bash
kubectl get pods -w
```

### 2. Criação da Infraestrutura
No **Terminal 2**, aplique o manifesto declarativo:
```bash
kubectl apply -f nginx-liveness.yaml
```
*Aguarde o Pod ficar `Running`. Observe que a coluna `RESTARTS` está em `0`.*

### 3. Simulação de Travamento Interno
O nosso contêiner foi configurado para ser considerado "saudável" apenas enquanto o arquivo `/tmp/healthy` existir. Vamos apagá-lo intencionalmente para simular um travamento da aplicação.

No **Terminal 2**, acesse o shell do Pod e delete o arquivo (substitua pelo nome exato do seu Pod):
```bash
kubectl exec -it <nome-do-pod> -- rm /tmp/healthy
```

### 4. Análise do Resultado
Observe o **Terminal 1**. Após cerca de 10 a 15 segundos, o Kubernetes perceberá que o teste de *liveness* falhou consecutivamente.
* O Pod **não** será deletado (ele não sumirá da lista).
* Em vez disso, o Kubernetes reiniciará o contêiner internamente.
* A coluna `RESTARTS` mudará de `0` para `1`.

### 5. Diagnóstico do Evento
Para comprovar o que aconteceu, execute o comando de inspeção no **Terminal 2**:
```bash
kubectl describe pod <nome-do-pod>
```
*Vá até a seção `Events` no final da saída. Você verá o log informando que a verificação de saúde falhou (`Unhealthy`) e que o contêiner foi "morto" e reiniciado (`Killing`).*

---
**Limpeza do laboratório:**
```bash
kubectl delete -f nginx-liveness.yaml
```
