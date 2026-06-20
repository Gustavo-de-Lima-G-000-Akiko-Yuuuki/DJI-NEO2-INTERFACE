Este `README.md` descreve a estrutura, o funcionamento da comunicação por WebSockets e o comportamento da interface do projeto **DJI Assistant 2 (Consumer Drones Series)** baseado nos arquivos e logs fornecidos.

---

# DJI Assistant 2 (Consumer Drones Series) — Painel do Desenvolvedor

Este repositório documenta e gerencia a interface modificada do **DJI Assistant 2 (Consumer Drones Series)**. O projeto utiliza o Electron como shell de desktop para renderizar e integrar as ferramentas nativas de atualização de firmware e exportação de logs de dispositivos DJI.

---

## 📌 1. Estrutura da Interface

A aplicação é dividida em diferentes visualizações de tela, que são carregadas fisicamente ou gerenciadas por roteamento interno no Electron. 

### Telas Principais do Sistema

1. **Painel de Dispositivos Conectados (`notfirst`)**
   * **Objetivo:** Exibe a lista de hardwares DJI detectados fisicamente pelo computador.
   * **Elementos de Interface:** Grade de dispositivos conectados (`device-list`), títulos adaptativos e cartões individuais para cada controle ou aeronave identificada (como o cartão `DJI RC-N3`).
   * **Estilos:** Renderizado via `index.css`.

2. **Página de Exportação de Logs (`log-export`)**
   * **Objetivo:** Permite coletar e empacotar dados de voo e de diagnóstico para análise ou envio ao suporte oficial DJI.
   * **Elementos de Interface:** Menu lateral esquerdo de navegação (`sidebar`), seletor de idioma, área de abas (ex: abas específicas para "Remote Controller") e botões de ação para gravação local ("Save to local").
   * **Estilos:** Renderizado via `remotecontroller.css` e `p4.css`.

3. **Página de Atualização de Firmware (`upgrade`)**
   * **Objetivo:** Realiza a verificação de compatibilidade, download e transferência de novos firmwares para os componentes conectados.

---

## 🛠️ 2. Banner de Depuração (Modo Desenvolvedor)

Como parte dos ajustes e testes do script `main.js`, um banner visual persistente é injetado no topo de cada documento HTML ao finalizar o carregamento (`did-finish-load`).

* **Objetivo:** Confirmar visualmente qual versão do script principal está rodando e qual recurso HTML/Rota ativa foi carregada na janela principal.
* **Funcionamento:** O processo principal (`main.js`) lê a URL carregada por meio de `webContents.getURL()`, extrai o nome do arquivo/caminho dinamicamente e atualiza o banner.

**Formato do Banner:**
```text
⚠️ MODO DESENVOLVEDOR (v2.0.0) | Tela: upgrade
```

---

## 🔌 3. Detecção de Dispositivos e Fluxo de Comunicação

A comunicação entre a interface do Electron (Processo de Renderização) e o serviço de controle nativo em segundo plano (Processo Principal/C++ Daemon) ocorre de forma assíncrona utilizando canais de **WebSocket** através dos scripts `ws.js` e `ws-v2.js`.

### Exemplo de Payload de Conexão (DJI RC-N3)
Quando um controle remoto é acoplado ao computador via cabo USB, um evento estruturado `"device_arrival"` é emitido pelo WebSocket:

```json
{
  "EVENT": "device_arrival",
  "DEVICE_TYPE": "rc151b",
  "PRODUCT_TYPE": "Rc",
  "PRODUCTION_SN": "8RXUN99...",
  "SN": "8RXUN99...",
  "VERSION": "95.00.17.10",
  "FILE_NAME": "COM8",
  "NEED_UPGRADE": false,
  "UPGRADING": false,
  "SERVICE_LIST": [
    "/controller/config/user/8ce5d9c73f...",
    "/controller/upgrade/8ce5d9c73f...",
    "/rc_config/8ce5d9c73f..."
  ]
}
```

---

## 🔄 4. Funcionamento e Ciclo de Vida do Handshake

Ao conectar o dispositivo na porta serial (ex: `COM8`), o ciclo de inicialização de dados segue a sequência de eventos abaixo:

```
  [Dispositivo COM8] 
         │
         ▼
  [ws-v2.js] ───► Emite "device_arrival" 
         │
         ▼
  [remotecontroller.js] ───► Executa "initUpgradeSql" (Prepara banco SQLite local)
         │
         ├───► Tenta ler a versão: "getControllerVer" 
         │         │
         │         ▼ (Falha temporária: O WebSocket secundário de Upgrades ainda está abrindo)
         │       [getControllerVer failure!]
         │
         ▼
  [WebSocket P4 / Upgrade] ───► Sinaliza: "P4 WebSockect is Open" / "upgrade ws init success!"
         │
         ▼
  [remotecontroller.js] ───► Dispara nova tentativa estável de "initUpgradeSql"
```

### Notas sobre logs de handshake:
O aviso transiente `getControllerVer failure!` que ocorre imediatamente após a chegada do dispositivo é decorrente da inicialização assíncrona das conexões de rede locais. Assim que o canal dedicado de upgrades (`P4 WebSockect`) confirma a abertura bem-sucedida, o fluxo é restabelecido e as informações do dispositivo (como número de série, lista de atualizações e autorizações de termos) são carregadas normalmente.
