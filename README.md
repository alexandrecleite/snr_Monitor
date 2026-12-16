<h1 align="center">SNR Monitor Wi-Fi (Android - root)</h1>

<br><br>
<p align="center">
  <!-- Substitua o link abaixo pelo screenshot do seu aplicativo no Android -->
  <img width="320" alt="monitor_snr_android_tela" src="https://github.com/user-attachments/assets/bca5be7f-4809-405e-b92f-bb8589ddd152" />
  </p>

## Sobre o Aplicativo

Aplicativo Android independente (APK nativo com interface gráfica) desenvolvido para monitorar em tempo real o **SNR (Signal-to-Noise Ratio)** e as métricas avançadas de uma conexão Wi-Fi diretamente no celular, sem depender do Termux instalado. (como meu script https://github.com/alexandrecleite/snr )

O aplicativo requer **acesso Root** para consultar diretamente o driver da interface de rede sem fio através do utilitário `iw` e suas bibliotecas (`libnl-3.so` / `libnl-genl-3.so`), já embutidos dentro do próprio APK.

> **Nota:** Para funcionar corretamente, o chipset Wi-Fi e o kernel/driver do aparelho precisam reportar o piso de ruído (*noise*) na saída do comando `iw dev <interface> survey dump`.

<br>

## Recursos e Funcionalidades

* **Métricas completas em tempo real:** Exibe Interface ativa (`wlan0`, `wlan1`, etc.), SSID, Frequência (MHz), Canal Wi-Fi (2.4 GHz, 5 GHz e 6 GHz), Largura de Banda (`20/40/80/160 MHz`), IPv4 local, BSSID (MAC do roteador), taxas de transferência (`Tx` e `Rx` em Mbps), Sinal (`RSSI` em dBm), Ruído de fundo (`dBm`) e o **SNR Real (`dB`)**.
* **Gráfico Duplo Interativo:**
  * **Painel Esquerdo (Histórico Comparativo):** Barras pareadas de **Sinal (Ciano)** e **Ruído (Vermelho)** na mesma escala real (`-120 dBm` a `-20 dBm`), permitindo visualizar a distância física entre o sinal útil e a interferência.
  * **Painel Direito (Medidor Independente de SNR):** Barra dedicada ao **SNR atual** (`0 dB` a `90 dB`) que muda de cor dinamicamente conforme a qualidade da conexão (**Verde**, **Ciano**, **Amarelo** ou **Vermelho**).
* **Controles na Tela:**
  * **Seletor de Interface (`IF`):** Alterna dinamicamente entre as interfaces sem fio detectadas no aparelho.
  * **Tempo de Atualização (`Tempo`):** Ajusta o intervalo de leitura em tempo real (`1s`, `2s`, `5s`, `10s` ou `30s`).
  * **Alerta Sonoro e Vibratório (`Alerta`):** Emite bipe e vibração sempre que o SNR cair abaixo do limite selecionado (`<15dB`, `<20dB`, `<25dB`, `<10dB` ou `Off`).
  * **Ações Rápidas:** Botões para **Pausar/Retomar** a leitura, **Limpar** o gráfico/histórico e **Salvar CSV**.
* **Exportação de Logs (`.csv`):** Salva todo o histórico da sessão em `Download/SNR_Log_AAAAMMDD_HHMMSS.csv` com data, hora e todas as métricas capturadas para análise posterior.

<br><br>
<h1 align="center">SNR</h1>

<p align="center">
  <img width="350" alt="Grafico_SNR" src="https://github.com/user-attachments/assets/74a76820-62d8-49b7-8668-3701273dd48e" />
</p>

## Mas afinal, o que é o SNR?

O **SNR** (*Signal-to-Noise Ratio*, ou **Relação Sinal-Ruído**) é uma medida em decibéis (**dB**) que indica o quanto o sinal da sua rede Wi-Fi se destaca em relação às interferências ao redor.

### De onde vem a sigla?
* **Origem:** Vem do inglês *Signal-to-Noise Ratio* (Relação Sinal-Ruído).

### Como é calculado?
É a diferença entre a potência do sinal útil do roteador (`RSSI`) e o nível de "ruído" do ambiente (`Noise`), gerado por outras redes Wi-Fi, fornos de micro-ondas, dispositivos Bluetooth e interferências eletromagnéticas.

$$	ext{SNR} = 	ext{Sinal (RSSI)} - 	ext{Ruído (Noise)}$$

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
2. Abra o **Monitor SNR Wi-Fi** e conceda a permissão de **Superusuário (Root)** quando solicitada pelo Magisk / KernelSU.
3. Mantenha o Wi-Fi conectado para acompanhar o gráfico em tempo real ou utilize o botão **SALVAR CSV** para exportar os dados coletados para a pasta `Download`.
