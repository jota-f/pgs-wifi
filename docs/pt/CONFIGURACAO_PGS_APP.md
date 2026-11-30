🌐 **Idioma / Language:** 🇧🇷 Português | [🇺🇸 English](../en/PGS_APP_CONFIGURATION.md)

# 🛠️ Manual de Configuração — PGSWIFI & ConfigApp2

Este manual detalha o procedimento de configuração do dispositivo **TBi PGS Plus (Predictive Gas System)** utilizando o aplicativo Android **ConfigApp2** (versão com auto-conexão ao PGS e melhorias de UX), bem como a leitura completa de diagnóstico do display.

---

## 📋 1. Requisitos

- **Dispositivo:** PGS Plus (v2.2 ou superior)
- **Aplicativo:** ConfigApp2 instalado em smartphone Android
- **Hardware auxiliar:** Controle Remoto do PGS
- **Rede:** Wi-Fi local **2.4 GHz** e Servidor MQTT configurado (veja o guia de instalação no [README.md](../../README.md))
- **Permissões Android:**
  - Android 13+ (API 33): `NEARBY_WIFI_DEVICES`
  - Android 10–12 (API 29–32): **Localização** ativada e permissão de localização concedida
- **Observação:** O Android pode exibir um **prompt de confirmação** para conectar à rede temporária do PGS via `WifiNetworkSpecifier`. É obrigatório confirmar.

---

## 📶 2. Modo AP: Preparação do PGS

Para receber as configurações, o PGS deve entrar em **Modo Access Point (AP)**:

1. **Desligue** o dispositivo PGS.
2. Conecte o **Controle Remoto** ao PGS.
3. **Pressione e segure o botão do controle** e ligue o PGS.
4. Aguarde o menu de configuração aparecer no display.
5. Selecione **"Reiniciar WiFi"** e pressione o botão do controle para **confirmar**.
6. O PGS reiniciará e criará uma rede Wi-Fi temporária (`pgs-unconf-xx`).

---

## 📲 3. Configuração via Aplicativo (ConfigApp2)

Abra o **ConfigApp2** e acesse **Configurar PGS**.

### 3.1 Gerenciando Perfis (Criar, Importar e Exportar)
Na tela de lista você visualiza os perfis salvos:
- **Seleção:** ao tocar em um perfil, ele fica **marcado na lista** (indicador visual) e o nome aparece no topo.
- **Criar:** toque em **Criar** no rodapé.
- **Importar:** toque em **Importar** para carregar um arquivo `.pgs`.
- **Abrir / Editar / Usar:** toque em **Abrir** para editar o perfil.

Ao **Criar** ou **Editar** um perfil, preencha:
1. **Dados da Rede:** Insira o **SSID** e **Senha** do Wi-Fi da sua empresa (2.4 GHz).
2. **MQTT Broker:** IP ou endereço do servidor Mosquitto.
3. **Tópico MQTT:**
   - Este é o identificador do dispositivo no sistema.
   - ⚠️ **REGRA CRÍTICA:** Deve **SEMPRE começar com `/`** (Ex.: `/Linha_A_01`).
4. **Servidor de Hora (NTP):** Insira o Host e Porta (Padrão: `pool.ntp.org` / `123`). Para redes locais isoladas, informe o IP do servidor NTP interno.

### 3.2 Atalho para SSID (Seletor de Wi-Fi)
No campo **SSID**, toque no **ícone de Wi-Fi** à direita para listar as redes disponíveis e **preencher automaticamente** o SSID.  
O seletor exibe: nome (`SSID`), intensidade do **sinal** (forte/fraco), status de segurança (**com senha/sem senha**) e **MAC** com botão para copiar.

### 3.3 Enviando os Dados para o PGS
Com o formulário do perfil aberto, toque no botão **Enviar** (barra inferior):

1. O aplicativo **procura o PGS** e abre um seletor simplificado (`pgs-unconf-xx`, sinal, senha, MAC).
2. Ao selecionar o dispositivo, o app tenta conectar:
   - Primeiro **sem senha** (se aplicável); em seguida tenta senhas automáticas: `pgs-pass-xx` (preferencial, onde `xx` são os dois últimos caracteres do SSID) e `pgs-pass`.
   - Se o Android exibir o **prompt de conexão**, confirme.
3. Ao conectar, o app envia a configuração via HTTP para `http://192.168.4.1/config.html?...`.
   - Em alguns firmwares o PGS **fecha a conexão** imediatamente após receber os dados (`Connection: close` e timeouts curtos); o app já trata esse comportamento como **sucesso**.
4. O PGS reinicia e conecta-se à rede definitiva.

---

## ☁️ 4. Servidor MQTT

Caso ainda não tenha o servidor configurado, siga o passo a passo de implantação com Docker Compose no [README.md](../../README.md) deste repositório e consulte os detalhes de rede e hardware em [REQUISITOS_E_INFRAESTRUTURA.md](./REQUISITOS_E_INFRAESTRUTURA.md).

---

## 📟 5. Leitura do Display & Diagnóstico (PGS Plus)

### 5.1 Status de Conexão & Servidor (Ícone Superior Esquerdo)
Indica o estado do Wi-Fi, modo de operação e comunicação com o servidor MQTT:

| Ícone / Cor | Estado da Rede Wi-Fi | Diagnóstico de Conexão |
| :--- | :--- | :--- |
| ⚫ **(Sem Ícone)** | Wi-Fi Desligado | Sem comunicação (verifique hardware/configuração). |
| ⚪ **Branco** | Modo AP (Access Point) | Aguardando configuração inicial pelo aplicativo. |
| 🟢 **Verde** | Conectado ao Wi-Fi Local | Verificação de diagnóstico avançado abaixo: |
| &nbsp;&nbsp;↳ `Verde (s/ IP)` | Conectado ao Wi-Fi | ❌ Falha ao obter IP na rede local (verifique DHCP). |
| &nbsp;&nbsp;↳ `Verde (+IP)` | Rede OK | ✅ Rede OK. ❌ Sem Internet / Bloqueio NTP (Firewall UDP 123). |
| &nbsp;&nbsp;↳ `Verde (+IP +Hora)` | Rede + NTP OK | ✅ Internet/NTP OK. ❌ Sem acesso ao Servidor PGS / MQTT (Firewall TCP 1883). |
| 🟢 **Verde + `'M'`** | **Conexão Total** | ✅ Rede, NTP e Servidor MQTT conectados com sucesso. |

### 5.2 Relógio & Endereço IP (Canto Superior Direito)
- **Relógio (Hora):**
  - 🕒 **Visível:** Servidor de hora (NTP) conectado e sincronizado.
  - ❌ **Nada:** Sem conexão com servidor de hora.
- **Endereço IP:**
  - 🔢 **IP Numérico:** Configurado e conectado à rede local.
  - ❌ **"Sem Rede":** PGS não conectado à rede Wi-Fi.
  - ⚫ **Nada:** Wi-Fi desligado.

### 5.3 Vazão Instantânea, Barra de Ajuste, Válvula e Pressão

#### Vazão Instantânea & Barra de Ajuste (Centro Maior)
Mostra a vazão atual do sensor e o nível de esforço do controle:
- **Indicador Principal (Números Grandes):** Vazão atual em `l/min` (independente do controle).
- **Barra Inferior (Ponteiro 0–100%):** Valor de ajuste do controle do sistema.

**Codificação de Cores (Status Operacional):**
- ✅ **Branco:** Operação ótima (dentro dos limites ideais de controle e economia).
- ⚠️ **Amarelo:** Alerta (proximidade dos limites de controle / limite aceitável).
- 🔴 **Vermelho:** Crítico (vazão muito alta ou ajuste fora do máximo possível).

#### Abertura da Válvula % (Centro Direito)
- Indica o percentual de abertura da válvula de controle.
- **Interpretação:** Permite inferir a perda de carga total do sistema e a qualidade do fluxo. Quanto maior a `%`, maior o esforço para manter a vazão.

#### Pressão do Gás — BAR (Canto Inferior Esquerdo)
Monitora a pressão de suprimento do gás:
- ✅ **Branco:** Pressão ótima.
- ⚠️ **Amarelo:** No limite aceitável.
- 🔴 **Vermelho:** Fora dos limites (muito alta ou muito baixa).

### 5.4 Área de Acumulados & Diagnósticos (Inferior Central)
Possui função dupla, alternando entre contadores de produção e mensagens de erro:

| Campo | Modo Normal (Contadores) | Modo de Diagnóstico ⚠️ |
| :--- | :--- | :--- |
| **CYCLE** | Litros gastos no último cordão (ciclo). | Exibe **Mensagens do Sistema**. |
| **TOTAL** | Litros acumulados desde o último religamento. | Exibe **Alarmes Críticos**. |

> [!NOTE]
> **Indicador NFC:** Quando um cartão NFC/RFID está presente no leitor, um ícone de cartão é exibido no display.

---

## 💳 6. Módulo RFID

1. No **ConfigApp2**, acesse **"Gravação/Leitura RFID"**.
2. **Gravar:** Insira **Nome** e **Registro**, toque em gravar e aproxime o cartão.
3. **Ler:** Aproxime o cartão para ler os dados gravados no **Setor 1 / Bloco 4**.

---

## ❓ 7. Solução de Problemas

- **Android desconecta do PGS:** confirme **"Manter Conexão"** no prompt do sistema (o Android avisa que a rede do PGS não tem internet; se não confirmar, ele desconecta automaticamente).
- **Scan não retorna PGS no Android 10–12:** ative a **Localização** do aparelho e conceda permissão ao app.
- **App reporta falha de envio, mas o PGS aplicou:** é normal em alguns firmwares o PGS fechar o socket imediatamente após receber os dados; o app trata esse padrão (`Connection: close` com timeouts curtos) como **sucesso**.
- **PGS mostra "Sem Rede":** verifique o SSID e a senha da rede definitiva no perfil (lembrando que o PGS opera apenas em **2.4 GHz**).
- **MQTT `"M"` não aparece:** verifique o endereço do **Broker**, se a porta `1883` está liberada no firewall e se o **Tópico começa com `/`**.
- **NTP sem hora (relógio não aparece):** porta UDP **123** possivelmente bloqueada no firewall ou servidor NTP inacessível.
- **App não encontra ou não conecta no PGS:** conecte o celular manualmente ao hotspot do PGS antes de enviar:
  - **Rede (SSID):** `pgs-unconf-xx`
  - **Senha:** pode ser aberta (sem senha), `pgs-pass` ou `pgs-pass-xx` (onde `xx` são os dois últimos caracteres do SSID, ex.: `pgs-unconf-2a` → senha `pgs-pass-2a`).
