# ZB2 Map Editor

Editor de mapas para o Zumbi Blocks 2 (mod **ZB2MapLoader**): terreno, pintura do chão, ruas, muretas,
paredes, lajes, telhados, lagos, nascimento dos jogadores, objetos e casas prontas do jogo.

**Abrir:** https://rdznn017.github.io/zb2-map-editor/

## Como usar

1. No jogo, dentro de uma partida normal, aperte **F8** (janela do ZB2 Map Loader) → **Exportar assets do jogo**.
2. No site, clique em **Carregar assets do jogo** e escolha a pasta `Documentos\ZB2MapEditor\AssetPack`.
   Os arquivos são lidos só no seu navegador — nada é enviado para a internet.
   Depois da primeira vez eles ficam guardados no próprio navegador e abrem sozinhos
   (use **Atualizar assets** quando exportar de novo pelo jogo).
3. Monte o mapa e clique em **Salvar**: o `.json` vai para a pasta de Downloads.
4. Abra o menu do mod no jogo: ele copia sozinho o mapa de Downloads para a pasta `Maps` (aparece em **Mapas Salvos**).

## Construir mais rápido

- **Casa**, **Bloco** e **Escada**: arraste no mapa. A casa sai com porta, janelas, piso e telhado; a escada calcula os degraus.
- **Pedras**: segure e passe o mouse para espalhar pedras; `Shift` apaga só as pedras. **Pedra 3D** tem três estilos (lascada, arredondada, com musgo) e tamanho de pedrinha a pedra grande. Quem cria a partida precisa do plugin ZB2PedrasSemColisao 1.1 (sem ele, elas aparecem como blocos); quem tem o plugin não esbarra nelas. **Só visual** (cinza, baixinha) não tem colisão para ninguém e não precisa de plugin.
- **Porta/janela**: clique numa parede pronta para abrir o vão.
- **Selecionar** pega qualquer coisa: arraste para mover, `Ctrl+clique` ou arrastar no vazio para pegar vários,
  `Ctrl+C`/`V`/`D` para copiar, setas e `Page Up/Down` para ajustar. Os números ficam no painel à direita.
- **Guardar modelo** salva a seleção em *Meus modelos* (neste navegador) para usar em outros mapas.
- **Verificar mapa** acha faces que piscam (e corrige), áreas acima do limite de vértices do jogo, nascimentos ruins e objetos perdidos.
- **Noite** (`N`) mostra o mapa com lanterna.
- O mapa é guardado sozinho no navegador a cada 10 segundos; ao voltar, o editor pergunta se quer continuar.

Da segunda vez em diante os modelos abrem sozinhos (ficam guardados no navegador).
Com o **ZB2-Map-Editor.exe** o site abre com os assets do computador e o mapa é salvo direto na pasta do jogo.

Os modelos do jogo **não** fazem parte deste repositório: cada pessoa usa o AssetPack exportado do próprio jogo
(uso pessoal).
