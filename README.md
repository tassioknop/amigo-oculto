# 🎁 Amigo Oculto

Sorteio de amigo oculto (ou amigo secreto) grátis, sem cadastro e sem servidor. O sorteio roda no navegador de quem organiza e nada fica guardado em servidor.

**Use agora:** https://tassioknop.github.io/amigo-oculto/

## Como funciona

1. Quem organiza cadastra os participantes e, se quiser, as restrições ("Ana e Bruno não se tiram").
2. O sorteio acontece no próprio navegador. Os resultados **nunca aparecem na tela** de quem organiza.
3. Cada pessoa descobre quem tirou de um destes jeitos:
   - **Link individual**, mandado pelo WhatsApp, copiado ou compartilhado. A pessoa abre o link, toca no presente e vê o nome.
   - **Passar o celular**: com todo mundo junto, cada um toca no próprio nome e vê o resultado.

## Funcionalidades

- Restrições de quem não pode tirar quem, num sentido só ou nos dois
- **Círculo único** (ligado por padrão): todo mundo numa corrente só, ideal para a revelação em que quem recebe o presente entrega o próximo. Desligado, o sorteio pode formar vários círculos menores, sempre sem deixar ninguém de fora.
- Vários sorteios salvos ao mesmo tempo (família, trabalho, amigos...)
- Controle de quem já recebeu o link e de quem já viu o resultado
- Conferência do sorteio sem revelar os pares (todo mundo dá e recebe uma vez, restrições respeitadas e, com círculo único, que a corrente passa por todos), e opção de ver todos os pares na ordem da corrente depois de uma confirmação
- Baixar os resultados num arquivo CSV (abre no Google Sheets, no Excel ou no celular) para conferir na hora da troca, também depois de uma confirmação
- Botão para indicar o site a amigos, que manda só o endereço do site e nunca um link de resultado
- Se as restrições tornarem o sorteio impossível, o site avisa na hora em vez de travar
- Valor do presente com mínimo e máximo, em reais (R$) ou dólares canadenses (CA$)
- Tema opcional (ex.: livros, algo feito à mão)
- Valor, tema, data e local mostrados junto com o resultado
- Visual natalino com neve, pisca-pisca e confete, respeitando a opção de reduzir animações

## Privacidade

- **Não existe servidor nem banco de dados.** O site é um único arquivo HTML estático.
- **O resultado vai dentro do próprio link**, depois do `#`. O navegador nunca envia essa parte para o servidor que hospeda a página, então nem o GitHub fica sabendo quem tirou quem.
- **O sorteio fica salvo só no navegador de quem organiza** (`localStorage`), para dar para reenviar o link de quem perder. Se os dados do navegador forem apagados, os links já enviados continuam funcionando, mas não dá mais para reenviá-los.
- A página bloqueia, por Content Security Policy, scripts e recursos de outros sites e requisições de rede feitas pelo código. Todo texto digitado (ou vindo de um link) é exibido como texto, nunca como HTML.
- Sem anúncios, sem analytics, sem cookies.
- **O botão do WhatsApp** passa a mensagem (com o link) para o WhatsApp, como qualquer mensagem enviada por lá. Os botões "Copiar" e "Compartilhar" não passam por nenhum site.
- **O arquivo de resultados** baixado fica no seu aparelho e mostra todos os pares: guarde com cuidado.

### O que o site não promete

O link **não é criptografado**: quem tiver o link consegue ver o resultado, e é justamente assim que ele funciona. O sigilo depende de cada link ir só para a pessoa certa. Tecnicamente, quem organiza pode abrir os links dos outros. Sem um servidor, não tem como impedir isso.

O `localStorage` é compartilhado por todos os sites do mesmo endereço de origem. Se você publicar uma cópia em `seu-usuario.github.io/...`, outros sites que você publicar no mesmo `seu-usuario.github.io` conseguem ler os sorteios salvos. Para isolar, use um domínio ou subdomínio só para este site.

## Rodar localmente

É só abrir o `index.html` no navegador. O sorteio e o modo "passar o celular" funcionam direto do arquivo, mas os links só abrem para outras pessoas quando a página está publicada num site.

Para testar com um servidor local:

```bash
python3 -m http.server 8765
```

E abra http://localhost:8765.

## Publicar a sua própria cópia

Como é um arquivo estático, funciona em qualquer hospedagem: GitHub Pages, Cloudflare Pages, Netlify etc. No GitHub, faça um fork deste repositório e ative o Pages em **Settings -> Pages**, usando a branch `main`.

## Licença

[MIT](LICENSE)
