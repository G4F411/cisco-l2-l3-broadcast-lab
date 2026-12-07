# Domínios de Broadcast e Roteamento entre Sub-redes

Laboratório prático desenvolvido no **Cisco Packet Tracer** com o objetivo de demonstrar a diferença entre **domínio de broadcast de Camada 2 (Switch)** e **isolamento/roteamento de Camada 3 (Roteador)** entre duas redes locais distintas.

---

## Conceitos Demonstrados

- **Switch (Camada 2):** propaga quadros de broadcast para todas as portas ativas dentro do mesmo domínio de broadcast.
- **Roteador (Camada 3):** segmenta domínios de broadcast (não repassa broadcast entre interfaces) e realiza o roteamento de pacotes IP entre as redes `192.168.10.0/24` e `192.168.20.0/24`.

---

## Arquitetura da Topologia

![Topologia no Cisco Packet Tracer](imagens/topologia.png)

- **Roteador:** Cisco 2901 (`Router0` / hostname `Router`)
  - `GigabitEthernet0/0` → `192.168.10.1/24` (conectada ao `switch1`)
  - `GigabitEthernet0/1` → `192.168.20.1/24` (conectada ao `switch 2`)
- **Rede 1 (`192.168.10.0/24`):** `switch1` interligando 3 estações de trabalho (`PC0`, `PC1`, `PC2`).
- **Rede 2 (`192.168.20.0/24`):** `switch 2` interligando 3 estações de trabalho (incluindo `PC3` em `192.168.20.5`).

---

## Tabela de Endereçamento IP

| Dispositivo / Host | Interface / Rede | Endereço IP | Máscara de Sub-rede | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| `Router0` (Cisco 2901) | `GigabitEthernet0/0` | `192.168.10.1` | `255.255.255.0` (`/24`) | — |
| `Router0` (Cisco 2901) | `GigabitEthernet0/1` | `192.168.20.1` | `255.255.255.0` (`/24`) | — |
| `PC1` (`switch1`) | `FastEthernet0` | `192.168.10.3` | `255.255.255.0` (`/24`) | `192.168.10.1` |
| `PC3` (`switch 2`) | `FastEthernet0` | `192.168.20.5` | `255.255.255.0` (`/24`) | `192.168.20.1` |

> **Nota:** Os demais hosts das redes `192.168.10.0/24` e `192.168.20.0/24` seguem o mesmo padrão de endereçamento e gateway de suas respectivas sub-redes.

---

## Testes de Conectividade

Para validar o roteamento entre as duas sub-redes (`192.168.10.0/24` e `192.168.20.0/24`), foi realizado um teste de `ping` a partir do `PC2` para o `PC3` (`192.168.20.5`):

- **Resultado:** Comunicação estabelecida com sucesso (`Reply from 192.168.20.5`).
- **Observação técnica:** O primeiro pacote sofreu *timeout* devido à resolução ARP inicial entre os dispositivos, com 100% de resposta nos pacotes seguintes.

![Teste de ping entre sub-redes](imagens/ping-sucesso.png)

