# tcc-redes-ls-advocacia
trabalho de conclusão do curso de Técnico em Redes de Computadores

# 🌐 Projeto de Infraestrutura de Rede Corporativa — LS Advocacia

> **Projeto de Conclusão de Curso (TCC)** — Técnico em Redes de Computadores  
> **Instituição:** Centro de Educação Profissional Escola Técnica de Santa Maria (ETSM) — Brasília/DF  
> **Ano:** 2026  

---

## 📋 Sobre o Projeto

Este repositório reúne a documentação técnica completa, o mapeamento de endereçamento, os scripts de segurança e a simulação prática no **Cisco Packet Tracer** referentes à reestruturação da infraestrutura física e lógica da **LS Advocacia** (escritório especializado em inventários e áreas cíveis correlatas).

O projeto foi concebido para substituir uma rede legada e insegura por uma arquitetura corporativa escalável, preparada para a expansão do quadro de colaboradores, conformidade com a **Lei Geral de Proteção de Dados (LGPD)** e aplicação dos pilares da Segurança da Informação (**Confidencialidade, Integridade e Disponibilidade**).

---

## 📂 Arquivos do Repositório

* `TCC - LS ADVOCACIA.pdf` — Monografia completa contendo diagnóstico, projeto físico/lógico, políticas de segurança, orçamento detalhado e apêndices de configuração.
* `REDE RONI E GUSTAVO.pkt` — Topologia completa simulada e validada no **Cisco Packet Tracer** (roteamento, switching, VLANs, NAT, SSH, Syslog e Wi-Fi).

---

## 🏗️ Arquitetura Física e Cabeamento Estruturado

* **Topologia Física:** Árvore (Tree), otimizando custo de implantação, manutenção e escalabilidade setorial.
* **Normatização:** Projetada em conformidade com as normas **ABNT NBR 5410** e **ABNT NBR 14565**.
* **Meios de Transmissão:**
  * Cabeamento horizontal com par trançado blindado **Cat6A (padrão T568B)**, *patch panels*, *patch cords* e tomadas *keystone* RJ-45.
  * Enlaces ópticos entre roteador de borda e switch core.
* **Conectividade e Redundância:** 2 links dedicados de 2 Gbps (Vivo e TIM) com failover/rota secundária, rack 24U e rede sem fio corporativa/visitantes via **Ubiquiti UniFi U7 Lite** (2.4 GHz e 5 GHz com WPA2-PSK / AES).

---

## 🧠 Arquitetura Lógica e Segmentação (VLANs)

A rede foi segmentada em **11 VLANs** com cálculo de sub-redes (**VLSM/CIDR**) para isolamento de tráfego departamental e redução de domínios de broadcast:

| Setor / Finalidade | Sigla | VLAN ID (VID) | Rede / CIDR | Máscara de Sub-rede | Gateway |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Sócios Majoritários | `ADV-S-M` | 10 | `192.168.10.0/27` | `255.255.255.224` | `192.168.10.1` |
| Advogados Associados | `JUR` | 20 | `192.168.20.0/28` | `255.255.255.240` | `192.168.20.1` |
| Secretariado | `SEC` | 30 | `192.168.30.0/28` | `255.255.255.240` | `192.168.30.1` |
| Administração | `ADM` | 40 | `192.168.40.0/29` | `255.255.255.248` | `192.168.40.1` |
| Recursos Humanos | `RH` | 50 | `192.168.50.0/29` | `255.255.255.248` | `192.168.50.1` |
| Financeiro | `FIN` | 60 | `192.168.60.0/29` | `255.255.255.248` | `192.168.60.1` |
| Recepção | `RECEP` | 70 | `192.168.70.0/28` | `255.255.255.240` | `192.168.70.1` |
| Gestão de TI | `T.I` | 80 | `192.168.80.0/29` | `255.255.255.248` | `192.168.80.1` |
| Suporte de TI | `SUP-T.I` | 90 | `192.168.90.0/27` | `255.255.255.224` | `192.168.90.1` |
| Videomonitoramento (CFTV) | `NVR` | 100 | `192.168.100.0/24` | `255.255.255.0` | `192.168.100.1` |
| Rede de Visitantes | `VISIT` | 110 | `192.168.110.0/27` | `255.255.255.224` | `192.168.110.1` |

---

## ⚙️ Protocolos, Serviços e Equipamentos Implementados

* **Roteamento (Cisco ISR 4331 — `RT1`):**
  * Sub-interfaces com encapsulamento **IEEE 802.1Q (dot1q)** para roteamento Inter-VLAN.
  * **DHCP** e **DNS** (`1.1.1.3` Cloudflare para Famílias).
  * **NAT Overload (PAT)** para saída de internet e rotas estáticas redundantes.
* **Comutação (3x Cisco Catalyst 2960 — `SW1`, `SW2`, `SW3`):**
  * **STP (Spanning Tree Protocol)** com *PortFast*, *Root Guard* e *BPDU Guard*.
  * **VTP (VLAN Trunking Protocol)** em arquitetura Servidor/Cliente.
  * Enlaces *trunk* com `nonegotiate`, troca da VLAN nativa (VLAN 999) e lista explícita de VLANs permitidas.
* **Monitoramento e Armazenamento Híbrido:**
  * Servidor **Syslog** dedicado (`192.168.10.6`) centralizando logs de auditoria com timestamps em milissegundos.
  * **Google Workspace Business Standard** para colaboração e armazenamento corporativo.
  * **NVR PoE (24 TB local)** + backup externo em nuvem via **Backblaze B2 Cloud Storage**.

---

## 🛡️ Camadas de Segurança Implementadas

* **Hardening de Ativos Cisco:** Senhas criptografadas (`enable secret`), chaves **RSA 4096 bits**, gerenciamento remoto exclusivo via **SSH** (Telnet e CDP desabilitados) e **ACLs** restringindo o acesso administrativo apenas à sub-rede de TI.
* **Segurança de Camada 2:** Ativação de **Port-Security** nas portas de acesso dos switches para bloqueio de dispositivos não autorizados por endereço MAC.
* **Firewall Linux (`nftables` — Debian 13):** Política padrão `DROP`, proteção contra scans TCP inválidos, *rate limiting* contra DoS/força bruta e controle de tráfego com *meters* para redirecionamento dinâmico.
* **Proxy Transparente (`Squid` + `squidGuard`):** Filtragem de conteúdo web nas portas `3128` e `3129` integrada a listas de bloqueio e DNS seguro.

---

## 👨‍💻 Autores e Orientação

* **Roni Eriom Campos Magalhães** — [GitHub](https://github.com/Recm116) | [LinkedIn](https://www.linkedin.com/in/ronieriom)
* **Gustavo Pires Rodrigues**
* **Orientador:** Prof. Valdinei Santos Batista
