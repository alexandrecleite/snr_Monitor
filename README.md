<div align="center">

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/alexandrecleite/snr_Monitor?style=for-the-badge&color=blue)](https://github.com/alexandrecleite/snr_Monitor/releases/latest)
[![GitHub all releases](https://img.shields.io/github/downloads/alexandrecleite/snr_Monitor/total?style=for-the-badge&color=brightgreen)](https://github.com/alexandrecleite/snr_Monitor/releases)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Root Required](https://img.shields.io/badge/Root-Required-red?style=for-the-badge&logo=magisk&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-6%20(PT%20|%20EN%20|%20ES%20|%20IT%20|%20FR%20|%20DE)-blueviolet?style=for-the-badge)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](https://github.com/alexandrecleite/snr_Monitor/blob/main/LICENSE)

</div>

<p align="center">
  <a href="#english-snr-wi-fi-monitor-android---root">English</a> • <a href="#português-snr-monitor-wi-fi-android---root">Português</a>
</p>

---

<h1 align="center">[English] SNR Wi-Fi Monitor (Android - Root)</h1>

<br>

<p align="center">
  <img width="260" height="578" alt="3 - Main Screen" src="https://github.com/user-attachments/assets/8d328972-a51d-4f06-9b95-a1126700524d" />
  <img width="260" height="578" alt="2 - Hamburger Menu" src="https://github.com/user-attachments/assets/dee7f411-4f2f-43a9-9ca3-4f4521ec7bef" />
  <img width="260" height="578" alt="1 - Language Submenu" src="https://github.com/user-attachments/assets/01042951-83aa-4b23-9f93-900675565826" />
</p>

## About the App

Standalone Android application (native APK with graphical interface) designed to monitor **SNR (Signal-to-Noise Ratio)** and advanced Wi-Fi connection metrics in real time directly on your smartphone, without requiring Termux (inspired by my CLI script).

The app requires **Root access** to query the wireless network driver directly via the `iw` utility and its libraries (`libnl-3.so` / `libnl-genl-3.so`), which are already embedded inside the APK.

> **Note:** To work properly, your device's Wi-Fi chipset and kernel/driver must report the noise floor (`noise:`) in the output of `iw dev <interface> survey dump`.
>
> **Tip:** Want to check if your device supports real noise-floor readings before installing the APK? You can test it first using my terminal script: [alexandrecleite/snr](https://github.com/alexandrecleite/snr).

<br>

## Features and Capabilities

* **Complete Real-Time Metrics:** Displays active Interface (`wlan0`, `wlan1`, etc.), SSID, Frequency (MHz), Wi-Fi Channel (2.4 GHz, 5 GHz, and 6 GHz), Channel Width (`20/40/80/160 MHz`), local IPv4, BSSID (router MAC), link rates (`Tx` and `Rx` in Mbps), Signal (`RSSI` in dBm), Noise floor (`dBm`), and **Real SNR (`dB`)**.
* **Interactive Dual Chart:**
  * **Left Panel (Comparative History):** Paired bars for **Signal (Cyan)** and **Noise (Red)** on the same real scale (`-120 dBm` to `-20 dBm`), allowing you to visualize the physical gap between useful signal and interference.
  * **Right Panel (Independent SNR Meter):** Dedicated bar for the **current SNR** (`0 dB` to `90 dB`) that dynamically changes color according to link quality (**Green**, **Cyan**, **Yellow**, or **Red**).
* **Hamburger Menu (`☰`) & Quick Action Buttons:**
  * **Network Interface:** Automatically detects and switches between wireless interfaces available on the device (`wlan0`, `wlan1`, etc.).
  * **Update Interval:** Adjusts the polling interval in real time (`1s`, `2s`, `5s`, `10s`, or `30s`).
  * **Low-SNR Alert:** Triggers an audible beep and vibration whenever SNR drops below the selected threshold (`<10 dB`, `<15 dB`, `<20 dB`, `<25 dB`, or `Off`).
  * **Multi-Language Support (6 Languages):** Built-in language selector supporting **Português (PT)**, **English (EN)**, **Español (ES)**, **Italiano (IT)**, **Français (FR)**, and **Deutsch (DE)**, with settings saved automatically.
  * **On-Screen Quick Actions:** Dedicated buttons to **Pause/Resume** monitoring, **Clear** chart/log history, and **Save CSV**.
* **CSV Log Export (`.csv`):** Saves the entire session history to `Download/SNR_Log_YYYYMMDD_HHMMSS.csv` with timestamps and all captured metrics for later analysis.

<br>

<h2 align="center">SNR</h2>

<p align="center">
  <img width="350" height="230" alt="SNR_Chart" src="https://github.com/user-attachments/assets/e461031f-c0d9-4ce0-a65d-94b2986f3f6f" />
</p>

## What is SNR?

**SNR** (*Signal-to-Noise Ratio*) is a measurement in decibels (**dB**) that indicates how strongly your Wi-Fi signal stands out above surrounding background interference.

### How is it calculated?
It is the difference between the router's useful signal strength (`RSSI`) and the environment's background "noise" level (`Noise`), caused by neighboring Wi-Fi networks, microwave ovens, Bluetooth devices, and electromagnetic interference.

$$\text{SNR} = \text{Signal (RSSI)} - \text{Noise}$$

> **Example:** If your signal is **-55 dBm** and the noise floor is **-95 dBm**, your SNR is **40 dB** (`-55 - (-95) = 40`).

### Why does it matter?
SNR determines the **actual quality and stability** of your connection, making it far more accurate than looking at the phone's Wi-Fi signal bars alone. Even when standing close to the router (strong signal), high interference (high noise) results in low SNR, causing slow speeds, high latency, or packet drops.

<br>

## SNR Value Table and Range Meanings

| SNR Value | Connection Quality | App Color | What to Expect in Practice |
| :--- | :--- | :---: | :--- |
| **Above 40 dB** | Excellent | Green | Maximum speed, ideal for online gaming and 4K streaming. |
| **25 dB to 40 dB** | Very Good | Cyan | Great for video calls, remote work, and smooth streaming. |
| **15 dB to 25 dB** | Fair / Low | Yellow | Usable for browsing, but may feel slow or unstable. |
| **Below 15 dB** | Poor | Red | Frequent drops, packet loss, and trouble loading pages. |

<br>

## Installation and Usage

1. Download the `.apk` file from the **Releases** section of this repository and install it on your Android device.
2. Open **SNR Wi-Fi Monitor** and grant **Superuser (Root)** permission when prompted by Magisk / KernelSU (if denied, the app will display a Root requirement alert).
3. Keep Wi-Fi connected to monitor the real-time chart, tap **`☰`** to configure interface, interval, alert threshold, or language, or use **SAVE CSV** to export logs to your `Download` folder.

[↑ Back to top](#top)

---

<h1 align="center">[Português] SNR Monitor Wi-Fi (Android - root)</h1>

<br>

<p align="center">
  <img width="260" height="578" alt="3 - Tela Principal" src="https://github.com/user-attachments/assets/54585e2e-f486-4622-849c-7b2651802623" />
  <img width="260" height="578" alt="2 - Menu Hamburger" src="https://github.com/user-attachments/assets/ec12fe1f-019e-4c22-9e81-450351230a69" />
  <img width="260" height="578" alt="1 - Submenu de Idiomas" src="https://github.com/user-attachments/assets/4873f5a4-3ef8-4ae2-99c2-634893b9f3d8" />
</p>

## Sobre o Aplicativo

Aplicativo Android independente (APK nativo com interface gráfica) desenvolvido para monitorar em tempo real o **SNR (Signal-to-Noise Ratio)** e as métricas avançadas de uma conexão Wi-Fi diretamente no celular, sem depender do Termux instalado (como o meu script).

O aplicativo requer **acesso Root** para consultar diretamente o driver da interface de rede sem fio através do utilitário `iw` e suas bibliotecas (`libnl-3.so` / `libnl-genl-3.so`), já embutidos dentro do próprio APK.

> **Nota:** Para funcionar corretamente, o chipset Wi-Fi e o kernel/driver do aparelho precisam reportar o piso de ruído (*noise*) na saída do comando `iw dev <interface> survey dump`.
>
> **Dica:** Quer testar se o seu aparelho suporta a leitura real de ruído antes de instalar o aplicativo? Você pode verificar primeiro usando o meu script de terminal: [alexandrecleite/snr](https://github.com/alexandrecleite/snr).

<br>

## Recursos e Funcionalidades

* **Métricas completas em tempo real:** Exibe Interface ativa (`wlan0`, `wlan1`, etc.), SSID, Frequência (MHz), Canal Wi-Fi (2.4 GHz, 5 GHz e 6 GHz), Largura de Banda (`20/40/80/160 MHz`), IPv4 local, BSSID (MAC do roteador), taxas de transferência (`Tx` e `Rx` em Mbps), Sinal (`RSSI` em dBm), Ruído de fundo (`dBm`) e o **SNR Real (`dB`)**.
* **Gráfico Duplo Interativo:**
  * **Painel Esquerdo (Histórico Comparativo):** Barras pareadas de **Sinal (Ciano)** e **Ruído (Vermelho)** na mesma escala real (`-120 dBm` a `-20 dBm`), permitindo visualizar a distância física entre o sinal útil e a interferência.
  * **Painel Direito (Medidor Independente de SNR):** Barra dedicada ao **SNR atual** (`0 dB` a `90 dB`) que muda de cor dinamicamente conforme a qualidade da conexão (**Verde**, **Ciano**, **Amarelo** ou **Vermelho**).
* **Menu Hambúrguer (`☰`) e Ações Rápidas na Tela:**
  * **Interface de Rede:** Detecta automaticamente e alterna entre as interfaces sem fio disponíveis no aparelho (`wlan0`, `wlan1`, etc.).
  * **Intervalo de Atualização:** Ajusta o tempo de leitura em tempo real (`1s`, `2s`, `5s`, `10s` ou `30s`).
  * **Alerta de SNR Baixo:** Emite bipe sonoro e vibração sempre que o SNR cair abaixo do limite configurado (`<10 dB`, `<15 dB`, `<20 dB`, `<25 dB` ou `Off`).
  * **Suporte Multilíngue (6 Idiomas):** Seletor integrado com suporte a **Português (PT)**, **English (EN)**, **Español (ES)**, **Italiano (IT)**, **Français (FR)** e **Deutsch (DE)**, salvando automaticamente suas preferências.
  * **Botões de Ação na Tela:** Botões rápidos para **Pausar/Retomar** a leitura, **Limpar** o gráfico/histórico e **Salvar CSV**.
* **Exportação de Logs (`.csv`):** Salva todo o histórico da sessão em `Download/SNR_Log_AAAAMMDD_HHMMSS.csv` com data, hora e todas as métricas capturadas para análise posterior.

<br>

<h2 align="center">SNR</h2>

<p align="center">
  <img width="350" height="230" alt="Grafico_SNR" src="https://github.com/user-attachments/assets/74a76820-62d8-49b7-8668-3701273dd48e" />
</p>

## Mas afinal, o que é o SNR?

O **SNR** (*Signal-to-Noise Ratio*, ou **Relação Sinal-Ruído**) é uma medida em decibéis (**dB**) que indica o quanto o sinal da sua rede Wi-Fi se destaca em relação às interferências ao redor.

### De onde vem a sigla?
* **Origem:** Vem do inglês *Signal-to-Noise Ratio* (Relação Sinal-Ruído).

### Como é calculado?
É a diferença entre a potência do sinal útil do roteador (`RSSI`) e o nível de "ruído" do ambiente (`Noise`), gerado por outras redes Wi-Fi, fornos de micro-ondas, dispositivos Bluetooth e interferências eletromagnéticas.

$$\text{SNR} = \text{Sinal (RSSI)} - \text{Ruído (Noise)}$$

> **Exemplo:** Se o sinal está em **-55 dBm** e o ruído em **-95 dBm**, o seu SNR é de **40 dB** (`-55 - (-95) = 40`).

### Para que serve?
O SNR serve para determinar a **qualidade real e a estabilidade** da sua conexão, sendo muito mais preciso do que apenas olhar para as "barrinhas" de sinal do celular. Mesmo que você esteja perto do roteador (sinal forte), se houver muita interferência (ruído alto), o SNR será baixo e a internet ficará lenta, com latência alta ou caindo.

<br>

## Tabela de valores e significado de cada faixa

| Valor do SNR | Qualidade da Conexão | Cor no App | O que esperar na prática |
| :--- | :--- | :---: | :--- |
| **Acima de 40 dB** | Excelente | Verde | Velocidade máxima, ideal para jogos online e vídeos em 4K. |
| **25 dB a 40 dB** | Muito Boa | Ciano | Ótima para chamadas de vídeo, trabalho e streaming sem travar. |
| **15 dB a 25 dB** | Aceitável / Baixa | Amarelo | Funciona para navegar, mas pode ficar lenta ou instável. |
| **Abaixo de 15 dB** | Ruim | Vermelho | Quedas frequentes, perda de pacotes e dificuldade para carregar páginas. |

<br>

## Instalação e Uso

1. Baixe o arquivo `.apk` na seção **Releases** deste repositório e instale no seu dispositivo Android.
2. Abra o **Monitor SNR Wi-Fi** e conceda a permissão de **Superusuário (Root)** quando solicitada pelo Magisk / KernelSU (caso negada, o aplicativo exibirá um alerta solicitando a permissão).
3. Mantenha o Wi-Fi conectado para acompanhar o gráfico em tempo real, toque no menu **`☰`** para configurar interface, intervalo, alerta ou idioma, ou utilize o botão **SALVAR CSV** para exportar os dados coletados para a pasta `Download`.

[↑ Voltar ao Início](#top)
