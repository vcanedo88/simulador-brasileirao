# Brasileirão 2026: simulações do Canal do Canedo

Três abas, com o mesmo modelo e a mesma simulação:

- **Rebaixamento** ([vcanedo88.github.io/simulador-brasileirao](https://vcanedo88.github.io/simulador-brasileirao/)): quem vai cair, chance de cada clube, quantos pontos bastam e o índice da reta final.
- **Libertadores** ([vcanedo88.github.io/simulador-brasileirao/libertadores.html](https://vcanedo88.github.io/simulador-brasileirao/libertadores.html)): G6, G7, G8 ou G9, a chance de cada clube (fase de grupos e pré) e o índice da reta final.
- **Simulador** ([vcanedo88.github.io/simulador-brasileirao/simulador.html](https://vcanedo88.github.io/simulador-brasileirao/simulador.html)): escolha o resultado (ou o placar) dos jogos que faltam e das finais e veja a chance de cair e de Libertadores mudar na hora. O link guarda as escolhas.

Atualizados depois de cada dia de jogos. Modelo: índice v11 do canal. xG: FotMob (Opta). Tabela: CBF.
Modo vídeo (um bloco por tela, 4:3): acrescente `#video` ao endereço.

## Como rodar localmente

O site é estático: cada aba é um arquivo HTML com os dados, o CSS e o JavaScript embutidos. Não há dependências para instalar nem etapa de build.

Na pasta do projeto, suba um servidor local (precisa do Python 3):

```sh
python3 -m http.server 8000
```

Abra <http://localhost:8000/> (Rebaixamento) ou <http://localhost:8000/simulador.html> (Simulador). Para parar, use `Ctrl+C`. Depois de editar um arquivo, basta recarregar a página.

Também dá para abrir os arquivos `.html` direto no navegador, mas pelo servidor os links entre as abas (como `./`) funcionam como no site publicado. A fonte Poppins vem do Google Fonts, então precisa de internet.
