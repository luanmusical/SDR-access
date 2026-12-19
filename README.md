# SDR-Access

Receptor de rádio definido por software (SDR) totalmente acessível por voz, otimizado e testado com o [NVDA](https://www.nvaccess.org/) e também com outros leitores de tela. O programa tem integração direta com NVDA, JAWS e System Access e é compatível com qualquer leitor de telas: os controles são nativos do Windows e, se nenhum desses leitores estiver em execução, as falas do programa saem pelo sintetizador de voz padrão do Windows.

Suporta recepção via dongle RTL-SDR local (USB), ou remota via servidor **SpyServer** ou **RTL-TCP** pela rede — e também pode funcionar como servidor, compartilhando o seu dongle com outro SDR-Access (Modo Servidor), com busca de dongles na rede local, de servidores SpyServer públicos e histórico de servidores. Demodula AM, FM, WFM, NFM, banda lateral (LSB/USB) e CW, com squelch, controle de ganho, filtros, notch, varredura de VFO/memórias/automática (nos sentidos crescente e decrescente — tecla D), decodificadores digitais experimentais (RDS, CTCSS, MDC-1200/FleetSync, APRS, ACARS, Morse/CW e modos de voz digital via dsdcc), gravação do áudio recebido em WAV, MP3 ou FLAC (inclusive gravação por atividade) e controle CAT de transceptores externos via Hamlib.

A partir da versão 1.14.0, o programa também recebe **DRM (Digital Radio Mondiale)** — o padrão de rádio digital em ondas curtas/médias usado por emissoras internacionais como a Rádio Nacional da China (CNR) e a Rádio Nova Zelândia Pacific. O receptor de DRM foi escrito do zero (sincronismo, decodificação de canal e áudio AAC/HE-AAC/xHE-AAC) e mostra o nome, idioma e tipo de programa da emissora (tecla **R**, igual o RDS do FM).

A partir da versão 1.15.0, o gravador tem um quarto formato, **IQ bruto** — grava o sinal de rádio completo antes de qualquer demodulação, para estudo e análise posterior de um sinal desconhecido. Tem também um **classificador automático de sinal** (tecla **C**/**Shift+C**): aponte para uma transmissão desconhecida e o programa testa contra todos os decodificadores já embutidos (RDS, DRM, CTCSS, MDC-1200/FleetSync, APRS, ACARS e os modos de voz digital) para tentar identificar o que é, mudando de modo sozinho quando reconhece algo.

## Download

Baixe a versão mais recente na aba **[Releases](../../releases)** deste repositório. O pacote já vem pronto pra rodar no Windows — não precisa instalar Python nem compilar nada. O manual completo em PDF acompanha cada Release.

Cada Release traz as notas da versão com o hash **SHA-256** de cada arquivo. Só são oficiais os arquivos publicados ali — cópias obtidas por qualquer outro canal não têm garantia de integridade.

## Atualização automática

A partir da versão 1.10.1, o programa verifica sozinho, ao abrir e em silêncio, se há uma versão nova aqui no GitHub. Se houver, mostra um aviso com **Atualizar agora** ou **Continuar sem atualizar**; atualizando, ele baixa o pacote oficial (conferindo o SHA-256), troca os arquivos e abre de novo — **mantendo suas configurações, memórias e gravações**. No menu **Configurações** (Alt+C) dá para desligar a verificação ao iniciar ou buscar atualizações na hora. Quem usa uma versão anterior à 1.10.1 precisa baixar a 1.10.1 manualmente uma única vez.

## Requisitos

- Windows 10/11 (64 bits)
- Um dongle RTL-SDR (USB), **ou** acesso a um servidor SpyServer/RTL-TCP na rede
- Um leitor de tela é opcional, mas recomendado ([NVDA](https://www.nvaccess.org/), JAWS, System Access ou outro) — sem ele, o programa fala pelo sintetizador de voz padrão do Windows

## Driver do dongle RTL-SDR

Se o Windows não reconhecer o dongle corretamente pro programa (uso local via USB), baixe também o **instalador de driver** disponível na mesma página de Releases e rode como administrador.

## Licença

Veja [LICENSE](LICENSE). Este programa usa bibliotecas de terceiros — as licenças de cada uma estão detalhadas lá.
