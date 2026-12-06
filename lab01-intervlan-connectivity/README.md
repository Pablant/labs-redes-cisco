# Lab 01 - Roteamento Inter-VLAN (Router-on-a-Stick)

## Descrição do cenário
A empresa X precisa segmentar a rede do escritório regional em duas VLANs distintas (**VLAN 10 - Vendas** e **VLAN 20 - Operações**) para reduzir o domínio de broadcast e isolar o tráfego de dados. O roteamento entre as redes deve ser centralizado no roteador principal através de subinterfaces (*Router-on-a-Stick*), aplicando boas práticas básicas de segmentação e segurança de portas no switch.

## Topologia
![Topologia do Lab](Topologia.png)

### Equipamentos Utilizados
- **1x Roteador:** Cisco 2911
- **1x Switch:** Cisco 2960
- **4x Hosts (PCs):** `PC1-Vendas`, `PC2-Vendas`, `PC1-Op` e `PC2-Op`

## Tabela de Endereçamento

| Dispositivo | Interface | VLAN / Função | Endereço IP | Máscara | Gateway Padrão |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC1-Vendas** | `Fa0` | VLAN 10 (Vendas) | `192.168.10.2` | `/24` | `192.168.10.1` |
| **PC2-Vendas** | `Fa0` | VLAN 10 (Vendas) | `192.168.10.3` | `/24` | `192.168.10.1` |
| **PC1-Op** | `Fa0` | VLAN 20 (Operações) | `192.168.20.2` | `/24` | `192.168.20.1` |
| **PC2-Op** | `Fa0` | VLAN 20 (Operações) | `192.168.20.3` | `/24` | `192.168.20.1` |
| **R1-Empresa_X** | `Gi0/0.10` | Subinterface VLAN 10 | `192.168.10.1` | `/24` | N/A |
| **R1-Empresa_X** | `Gi0/0.20` | Subinterface VLAN 20 | `192.168.20.1` | `/24` | N/A |

## Principais Configurações Aplicadas

### Switch
- Criação das VLANs `10` (Vendas), `20` (Operações) e `99` (Nativa/Gerência de tráfego não etiquetado).
- Atribuição das portas de acesso (`switchport mode access`) conforme cada VLAN.
- Configuração do enlace Trunk com o roteador (`switchport mode trunk`).
- Alteração da VLAN nativa padrão (VLAN 1) para a `VLAN 99` (`switchport trunk native vlan 99`) e restrição do tráfego permitido (`switchport trunk allowed vlan 10,20,99`).
- Desativação administrativa (`shutdown`) de todas as portas físicas não utilizadas.

### Roteador
- Ativação da interface física `Gi0/0` e criação das subinterfaces `Gi0/0.10` e `Gi0/0.20`.
- Atribuição do encapsulamento `encapsulation dot1Q <vlan_id>` e gateways das redes de dados (`VLAN 10` e `VLAN 20`).
- **Decisão de Arquitetura (VLAN 99):** A VLAN 99 (Nativa) **não recebeu subinterface no roteador** (`Gi0/0.99`). Essa escolha foi feita por segurança, garantindo que o tráfego não etiquetado (ou com tags inválidas) fique isolado apenas no switch e não seja roteado para as redes de dados corporativas.

# Aprendizados e Pontos de Atenção
- **Segurança com VLAN Nativa:** Alterar a VLAN nativa do padrão (`VLAN 1`) para uma VLAN dedicada (`VLAN 99`) e não criar uma subinterface para ela no roteador impede ataques do tipo *VLAN Hopping* e impede que tráfego não autorizado ganhe rota no gateway.
- **Conformidade de Trunk:** A VLAN nativa deve ser idêntica em ambas as pontas do enlace Trunk para evitar mensagens de erro de *Native VLAN Mismatch* via CDP/LLDP.
