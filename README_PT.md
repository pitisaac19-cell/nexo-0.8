# NEXO v0.8 FINAL

Esta versão mantém a URL do Worker existente e amplia o NEXO com acessórios visuais, modos rápidos, sons e gestos extras. Também corrige o caso em que o modelo principal usa todo o limite de tokens em raciocínio e termina sem produzir texto visível.

## O que mudou

- **Respostas de IA mais confiáveis:** Gemma 4 agora roda com `chat_template_kwargs.enable_thinking=false`, opção recomendada no exemplo oficial atual da Cloudflare para executar Gemma 4 sem consumir o limite de saída em raciocínio interno. A resposta tem limite maior, extração compatível com diferentes formatos e segunda tentativa via GLM-4.7-Flash se o primeiro modelo não entregar texto.
- **IA de emoções:** variedade ampliada de humores e ações. Se a IA de emoções falhar, o site continua com reações locais.
- **Personalização:** chapéu/boné/cartola/coroa/festa/mágico e óculos redondos/escuros/pixel/coração. As escolhas são salvas no navegador.
- **Gestos adicionais:** mantém os gestos padrão do MediaPipe e acrescenta estimativas locais de pinça, três dedos e gesto de rock usando landmarks da mão. A classificação pode variar com iluminação, posição e enquadramento.
- **Novos sons:** sequências sintetizadas localmente no navegador para aceno, riso, ideia, erro, vitória, câmera, acessórios, mágica, rock, relaxamento, foco, memória e festa.
- **Novos modos:** festa, espaço, relaxar, foco, fofura e aleatório. Também há modo detetive por comando de voz/texto.
- **Novo jogo:** memória relâmpago com sequência de quatro números.
- **Novas animações:** aceno, boing, wiggle, flutuar, esconde-esconde, explosão de corações, aceno de cabeça e giro.

## Atualização do site (GitHub Pages)

1. Extraia o ZIP.
2. Abra a pasta `NEXO_V0.8_FINAL`.
3. Envie os arquivos `index.html`, `app.js`, `styles.css` e `README_PT.md` para a raiz do repositório GitHub Pages, substituindo os anteriores.
4. Faça **Commit changes**.
5. Reabra o site e atualize com `Ctrl + F5` no computador. No Android, feche e abra o site novamente.

## Atualização do Worker (necessária para corrigir a IA que às vezes não devolve texto)

1. Abra Cloudflare → Workers & Pages → seu Worker existente.
2. Clique em **Edit Code**.
3. Abra `servidor-cloudflare/worker.js` deste pacote no Bloco de Notas.
4. Copie todo o conteúdo e substitua todo o código do editor.
5. Clique em **Deploy**.

**Não crie outro Worker.** Mantenha o vínculo Workers AI com nome `AI`, a variável `ALLOWED_ORIGIN` e o mesmo endereço `workers.dev` já configurado. O código chama Gemma 4 com raciocínio interno desativado e usa GLM-4.7-Flash como segunda tentativa quando a resposta principal vier vazia.

## Comandos novos

- `modo festa`, `modo astronauta`, `modo cinema`, `modo foco`, `modo fofura`, `modo aleatório`, `modo detetive`.
- `jogo da memória` ou `desafio de memória`.
- `coloca boné`, `coloca cartola`, `coloca coroa`, `coloca óculos`, `tira chapéu`, `tira óculos`.
- `animação aleatória`.

Também é possível abrir o painel deslizando de cima para baixo e escolher os acessórios e modos nos botões.

## Privacidade e limites

- A câmera só é usada após ativação manual; a análise dos gestos ocorre no dispositivo. O NEXO envia para o Worker apenas o rótulo do gesto, não o vídeo.
- A escuta do microfone é iniciada manualmente e interrompida pelo botão de silenciar. O navegador pode interromper reconhecimento ou desligá-lo quando a página vai para segundo plano.
- Chapéus e óculos são sobreposições visuais, não objetos físicos.
- O sistema de IA usa Workers AI na nuvem; a disponibilidade e os custos dependem do plano e do consumo da conta Cloudflare. Revise os limites e a cobrança com um responsável.

## Verificação

Os arquivos JavaScript foram verificados por parser. As rotas `/health`, `/chat` e `/emotion` foram verificadas por testes simulados locais. A chamada real aos modelos depende da conta Cloudflare, do vínculo `AI` e da disponibilidade dos modelos.
