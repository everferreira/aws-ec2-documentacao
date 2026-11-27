# ☁️ AWS EC2 — Gerenciamento de Instâncias

![DIO](https://img.shields.io/badge/DIO-Curso%20AWS%20Documentation-blue)
![AWS](https://img.shields.io/badge/AWS-EC2-orange)
![License](https://img.shields.io/badge/licença-MIT-green)

> **Curso:** AWS Documentation — Digital Innovation One  
> **Objetivo:** Consolidar conhecimentos em gerenciamento de instâncias EC2 na AWS por meio de documentação técnica estruturada.

---

## Índice

- [O que é EC2?](#o-que-é-ec2)
- [Tipos de Instância](#tipos-de-instância)
- [Criando uma Instância EC2](#criando-uma-instância-ec2)
- [Par de Chaves (Key Pair)](#par-de-chaves-key-pair)
- [Grupos de Segurança (Security Groups)](#grupos-de-segurança-security-groups)
- [Armazenamento (Storage)](#armazenamento-storage)
- [Conectando via SSH](#conectando-via-ssh)
- [Ciclo de Vida da Instância](#ciclo-de-vida-da-instância)
- [Snapshots e Backups](#snapshots-e-backups)
- [EC2 Instance Connect](#ec2-instance-connect)
- [Custos e Precificação](#custos-e-precificação)
- [Boas Práticas](#boas-práticas)
- [Glossário](#glossário)
- [Autora](#autora)

---

## O que é EC2?

**Amazon Elastic Compute Cloud (EC2)** é o serviço de computação em nuvem da AWS que disponibiliza máquinas virtuais sob demanda. Com ele é possível:

- Criar servidores Linux ou Windows em segundos
- Escalar verticalmente (aumentar recursos) ou horizontalmente (adicionar instâncias)
- Pagar apenas pelo tempo de uso (modelo pay-per-second)
- Integrar com outros serviços AWS (S3, RDS, Lambda, etc.)

Cada instância EC2 é uma máquina virtual completa sobre o **hipervisor Xen (tradicional)** ou **KVM (para as gerações mais recentes — M1/M2 Graviton)**. O sistema operacional roda sobre esse hipervisor, que gerencia o particionamento dos recursos físicos.

---

## Tipos de Instância

A AWS organiza as instâncias em **famílias**, cada uma otimizada para um perfil de carga de trabalho:

| Família | Caso de Uso | Exemplos |
|---------|-------------|----------|
| **General Purpose** | Equilíbrio entre CPU, memória e rede | `t3`, `t4g`, `m5`, `m6i` |
| **Compute Optimized** | Processamento intenso, batch, HPC | `c6i`, `c7g`, `hpc-a` |
| **Memory Optimized** | Bancos em memória, caches, grandes datasets | `r6i`, `r7g`, `u-6tb1`, `x2iedn` |
| **Storage Optimized** | E/S intensa em disco, data warehousing | `i3`, `i4i`, `d3`, `h1` |
| **GPU (Aceleração)** | Machine Learning, renderização, jogos | `p4`, `p5`, `g6` |

### Gerações

- **1ª/2ª geração:** modelanos `t2`, `m3`, `c3` — legado, não recomendados para projetos novos
- **3ª geração:** `t3`, `m5`, `c6i` — Intel Xeon Cascade/Ice Lake, suporte a AVX
- **4ª geração:** `t4g`, `m6i`, `c7g` — AMD EPYC / Graviton (ARM), melhor custo-benefício
- **5ª geração:** `m7i`, `r7g` — Intel Xeon Emerald / Graviton4, eficiência máxima

> 💡 **Dica:** Para projetos novos, prefira a 4ª geração (`t4g` para uso geral, `c7g` para CPU). São ~20% mais baratas que a geração anterior para a mesma performance.

---

## Criando uma Instância EC2

### Pré-requisitos

1. Conta AWS ativa (recomendado: criar um **usuário IAM** com permissões restritas ao EC2)
2. Chave de acesso configurada (SSH key pair ou Windows PuTTY)
3. Budget definido (AWS Budget Alert ativado)

### Passo a passo

#### 1. Acessar o Console AWS

Vá para [console.aws.amazon.com](https://console.aws.amazon.com) → **Services** → **EC2** → **Instances** → **Launch Instance**.

#### 2. Escolher o nome

Atribua um nome significativo à instância (tag `Name`). Use um padrão como:

```
<projeto>-<ambiente>-<função>-<número>
producao-api-web-01
dev-worker-batch-01
```

#### 3. Selecionar a imagem (AMI — Amazon Machine Image)

Uma AMI é um template do sistema operacional + software pré-instalado. Opções comuns:

| AMI | SO | Uso Típico |
|-----|----|------------|
| `amzn2-ami-kernel-*` | Amazon Linux 2023 | Produção AWS (kernel otimizado) |
| `ubuntu/images/*-22.04*` | Ubuntu 22.04 LTS | Desenvolvimento / APIs |
| `ubuntu/images/*-24.04*` | Ubuntu 24.04 LTS | Projetos novos (suporte até 2029) |
| `RHEL-9*` | Red Hat Enterprise Linux 9 | Corporativo com suporte |
| `Windows_Server-2022*` | Windows Server 2022 | Aplicações legadas .NET |

#### 4. Escolher o tipo de instância

Use o [tabelão de tipos](#tipos-de-instância) acima. Para iniciar:

| Finalidade | Sugestão | Custo Aprox. (US$/mês*) |
|------------|----------|--------------------------|
| Servidor web pequeno | `t4g.small` | ~8–10 |
| API de médio porte | `t4g.medium` | ~15–18 |
| Worker batch | `c7g.medium` | ~20–25 |
| ML pequeno | `g6.xlarge` | ~200–250 |

\* uso contínuo 24/7 em nuvem — valores aproximados para a região us-east-1.

#### 5. Configurar o par de chaves

> ⚠️ **Importante:** Sem um par de chaves, você **não consegue** acessar a instância via SSH. Guarde a chave privada (`.pem`) em local seguro.

Veja seção [Par de Chaves](#par-de-chaves-key-pair).

#### 6. Configurar a rede

- **Rede padrão:** a Amazon cria uma VPC default com sub-redes /20 em cada região
- **Atribuir IP público:** marque "Auto-assign public IP" para acesso externo
- **Grupo de segurança:** defina as portas de entrada (veja [Security Groups](#grupos-de-segurança-security-groups))

#### 7. Armazenamento

Configure o volume root (disco da instância). Veja [Storage](#armazenamento-storage).

#### 8. Revisar e Launch

Revise o resumo, vá em **Launch Instance** e baixe a chave `.pem`.

---

## Par de Chaves (Key Pair)

O par de chaves é o **método padrão de autenticação** para acesso SSH a instâncias EC2 Linux.

### Criando um Key Pair

**Pelo console AWS:**

EC2 → **Network & Security** → **Key Pairs** → **Create Key Pair** → escolha **ED25519** (mais seguro que RSA 2048) → download automático do `.pem`.

**Pelo CLI:**

```bash
aws ec2 create-key-pair --key-name minha-chave --key-type ed25519 --query 'KeyMaterial' --output text > minha-chave.pem
chmod 400 minha-chave.pem
```

### Protegendo a chave

```bash
chmod 400 minha-chave.pem  # remove permissões de grupo/outros
mv minha-chave.pem ~/.ssh/  # mantém na pasta padrão SSH
```

Se perder a chave, perde o acesso à instância — **não há recovery**. Crie uma segunda instância com uma nova chave, pare a antiga e anexe o disco.

---

## Grupos de Segurança (Security Groups)

Security Groups atuam como **firewall stateful** da instância. Todo tráfego é bloqueado por padrão; você libera portas explicitamente.

### Regras básicas

| Porta | Protocolo | Finalidade |
|-------|-----------|------------|
| 22 | TCP | SSH (acesso administrador) |
| 80 | TCP | HTTP (web) |
| 443 | TCP | HTTPS (web segura) |
| 3306 | TCP | MySQL (apenas de IPs internos) |
| 5432 | TCP | PostgreSQL (apenas de IPs internos) |

### Exemplo de configuração

```yaml
Inbound:
  - Porta 22 / TCP / Fonte: 192.168.1.0/24 (VPN corporativa)
  - Porta 80 / TCP / Fonte: 0.0.0.0/0 (público)
  - Porta 443 / TCP / Fonte: 0.0.0.0/0 (público)
Outbound:
  - Toda saída liberada (padrão)
```

> ⚠️ **Nunca** libere porta 22 para `0.0.0.0/0` em produção. Use VPN ou um **Jump Host (bastion)**.

### Diferença Security Group × ACL de Rede

| Característica | Security Group | ACL de Rede |
|----------------|---------------|-------------|
| Escopo | Instância | Sub-rede (VPC) |
| Stateful | Sim | Não (stateless) |
| Regras | Apenas allow | allow / deny |
| Ordem | Todas avaliadas | Avaliadas em ordem numérica |

---

## Armazenamento (Storage)

O armazenamento de uma instância EC2 usa **EBS (Elastic Block Store)** — volumes de bloco conectados via rede.

### Tipos de volume EBS

| Tipo | Característica | Ideal para |
|------|----------------|------------|
| `gp3` (SSD propósito geral) | 3.000 IOPS base, até 16.000 IOPS sob demanda | Boot, web servers, bancos pequenos |
| `gp2` (SSD legado) | IOPS vinculado ao tamanho (1 TB = 3.000 IOPS) | Projetos legados (evitar) |
| `io2` / `io3` | 64.000 IOPS, latência < 1ms | Bancos transacionais grandes (Oracle, SQL Server) |
| `hdd` (st1/st2) | Alto throughput sequencial | Big data, logs, warehouses |

### Dicas de configuração

- **Volume root (`/dev/sda1`):** mínimo 20 GB para Linux, 50 GB para Windows
- **Volume adicional (`/dev/sdf`):** dados persistentes separados do SO
- **Snapshot:** sempre faça antes de alterar o filesystem

```bash
# Exemplo: estender volume root (Linux)
sudo growpart /dev/sda 1
sudo resize2fs /dev/sda1
```

---

## Conectando via SSH

### Linux / macOS

```bash
chmod 400 ~/.ssh/minha-chave.pem
ssh -i ~/.ssh/minha-chave.pem ec2-user@<IP_PÚBLICO>
```

O usuário varia conforme a AMI:

| AMI | Usuário padrão |
|-----|----------------|
| Amazon Linux | `ec2-user` |
| Ubuntu | `ubuntu` |
| RHEL | `ec2-user` ou `root` |
| Debian | `admin` |
| Fedora | `fedora` |

### Windows (PowerShell / CMD)

```powershell
ssh -i "C:\Users\seu-user\.ssh\minha-chave.pem" ec2-user@<IP_PÚBLICO>
```

Com PuTTY, é necessário converter o `.pem` para `.ppk` via PuTTYgen.

### SSH config (recomendado)

Crie `~/.ssh/config`:

```
Host aws-producao
    HostName 54.123.45.67
    User ec2-user
    IdentityFile ~/.ssh/producao.pem
    ServerAliveInterval 60
```

Depois conecte com apenas:

```bash
ssh aws-producao
```

---

## Ciclo de Vida da Instância

Uma instância EC2 passa por vários estados:

```mermaid
stateDiagram-v2
    [*] --> Pending: Launch
    Pending --> Running: Boot completo
    Running --> Stopping: Stop / Hibernate
    Stopping --> Stopped: Parada
    Stopped --> Running: Start
    Running --> Rebooting: Reboot
    Rebooting --> Running: Reinício completo
    Running --> Terminated: Terminate
    Stopped --> Terminated: Terminate
    Terminated --> [*]: Desalocada
```

| Estado | Descrição | Cobrança |
|--------|-----------|----------|
| `Running` | Instância ativa e pronta | Sim (integral) |
| `Stopped` | Instância parada, dados no disco | Sim (armazenamento EBS) |
| `Hibernate` | RAM salva em disco (hibernação) | Sim (EBS + armazenamento extra) |
| `Terminated` | Totalmente desalocada | Não |
| `Pending` | Inicializando | Sim |
| `Rebooting` | Reiniciando SO | Sim |

> 💡 **Stop vs Hibernate:** Stop suspende o SO (como desligar o PC). Hibernate salva o conteúdo da RAM para o disco e restaura exatamente como estava — mais lento para voltar, mas estado idêntico.

![Diagrama de Arquitetura EC2](images/diagrama-arquitetura.png)
*Diagrama de referência com estados da instância, métodos de acesso, ferramentas de gerenciamento e boas práticas.*

---

## Snapshots e Backups

Snapshots são **cópias pontuais do volume EBS** armazenadas no Amazon S3 de forma incremental.

### Criando um Snapshot

```bash
# Via AWS CLI
aws ec2 create-snapshot --volume-id vol-12345678 --description "Antes do update kernel"
```

Pelo console: **EC2 → Elastic Block Store → Snapshots → Create Snapshot**.

### Gerenciamento

| Ação | Comando |
|------|---------|
| Listar snapshots | `aws ec2 describe-snapshots --owner-ids self` |
| Criar volume do snapshot | `aws ec2 create-volume --snapshot-id snap-12345678 --volume-type gp3` |
| Criar instância do snapshot | Launch Instance → My Snapshots → selecionar snapshot |
| Automatizar backups | Criar **Lifecycle Policy** (p. ex., 7 daily, 4 weekly, 12 monthly) |

### Lifecycle Policies (EFS)

Políticas automáticas de retenção de snapshots:

```json
{
  "频率": "daily",
  "retenção": 7,
  "semanal": { "dias": "sunday", "retenção": 4 },
  "mensal": { "dia": 1, "retenção": 12 }
}
```

---

## EC2 Instance Connect

O **EC2 Instance Connect** é um recurso que permite conectar-se à instância pelo próprio navegador, sem precisar de chave SSH. Útil para:

- Ambientes restritos sem terminal local
- Troubleshooting rápido
- Acesso emergencial

### Como usar

1. Selecione a instância
2. Botão direito → **Connect**
3. Escolha **EC2 Instance Connect**
4. Faça o download e execute o **EC2 Instance Connect Bundle** (só na primeira vez)
5. Pronto — terminal web na instância

> ⚠️ Exige que o **SSH** esteja rodando e a porta 22 liberada no Security Group.

---

## Custos e Precificação

O modelo de precificação EC2 é flexível:

| Modalidade | Economia | Ideal para |
|------------|----------|------------|
| **On-Demand** | Preço cheio | Ambientes de dev / testes / cargas imprevisíveis |
| **1-Year Commit** | ~30–40% de desconto | Servidores estáveis com 1 ano de contrato |
| **3-Year Commit** | ~50–60% | Produção madura sem previsão de mudança |
| **Spot** | Até 90% de desconto | Batch, CI/CD, processamento que tolera interrupção |

### Calculando custos

```
Custo mensal ≈ (Preço por hora × 730 horas) +
                (GB armazenados × preço EBS) +
                (IOPS extra × preço IOPS)
```

Use a [AWS Pricing Calculator](https://calculator.aws.amazon.com/) para estimativas precisas.

---

## Boas Práticas

### Segurança

- **Nunca** exponha porta 22 para `0.0.0.0/0`
- Use **IAM roles** em vez de credenciais fixas na instância
- Mantenha o SO atualizado: `sudo dnf update -y` (Amazon Linux)
- Ative **IMDSv2** (Metadata Service versão 2) nas instâncias
- Crie **Security Groups** com o menor privilégio possível

### Performance

- Escolha o tipo de instância adequado à carga
- Monitore com **CloudWatch** (CPU, disco, rede, memória)
- Use **Auto Scaling Groups** para escalar horizontalmente
- Prefira instâncias baseadas em **Graviton (ARM)** quando o software for compatível

### Custos

- Defina **Budget Alerts** (orçamento) na conta
- Use **Instance Scheduler** para desligar instâncias de dev fora do horário comercial
- Prefira **Spot** para workloads elásticas/batch
- Revise snapshots antigos e remova os desnecessários

---

## Glossário

| Termo | Significado |
|-------|-------------|
| **AMI** | Amazon Machine Image — template de SO + software |
| **EBS** | Elastic Block Store — armazenamento persistente em bloco |
| **ECU** | EC2 Compute Unit — medida de poder computacional (legado) |
| **HVM** | Hardware Virtualization — virtualização completa, a padrão atual |
| **IAM** | Identity and Access Management — gerenciamento de permissões |
| **IMDS** | Instance Metadata Service — endpoint de metadados da instância (http://169.254.169.254/latest/meta-data/) |
| **IOPS** | Input/Output Operations Per Second — medida de performance de disco |
| **Paravirtual (PV)** | Tipo legado de virtualização (evitar) |
| **Security Group** | Firewall stateful por instância |
| **Snapshot** | Cópia incremental de um volume EBS |
| **Spot Instance** | Instância com desconto que pode ser interrompida pela AWS |
| **VPC** | Virtual Private Cloud — rede isolada dentro da AWS |
| **vCPU** | Virtual CPU — thread de processamento equivalente a ~1/2 de um core físico |

---

## Autora

<div>
  <img src="https://github.com/everferreira.png" width="100" alt="Avatar Ever Ferreira">
  <strong>Ever Ferreira</strong><br>
  Instrutora Sênior de Tecnologia na Ctrl+Play<br>
  <a href="https://github.com/everferreira">GitHub</a> ·
  <a href="https://linkedin.com/in/evermaria">LinkedIn</a> ·
  <a href="https://www.youtube.com/@evercodes">YouTube (Ever Codes)</a>
</div>

---

<p align="center">
  <sub>⌨️ com 💜 por Ever Ferreira · Curso AWS Documentation — DIO · Dados fictícios para fins de estudo</sub>
</p>