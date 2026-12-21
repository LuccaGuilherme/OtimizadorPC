# Mapas de BIOS da comunidade

Cada arquivo desta pasta diz **onde fica cada opção** na BIOS de uma placa-mãe, numa versão específica de BIOS.
O Otimizador PC baixa daqui o mapa da sua placa durante o scanner e mostra os caminhos certos no Assistente da BIOS e no celular.

## Como um mapa chega aqui
1. Alguém tira fotos da BIOS pelo celular (Otimizador PC > Conectar celular > aba BIOS > "Não achei").
2. A IA lê as fotos e devolve o mapa; o PC salva em `mapas_bios\`.
3. No Assistente da BIOS, o botão **Compartilhar mapa com a comunidade** abre uma *issue* aqui já preenchida.
4. O dono do repositório confere e coloca a etiqueta **aprovado**. A automação grava o arquivo nesta pasta e atualiza o `index.json`.

Só entram: fabricante, modelo da placa, versão da BIOS, tecla de entrada e os caminhos dos menus. Nada pessoal.

## Formato
```json
{
  "otimizador_mapa": 1,
  "fabricante": "MAXSUN",
  "placa": "MS-Terminator B850M PRO",
  "bios": "B3.01",
  "tecla": "DEL",
  "modo_avancado": "F7",
  "caminhos": { "REBAR": "Advanced > PCI Subsystem Settings > Re-Size BAR Support" }
}
```
Códigos: FLASH, EXPO_XMP, REBAR, ABOVE4G, CSM, SECUREBOOT, PBO, CURVE, SVM, CSTATES, IGPU, PCIE, UCLK, POWERDOWN, MCR, PL, UNDERVOLT.
