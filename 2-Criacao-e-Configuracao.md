### 3. Página: `2-Criacao-e-Configuracao`
**Título:** `2-Criacao-e-Configuracao`
**Conteúdo:**
```markdown
# 2. Criação e Configuração de VMs

## Criar uma Máquina Virtual
1. Clicar em **Novo** (`Ctrl + N`), dar um nome e selecionar a imagem `.iso` do sistema operativo.
2. Definir a **Memória RAM** (ex: 2048 MB para Linux, 4096 MB para Windows) e **CPUs**.
3. Criar um disco rígido virtual no formato **VDI** (alocação dinâmica).

## Modos de Rede Principais
| Modo | Acesso à Internet | Comunicação com o Host |
| :--- | :---: | :---: |
| **NAT** | Sim | Não |
| **Placa Bridge** | Sim | Sim (IP na rede local) |
| **Host-Only** | Não | Sim (rede privada) |

## Guest Additions
Com a VM ligada, ir ao menu **Dispositivos > Inserir imagem de CD dos Guest Additions** para ativar ecrã redimensionável, pastas partilhadas e copiar/colar bidirecional.

---
⬅️ [[Anterior: Instalação|1-Instalacao]] | ➡️ [[Seguinte: Clonagem e Snapshots|3-Clonagem-e-Snapshots]]