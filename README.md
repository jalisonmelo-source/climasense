# ClimaSense

Painel ao vivo: https://jalisonmelo-source.github.io/climasense/

Painel web de monitoramento climático em tempo real para estações de baixo custo (ESP32 + ThingSpeak).

## O que tem

- Leitura atual a cada 20 s, com status ao vivo/offline
- Temperatura, umidade, ponto de orvalho (Magnus), sensação térmica (índice de calor NOAA), conforto (Thom), umidade absoluta, déficit de pressão de vapor, pressão com tendência de 3 h, chuva e bateria
- Gráficos de 24 h, 7 dias e 30 dias (médias do próprio ThingSpeak)
- Calendário térmico dia × hora dos últimos 30 dias
- Mapa com as estações e interpolação IDW da temperatura quando há duas ou mais estações
- Alertas (calor, ar seco, queda de pressão, chuva, bateria, estação offline)
- Controle de qualidade (valores fora da faixa física e saltos bruscos)
- Exportação em CSV (separador `;` e vírgula decimal, abre direto no Excel em português)
- Modo escola, com explicações simples de cada variável

## Arquivos

- `index.html`: o app inteiro, num arquivo só
- O firmware do ESP32 é distribuído à parte (contém Wi-Fi e chave de escrita, por isso não fica no repositório)

## Colocar no ar (grátis, pelo GitHub Pages)

1. Crie uma conta em github.com e um repositório público chamado `climasense`.
2. Em **Add file > Upload files**, envie o `index.html`.
3. Em **Settings > Pages**, escolha a branch `main` e a pasta `/ (root)`, e salve.
4. Em um ou dois minutos o painel fica em `https://SEU_USUARIO.github.io/climasense/`.

Também funciona abrindo o `index.html` direto no navegador do computador.

## Configurar

Tudo fica no bloco `CONFIG`, no início do script, dentro do `index.html`:

- `canal`: número do canal do ThingSpeak.
- `chaveLeitura`: só se o canal for privado.
- `campos`: qual field é cada variável. Hoje o canal tem só field1 (temperatura) e field2 (umidade); os cards de pressão, chuva e bateria aparecem sozinhos quando esses campos começarem a receber dados.
- `estacoes`: a lista das estações para o mapa. Para incluir uma escola, adicione `{ nome: 'Escola X', lat: -8.28, lon: -35.97, canal: 1234567 }`. **Confira as coordenadas da Serra dos Cavalos**, que estão aproximadas.
- `alertas`: limites de cada alerta.
- `metadados`: textos da seção "Sobre a estação".
- `camadaLST`: para pôr a temperatura de superfície do Landsat-9 como fundo do mapa, exporte um PNG colorido do QGIS/GEE e informe `{ url: 'lst.png', limites: [[latS, lonO], [latN, lonL]] }`, enviando o PNG junto ao `index.html`.

> Observação: com só uma estação ainda não há o que interpolar. A opção "Pontos de exemplo" do mapa usa pontos fictícios em Caruaru apenas para demonstrar como o mapa fica com uma rede.

## Firmware

Ajuste Wi-Fi, chave de escrita e pinos no início do `.ino`. No ThingSpeak, ative os campos 3, 4 e 5 em *Channel Settings*. O plano gratuito aceita envios a cada 15 s no mínimo e tem limite anual de mensagens; 60 s costuma bastar para pesquisa e economiza bateria.

## Alertas no celular (opcional)

O ThingSpeak tem **React** + **ThingHTTP**: dá para disparar uma mensagem para um bot do Telegram quando, por exemplo, `field1 > 34`, sem servidor próprio.
