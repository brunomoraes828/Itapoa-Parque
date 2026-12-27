# Itapoã Parque · Onde fica o condomínio?

Mapa web gratuito para encontrar qualquer condomínio do **Itapoã Parque (Itapoã, DF)** pelo número, ver sua **Quadra e Conjunto** e traçar a **rota até a portaria**, a pé, de bicicleta, de moto ou de carro. Funciona **offline**, pensado para o celular.

**Acesse:** https://brunomoraes828.github.io/Itapoa-Parque/

| Visão geral | Rota até a portaria | Legenda e fundos |
|---|---|---|
| ![Visão geral do mapa](images/visao-geral.png) | ![Rota ao Condomínio 47](images/rota.png) | ![Legenda e opções de fundo](images/legenda.png) |

## O problema

No Itapoã Parque os condomínios têm um número popular (08 a 76) que **não segue a ordem das quadras**, e o endereço oficial usa Quadra (QD) e Conjunto (CJ), que muita gente confunde. Além disso, a internet no local é ruim. Resultado: moradores, visitantes e entregadores se perdem com frequência.

## A solução

- **Busca por número** do condomínio (ex.: `47`) ou por quadra (ex.: `502`).
- **Ficha** com Quadra e Conjunto de cada condomínio, cores por faixa de quadra (3xx, 4xx, 5xx) e rótulos de quadra no mapa.
- **Rota até a portaria**, com escolha entre **a pé, bicicleta, moto e carro** (cada meio usa só os tipos de via permitidos e tem seu tempo estimado), calculada no próprio aparelho, **sem internet**, a partir da localização por GPS.
- **Iniciar trajeto (navegação ao vivo):** o mapa acompanha o GPS, mostra a próxima curva ("em 40 m, vire à direita"), quanto falta e o tempo estimado, refaz a rota se a pessoa sair do caminho e avisa quando chegou à portaria. Sem voz; a tela precisa ficar acesa.
- **Equipamentos públicos** (saúde, educação, assistência social, lazer e esporte) com ícones e legenda.
- **Fundos opcionais online** (ruas e satélite). Sem internet, volta ao mapa simples salvo no celular.
- **Instalável na tela inicial** (PWA), com selo "Mapa salvo no celular".

## Como foi feito

**Dados**

| Camada | Origem | Tratamento |
|---|---|---|
| Condomínios (68 polígonos) | Vetorização própria no QGIS, com apoio do OpenStreetMap (QuickOSM) | Correção de geometrias, padronização de nomes e remoção de dados pessoais |
| Quadra e Conjunto | GeoPortal DF / SEDUH (camada "Conjunto") | Junção espacial no QGIS ("Associar atributos por localização") |
| Portarias (66) | Levantamento próprio no QGIS | Um ponto por condomínio, ligado pelo nome |
| Ruas (789 trechos) | OpenStreetMap, via QuickOSM | Recorte pelo limite do bairro com buffer |
| Equipamentos públicos (9) | OpenStreetMap, GeoPortal DF e levantamento próprio | Campo de categoria e de fonte, com indicação de confirmado ou não |

A regra de endereçamento (quadras numeradas de sul para norte, conjuntos de oeste para leste) vem do projeto urbanístico **URB/MDE/NGB 057/2013** (Decretos 37.661/2016 e 38.745/2017).

**Aplicação**

- Página única em HTML, CSS e JavaScript, com [Leaflet](https://leafletjs.com/) 1.9.4 embutido localmente.
- Sem mapa-base de imagens por padrão: o fundo é desenhado com as próprias ruas (vetor), por isso funciona offline.
- **Rota:** as ruas viram um grafo (nós e trechos), a posição do usuário e a portaria são encaixadas no trecho mais próximo e o caminho mais curto é calculado com o algoritmo de **Dijkstra**, em JavaScript. Cada trecho recebe uma máscara de modos (a pé, bicicleta, carro/moto), e o Dijkstra roda sobre o grafo do meio escolhido. As vias internas dos condomínios foram excluídas do cálculo para a rota não atravessá-los.
- **Offline:** *service worker* guarda todos os arquivos no aparelho. A fonte Montserrat também é local.
- Dados convertidos de GeoPackage para um único arquivo `data.js` (coordenadas em WGS 84).

## Estrutura

```
index.html          página e lógica do mapa
data.js             condomínios, portarias, equipamentos, limite, ruas e grafo
sw.js               service worker (cache offline)
manifest.json       configurações do app instalável
montserrat.woff2    fonte local
lib/                Leaflet (js e css)
icon-192.png, icon-512.png
```

## Como atualizar os dados

1. Edite as camadas no QGIS (condomínios, portarias, equipamentos ou ruas).
2. Exporte e gere novamente o `data.js`.
3. Aumente o número da versão em `sw.js` (`const V='itapoa-vN'`, aumentando o N a cada atualização) para os celulares baixarem a versão nova.
4. Envie os arquivos ao repositório.

## Limitações conhecidas

- Mapa **colaborativo e em construção**: parte dos dados ainda está em conferência.
- **8 condomínios** (QD 502: 58, 59, 75 e 76; QD 402: 26, 27, 43 e 44) ainda têm rota incompleta, porque as ruas até a portaria não estão conectadas no mapa. Nesses casos o trecho final aparece tracejado.
- **Navegação ao vivo é simples:** avisa curvas e distância, sem voz nem bússola, e depende da precisão do GPS do celular (que pode errar alguns metros dentro dos condomínios).
- **Rotas de bicicleta, moto e carro são estimativas:** o mapa não tem informação de mão única, lombadas ou ruas fechadas, e o tempo usa velocidades médias fixas. Vale sempre seguir a sinalização local.
- **2 polígonos da QD 302** estão sem número ("Sem identificação").
- As ruas planejadas (linha pontilhada) podem ainda não estar abertas ou pavimentadas.
- O tempo de caminhada considera cerca de 80 m/min e é apenas uma estimativa.
- Os fundos online dependem de serviços de terceiros e podem ficar indisponíveis.

## Fontes e créditos

- © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright) (licença ODbL): ruas e alguns equipamentos.
- [GeoPortal DF](https://www.geoportal.seduh.df.gov.br/) / SEDUH: quadras e conjuntos.
- Fundos opcionais, só para visualização: mapa de ruas do OpenStreetMap e imagens de satélite © Esri, Maxar, Earthstar Geographics. Nenhum dado foi desenhado a partir de imagens do Google.
- Leaflet (licença BSD-2) e fonte Montserrat (licença OFL).

## Sobre o uso de IA

Eu defini o problema, coletei e vetorizei os dados no QGIS, fiz a validação em campo e revisei o resultado. Usei o **Claude (Anthropic)** como apoio para programar a interface web e o cálculo de rotas, sempre com minha orientação e revisão.

## Sugestões e correções

Achou algo errado ou faltando? Escreva para **brunomoraes98_@outlook.com** ou abra uma *issue* neste repositório.

## Autor

**Bruno Moraes** · Cientista Ambiental (UnB) · geoprocessamento e WebGIS
GitHub: [@brunomoraes828](https://github.com/brunomoraes828)

---

*Os dados aqui reunidos incluem informações derivadas do OpenStreetMap e devem ser reutilizados mantendo a atribuição e a licença ODbL. Defina a licença do código antes de divulgar o repositório (por exemplo, MIT).*
