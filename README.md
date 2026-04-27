# Introdução ao Kubernetes (K8s) ☸️

Este material foi projetado para demonstrar, na prática, como o Kubernetes resolve problemas reais de infraestrutura, saindo da teoria e focando na abordagem declarativa e na resiliência de aplicações.

## 🎯 Objetivo de Aprendizado
Ao final destes laboratórios, você será capaz de compreender e visualizar:
1. O funcionamento do estado declarativo e a atuação dos **ReplicaSets**.
2. A importância das sondas de integridade (**Liveness Probes**) para evitar que aplicações travadas consumam recursos indefinidamente.
3. Como o tráfego de rede é distribuído dinamicamente entre múltiplos contêineres através de **Services**.

---

## ⚙️ Pré-requisitos do Ambiente

Para executar os experimentos na sua máquina local, você precisará das seguintes ferramentas instaladas:

1. **Docker:** O motor de contêineres que servirá de base. ([Guia de Instalação](https://docs.docker.com/get-docker/))
2. **kubectl:** A ferramenta de linha de comando oficial para interagir com clusters Kubernetes. ([Guia de Instalação](https://kubernetes.io/docs/tasks/tools/))
3. **Kind (Kubernetes in Docker):** Uma ferramenta leve para rodar clusters Kubernetes locais utilizando contêineres Docker como "Nós" (Workers e Control Plane). ([Guia de Instalação](https://kind.sigs.k8s.io/docs/user/quick-start/))

---

## 📂 Estrutura do Repositório

O repositório está dividido em 3 cenários práticos. Cada cenário possui um guia passo a passo em Markdown (`.md`) e, quando necessário, os manifestos declarativos em YAML (`.yaml`).

* **Cenário 1: Auto-recuperação Externa**
  * 📄 `01-replicaset-falha.md` - Instruções para testar o *Self-healing* simulando a queda de um servidor ou deleção acidental de um Pod.

* **Cenário 2: Auto-recuperação Interna**
  * 📄 `02-liveness-probe.md` - Guia de execução.
  * ⚙️ `nginx-liveness.yaml` - Manifesto contendo a infraestrutura e as regras de *health check*.

* **Cenário 3: Balanceamento de Carga (Load Balancing)**
  * 📄 `03-load-balancing.md` - Guia de execução e teste de stress.
  * ⚙️ `kind-config.yaml` - Arquivo de configuração do Kind para criar a ponte de rede local.
  * ⚙️ `app-lb.yaml` - Manifesto contendo os Pods e o Service de rede.

---

## 🚀 Como Começar

1. Clone este repositório para a sua máquina local:

```bash
git clone <URL_DO_SEU_REPOSITORIO>
cd <NOME_DA_PASTA>
```

2. Garanta que o Docker está em execução no seu sistema.
3. Abra as instruções do primeiro cenário (`01-replicaset-falha.md`) e siga o passo a passo sugerido.
4. Sempre mantenha dois terminais abertos durante os laboratórios. Um para executar os comandos e outro rodando `kubectl get pods -w` para observar as mudanças no cluster em tempo real.
