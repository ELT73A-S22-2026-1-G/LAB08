# LAB08 - Sistemas Microcontrolados

## Objetivo
Utilizar o STM32CubeMonitor e o Node-RED para monitoramento de variáveis do STM32, com leitura do sensor interno de temperatura utilizando ADC + DMA.

## Atividades realizadas

- Criação do repositório LAB08 a partir do template da disciplina
- Importação e compilação do projeto TEMPSENSOR
- Verificação das configurações dos periféricos ADC, DMA, GPIO e TIM2
- Implementação da leitura ADC + DMA
- Configuração inicial do STM32CubeMonitor
- Criação/exportação do fluxo do STM32CubeMonitor/Node-RED
- Organização dos arquivos do laboratório

## Arquivos principais

- `TEMPSENSOR/`: projeto STM32
- `flows/flow.json`: fluxo exportado do STM32CubeMonitor/Node-RED
- `CubeMonitor/`: arquivos relacionados ao STM32CubeMonitor

## Observação

O projeto foi compilado com sucesso. A validação completa da aquisição em tempo real depende da placa STM32 conectada via ST-Link.