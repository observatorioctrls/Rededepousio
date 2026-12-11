# Rede de Pousio

**Uma obra de Isabela Guilhen** · licença [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br)

Rede de Pousio é uma obra digital interativa: uma rede social cujas regras são leis ecológicas em vez de metas de engajamento. Ela começa como um aplicativo de vídeos curtos, com rolagem infinita, e termina num campo onde cada texto é uma planta, que só cresce se for lido devagar. É um teste de paciência e uma crítica aos feeds que nunca param.

![Capa: a tela do celular com o app "feito pra você"](docs/capturas/c8-00-tela-do-celular.jpg)

## Como abrir

Não é preciso instalar nada: a obra é um único arquivo HTML.

- **No computador:** baixe ou clone o repositório e abra o `index.html` num navegador atualizado (Chrome, Edge, Firefox ou Safari). Use um computador, porque a versão para celular ainda não foi adaptada.
- **No GitHub Pages:** em *Settings → Pages*, escolha publicar a partir da branch `main`, pasta `/ (root)`. A obra fica num endereço como `https://SEU-USUARIO.github.io/rede-de-pousio/`.
- **Modo ensaio:** acrescente `#ensaio` no fim do endereço (`index.html#ensaio`) para o tempo correr mais rápido, útil para testar ou apresentar.

As fontes (Caveat, EB Garamond e Space Grotesk) vêm do Google Fonts. Sem internet a obra funciona, mas com fontes genéricas.

## O percurso

1. **A capa.** Uma tela de celular. A pessoa toca no app "feito pra você" e escolhe se quer som.
2. **O feed.** Um feed de fotos que se rola com a mão. A cada card a imagem apodrece mais: manchas úmidas, rachaduras que se ramificam, grãos de terra, até o último card virar solo com uma semente.
3. **A descida.** A semente cai na terra. Uma cena mostra a monocultura, o pousio e a diversidade.
4. **O campo.** Começa com uma única planta. Ler um texto até o fim faz nascer um broto novo, até 15 canteiros, cada um com um trecho fixo de um autor real. As palavras brotam no ritmo de uma leitura calma.
   - Sair de um texto antes do fim deixa uma pegada; a pressa racha a terra.
   - O que ninguém lê murcha. Um fungo (um pequeno cogumelo) sai da toca e vem comer as plantas murchas, palavra por palavra. Ler a planta murcha até o fim antes que ele chegue a salva: ela ganha uma flor dourada e a terra em volta se cura.
   - O caderno de campo, à esquerda, mostra o ciclo e tem um espaço livre para as anotações da pessoa.
   - Quanto mais a rede é usada, mais rápido passam as estações. Em no máximo 6 minutos, a terra entra em pousio.
5. **O pousio e a união.** Depois do descanso, todas as plantas se juntam numa tela roxa: "tudo o que você cultivou cabe numa tela só."
6. **O final.** Essa tela vira um feed que rola sozinho e não se deixa controlar. A única saída é ficar parado 15 segundos, que revela a frase de Oscar Wilde: "Não fazer nada é a coisa mais difícil do mundo, a mais difícil e a mais intelectual."

| | |
|---|---|
| ![Feed apodrecendo](docs/capturas/c10-00-apodrecer-organico.png) | ![Fungo comendo palavras](docs/capturas/c5-01-fungo-comendo.jpg) |
| ![Caderno de campo](docs/capturas/c11-00-caderno-uma-pagina.png) | ![Final com Wilde](docs/capturas/c6-02-final-wilde.jpg) |

## Estrutura do repositório

```
index.html        a obra, versão atual (ciclo 11)
LICENSE           licença CC BY-NC-SA 4.0
img/              fotos dos cards do feed
docs/
  PROCESSO.md     diário de desenvolvimento, ciclo a ciclo
  ideia-original.pdf
  capturas/       imagens de cada etapa
historico/        todas as versões anteriores, cada uma rodável sozinha
```

As pastas em `historico/` seguem a ordem do processo, da primeira simulação (`01-fase-0-ciclo-do-post`) até a versão atual (`09-ciclo-11-anotacoes-livres`). A versão `02-fases-0-a-6-rede-compartilhada` foi pensada para uma rede compartilhada entre visitantes; aberta localmente, ela funciona só no navegador de quem abre, e `rede-simulada.html` simula a rede com dados de mentira.

## Ajustar os tempos

As "leis da terra" ficam no objeto `LEI`, no começo do script do `index.html` (valores em segundos):

```js
const LEI={
  BROTO:150*K,     // broto nunca lido começa a murchar
  FLOR:110*K,      // flor sem nova leitura começa a murchar
  PALAVRA:.42,     // segundos por palavra numa leitura calma
  FUNGO_VEL:38,    // px por segundo: o fungo também é lento
  COMER:26*K,      // tempo que o fungo leva para comer uma planta
  SEASON:75*K,     // unidades por estação (4 estações até o pousio)
  PASSIVE:1.2,     // 1 unidade a cada 1,2 s: o pousio chega em 6 min no máximo
  LEITURA:6,       // unidades por texto lido até o fim
  POUSIO:30        // segundos de pousio
};
```

`K` vale 1 no modo normal e 0,35 no modo ensaio. Os textos de cada canteiro ficam na lista `BANCO`, logo abaixo.

## Tecnologia

HTML, CSS e JavaScript puros, sem frameworks nem etapa de build. As plantas são desenhadas por código num `<canvas>`, com traço de gravura e crescimento generativo. O apodrecimento do feed também é gerado no canvas. Os sons são sintetizados no navegador com a Web Audio API.

O código foi construído por vibe coding, em conversa com o Claude (Anthropic), ao longo dos ciclos registrados em `docs/PROCESSO.md`.

## Créditos

- **Concepção:** Isabela Guilhen.
- **Textos:** trechos de Oscar Wilde, James Joyce, Antoine de Saint-Exupéry, Byung-Chul Han, Blaise Pascal, Sêneca, Henry David Thoreau, Simone Weil, Nicholas Carr e Rainer Maria Rilke, em tradução ou paráfrase. Os direitos dos trechos pertencem aos autores, tradutores e editoras.
- **Fotos dos cards:** [Unsplash](https://unsplash.com), de Giuseppe Famiani, Akshar Dave, Jonny Gios, Igor Omilaev, Nicolás Flor, Lorin Both, Erik Odiin, Iuliia Pilipeichenko, Francisco Gonzalez e Mark Olsen, sob a [Licença Unsplash](https://unsplash.com/license).
- **Fontes:** Caveat, EB Garamond e Space Grotesk (Google Fonts, SIL Open Font License).

## Licença

[![CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br)

Rede de Pousio, de Isabela Guilhen, está licenciada sob a [Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br).

Você pode copiar, redistribuir e adaptar a obra, desde que dê o crédito à autora, não a use para fins comerciais e compartilhe as adaptações sob a mesma licença. A licença não cobre o conteúdo de terceiros listado em *Créditos* (trechos de autores, fotos e fontes), que segue com seus próprios direitos. Detalhes no arquivo [`LICENSE`](LICENSE).
