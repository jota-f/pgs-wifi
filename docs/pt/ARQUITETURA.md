🌐 **Idioma / Language:** 🇧🇷 Português | [🇺🇸 English](../en/ARCHITECTURE.md)

# Arquitetura de Serviços e Servidor — TBi PGS Plus

> [!NOTE]
> Este documento consolida as especificações técnicas do documento original `Arquitetura de serviços e servidor para Tbi PGS Plus-beta2.pdf`, alinhando as versões de serviços com a stack configurada no [`docker-compose.yml`](../../docker-compose.yml) deste repositório.

---

## 1. Introdução

O sistema descrito neste documento representa uma arquitetura básica para coleta, armazenamento e visualização de métricas em ambientes IoT, utilizando componentes amplamente adotados como **MQTT (Eclipse Mosquitto)**, **Telegraf**, **InfluxDB** e **Grafana**.

Embora esta estrutura atenda à operação padrão, configurações adicionais são fortemente recomendadas para garantir segurança, escalabilidade e resiliência em ambientes de produção ou de alto impacto. Estruturas extras — como criptografia (TLS), clusterização, monitoramento proativo e políticas de backup — são indispensáveis para alinhar o sistema a boas práticas de engenharia e segurança. Recomenda-se envolver equipes especializadas em DevOps e SecOps para adaptar a solução conforme a criticidade dos dados, requisitos regulatórios e expectativas de crescimento.

---

## 2. Visão Geral da Arquitetura

### 2.1 Fluxo da Solução de Monitoramento

```mermaid
flowchart LR
    subgraph PGS["TBi PGS Plus"]
        S["Sensor / Dispositivo"]
    end

    subgraph SRV["Servidor"]
        M["MQTT Broker<br/>(Mosquitto)"]
        T["Coletor de Métricas<br/>(Telegraf)"]
        I[("Banco de Dados<br/>(InfluxDB)")]
        G["Visualizador de Métricas<br/>(Grafana)"]
    end

    S -- "MQTT (Publish)" --> M
    M -- "MQTT (Subscribe)" --> T
    T -- "Escrita" --> I
    G -- "Leitura" --> I
```

### 2.2 Modelo TCP/IP Aplicado ao MQTT

| Camada | Protocolo / Padrão | Especificação | Função |
| :--- | :--- | :--- | :--- |
| **Aplicação** | MQTT | MQTT 3.1.1 | Dados |
| **Transporte** | TCP | TCP Socket | Roteamento / Transporte confiável |
| **Rede** | IP | IPv4 | Endereçamento |
| **Interface** | Wi-Fi | IEEE 802.11 | Meio físico |

---

## 3. TBi PGS Plus — Hardware, Rede e Protocolo MQTT

### 3.1 Especificações de Hardware do Rádio

| Parâmetro | Especificação |
| :--- | :--- |
| **Protocolos** | Wi-Fi 802.11 b / 802.11 g / 802.11 n (limitado a 150 Mbps) |
| **Agregação** | A-MPDU, A-MSDU |
| **Tempo de Intervalo (Guard Interval)** | 0.4 µs |
| **Faixa de Frequência** | 2.412 GHz a 2.484 GHz (2.4 GHz) |
| **Proteções MAC** | RTS, CTS, Immediate Block ACK |
| **Segurança MAC** | CCMP (CBC-MAC), TKIP (MIC, RC4), WAPI (SMS4), WEP (RC4), CRC |

### 3.2 Especificações de Rede

| Parâmetro | Especificação |
| :--- | :--- |
| **Segurança** | WPA, WPA2 |
| **Protocolo de Internet** | IPv4 |
| **Serviços** | HTTP (configuração em Modo AP), MQTT (telemetria) |
| **Modos de Operação** | AP (Access Point), STA (Station) |

### 3.3 Especificações da Aplicação MQTT

| Parâmetro | Especificação |
| :--- | :--- |
| **Versão** | 3.1.1 |
| **Protocolo** | MQTT over TCP |
| **QoS** | Level 2 |
| **Portas** | 1 a 65535 (padrão neste servidor: `1883`) |
| **Tipo de Mensagem** | JSON, máximo de **512 bytes** |

### 3.4 Formato da Mensagem (JSON)

```json
{
  "data": 00000000000,
  "setpoint": 000,
  "acc": 000000,
  "pressao": 00.0,
  "vazao": 00,
  "gastype": 0,
  "err": 0
}
```

### 3.5 Dicionário de Variáveis

| Variável | Descrição |
| :--- | :--- |
| `data` | Hora no formato UNIX TIME |
| `vazao` | Vazão instantânea em l/min |
| `pressao` | Pressão instantânea em BAR |
| `setpoint` | Valor de ajuste (setpoint) |
| `acc` | Consumo acumulado desde o último reset |
| `gastype` | Uso futuro |
| `err` | Uso futuro |

---

## 4. Componentes do Servidor

Qualquer sistema capaz de receber, armazenar e visualizar as métricas descritas na seção anterior pode operar com o TBi PGS Plus. A stack de referência utilizada neste repositório é composta pelos seguintes serviços:

### 4.1 Requisitos Mínimos e Navegadores
Consulte os requisitos completos de hardware, sistema operacional, portas e disco em [REQUISITOS_E_INFRAESTRUTURA.md](./REQUISITOS_E_INFRAESTRUTURA.md).
- **Sistemas Operacionais suportados:** Debian/Ubuntu (Recomendado), Linux baseado em RPM (CentOS, Fedora, OpenSuse, RedHat), macOS e Windows.
- **Hardware básico:** Mínimo de 2 GB de RAM e 1 CPU (recursos como renderização no servidor, alertas e proxy de fonte de dados exigem mais CPUs).
- **Navegadores suportados (Grafana):** Chrome, Firefox, Safari e Microsoft Edge.

### 4.2 MQTT Broker — Eclipse Mosquitto
O Eclipse Mosquitto é um broker de mensagens de código aberto (licenciado sob EPL-2.0 / EDL-1.0) que implementa o protocolo MQTT versões 5.0, 3.1.1 e 3.1. É leve e adequado desde dispositivos embarcados até servidores completos.
- **Versão na stack (`docker-compose.yml`):** `eclipse-mosquitto:2.0` (referência do documento de arquitetura: `2.0.18`).

### 4.3 Coletor de Métricas — Telegraf
O Telegraf é um agente baseado em servidor para coletar e enviar métricas e eventos de bancos de dados, sistemas e sensores IoT. Escrito em Go, compila em um único binário sem dependências externas e requer mínimo consumo de memória.
- **Versão na stack (`docker-compose.yml`):** `telegraf:1.29` (referência do documento de arquitetura: `1.31.3`).

### 4.4 Banco de Dados — InfluxDB
O InfluxDB é um banco de dados de séries temporais (TSDB) projetado para lidar com altas cargas de gravação e consulta (componente da pilha TICK), ideal para dados com carimbo de data/hora, monitoramento DevOps, sensores IoT e análises em tempo real.
- **Versão na stack (`docker-compose.yml`):** `influxdb:2.7` (InfluxDB v2).

### 4.5 Visualizador de Métricas — Grafana
O Grafana é uma plataforma para visualizar e analisar métricas por meio de gráficos e alertas, com suporte a diversas fontes de dados.
- **Obrigatoriedade para suporte:** Para que o cliente tenha suporte e acesso aos dashboards e ao sistema de alarmes fornecidos nesta solução, o **Grafana** deve ser o visualizador de métricas utilizado.
- **Versão na stack (`docker-compose.yml`):** `grafana/grafana:11.2.0`.

---

## 5. Aviso Legal (Disclaimer)

As informações contidas neste documento são fornecidas **"COMO ESTÃO"**, para fins exclusivamente informativos e educacionais. Os autores e colaboradores:

1. Não oferecem garantias explícitas ou implícitas sobre a integridade, precisão, confiabilidade ou adequação das configurações, arquiteturas ou componentes descritos para qualquer finalidade específica.
2. Não se responsabilizam por quaisquer danos diretos, indiretos, incidentais ou consequenciais decorrentes do uso, implementação ou interpretação equivocada das orientações aqui apresentadas.
3. Recomendam fortemente que todas as configurações sejam validadas, testadas e adaptadas por profissionais qualificados, considerando as particularidades do ambiente de implantação (ex.: requisitos de segurança, cargas de trabalho, regulamentações locais).
4. Alertam que tecnologias, versões de software e boas práticas estão sujeitas a mudanças. O usuário é integralmente responsável por manter a arquitetura atualizada e aderente a padrões de segurança vigentes.
5. Sugerem consultoria especializada (ex.: engenheiros de infraestrutura, especialistas em segurança cibernética) antes da adoção em ambientes críticos ou de missão.

A utilização deste material é de **inteira responsabilidade do usuário**. Em caso de dúvidas, busque orientação jurídica ou técnica adequada à sua realidade.
