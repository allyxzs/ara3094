# ARA 3094 — Fantasy Guide · Magic Mirrors

![Banner](banner.svg)

> A local-first, trilingual (EN/PT/ES) guide for stepping through the glass: thresholds, etiquette, and safe returns. Tudo local, sin servidores.

## English

### What ARA 3094 is
ARA 3094 is the **Fantasy Guide** of the Magic Mirrors collection: a single-file, offline-first agent page that treats every mirror as a border crossing and teaches you to travel it well. Where the Dreamer sleeps, the Storyteller narrates, the Cartographer maps, and the Chronicler records, the Guide walks beside you — preparing the crossing, naming the customs on the other side, and making sure you come back with your name spelled the same way. Everything you write stays in your browser's local storage; nothing is sent anywhere. Embedded facts, items, glossary terms, and a short quiz ship in English, Portuguese, and Spanish, because a good guide speaks the traveler's language on both sides of the glass.

### Getting started (five steps)
1. **Open the page.** Open `index.html` locally or visit the GitHub Pages site — no account, no install, no build step.
2. **Pick your language.** Use the EN / PT / ES switcher; the whole interface, including facts and quiz, changes at once.
3. **Choose your threshold.** Name the mirror you will cross (the wardrobe glass, the lake at dawn, the black phone screen) and note its frame: frames are doorposts, and doorposts have rules.
4. **Pack three things.** A name you answer to, a small true memory as ballast, and a return phrase you can say backwards. Log them in the page before you step through.
5. **Cross, wander, return.** Keep each excursion short at first. On return, write three lines: what changed, what followed you, what you left behind on purpose.

### The guide's techniques
- **Threshold etiquette.** Knock twice on the frame, never on the glass. Announce yourself by epithet, not by full name — the other side collects full names the way customs collects stamps.
- **Left-right discipline.** Through the glass, left and right trade places. Tie a thread on your true left wrist before crossing so your body remembers what the reflection forgets.
- **The three-glance rule.** First glance: the room. Second glance: what is different. Third glance: what is looking back. Never take a fourth glance on a first visit.
- **Bargain in specifics.** If a mirror-keeper offers a trade, price it in exact things ("one Tuesday afternoon", "the smell of rain in 2019"), never in open-ended favors.
- **Anchor objects.** Carry one object that exists on both sides — a coin, a key, a written word. If the anchor changes, turn back; the crossing has drifted.
- **Return before the light changes.** Dusk and dawn are shift changes on the other side. Cross back while the light you left in still holds.

### Privacy: local-first
ARA 3094 makes no network requests: no analytics, no fetched fonts, no API calls. Your crossings, packing lists, and return notes live in `localStorage` on your device. Clearing site data erases them, so copy important entries into your own notes. Because everything is local, the page works fully offline — a guide that needs a signal is no guide at all.

### Troubleshooting
- **Entries disappeared:** the browser cleared site data, or you switched browsers/devices — local storage does not sync. Keep a text backup of entries you care about.
- **Language mix-up:** switch EN/PT/ES again; embedded content is fully trilingual, so any leftover string means a stale cached page — hard-refresh.
- **Quiz or facts look wrong:** run `node tests/run.mjs` in the repository; it verifies embedded content counts and trilingual parity.

## Português

### O que é o ARA 3094
O ARA 3094 é o **Guia de Fantasia** da coleção Magic Mirrors: uma página-agente de arquivo único, offline-first, que trata cada espelho como uma travessia de fronteira e ensina você a fazê-la bem. Onde o Sonhador dorme, o Contador narra, o Cartógrafo mapeia e o Cronista registra, o Guia caminha ao seu lado — preparando a travessia, nomeando os costumes do outro lado e garantindo que você volte com o nome grafado do mesmo jeito. Tudo o que você escreve fica no armazenamento local do navegador; nada é enviado a lugar algum. Fatos, itens, termos de glossário e um quiz curto embutidos vêm em inglês, português e espanhol, porque um bom guia fala o idioma do viajante dos dois lados do vidro.

### Primeiros passos (cinco passos)
1. **Abra a página.** Abra o `index.html` localmente ou visite o site do GitHub Pages — sem conta, sem instalação, sem build.
2. **Escolha o idioma.** Use o seletor EN / PT / ES; toda a interface, incluindo fatos e quiz, muda de uma vez.
3. **Escolha seu limiar.** Nomeie o espelho que você vai atravessar (o vidro do guarda-roupa, o lago ao amanhecer, a tela preta do celular) e anote a moldura: molduras são batentes, e batentes têm regras.
4. **Leve três coisas.** Um nome ao qual você responde, uma pequena memória verdadeira como lastro e uma frase de retorno que você consiga dizer de trás para frente. Registre-as na página antes de atravessar.
5. **Atravesse, vagueie, volte.** Mantenha cada excursão curta no começo. Ao voltar, escreva três linhas: o que mudou, o que seguiu você, o que você deixou para trás de propósito.

### Técnicas do guia
- **Etiqueta do limiar.** Bata duas vezes na moldura, nunca no vidro. Anuncie-se pelo epíteto, não pelo nome completo — o outro lado coleciona nomes completos como a alfândega coleciona carimbos.
- **Disciplina esquerda-direita.** Através do vidro, esquerda e direita trocam de lugar. Amarre um fio no pulso esquerdo verdadeiro antes de atravessar, para o corpo lembrar o que o reflexo esquece.
- **A regra dos três olhares.** Primeiro olhar: o cômodo. Segundo olhar: o que está diferente. Terceiro olhar: o que está olhando de volta. Nunca dê um quarto olhar na primeira visita.
- **Negocie em especificidades.** Se um guardião de espelho oferecer uma troca, precifique em coisas exatas ("uma tarde de terça-feira", "o cheiro da chuva em 2019"), nunca em favores abertos.
- **Objetos-âncora.** Carregue um objeto que exista dos dois lados — uma moeda, uma chave, uma palavra escrita. Se a âncora mudar, volte; a travessia derivou.
- **Volte antes de a luz mudar.** Entardecer e amanhecer são trocas de turno do outro lado. Atravesse de volta enquanto a luz em que você partiu ainda se mantém.

### Privacidade: local-first
O ARA 3094 não faz requisições de rede: sem analytics, sem fontes buscadas, sem chamadas de API. Suas travessias, listas de bagagem e notas de retorno vivem no `localStorage` do seu aparelho. Limpar os dados do site as apaga, então copie as entradas importantes para suas próprias notas. Como tudo é local, a página funciona totalmente offline — um guia que precisa de sinal não é guia nenhum.

### Solução de problemas
- **Entradas sumiram:** o navegador limpou os dados do site, ou você trocou de navegador/aparelho — o armazenamento local não sincroniza. Mantenha uma cópia em texto das entradas importantes.
- **Mistura de idiomas:** troque EN/PT/ES de novo; o conteúdo embutido é totalmente trilíngue, então qualquer texto restante indica página em cache — recarregue forçando.
- **Quiz ou fatos parecem errados:** rode `node tests/run.mjs` no repositório; ele verifica as contagens do conteúdo embutido e a paridade trilíngue.

## Español

### Qué es ARA 3094
ARA 3094 es el **Guía de Fantasía** de la colección Magic Mirrors: una página-agente de un solo archivo, offline-first, que trata cada espejo como un cruce de frontera y te enseña a hacerlo bien. Donde el Soñador duerme, el Narrador cuenta, el Cartógrafo mapea y el Cronista registra, el Guía camina a tu lado: prepara el cruce, nombra las costumbres del otro lado y se asegura de que vuelvas con tu nombre escrito igual. Todo lo que escribes queda en el almacenamiento local de tu navegador; nada se envía a ningún lado. Los datos, objetos, términos de glosario y un cuestionario breve integrados vienen en inglés, portugués y español, porque un buen guía habla el idioma del viajero a ambos lados del vidrio.

### Primeros pasos (cinco pasos)
1. **Abre la página.** Abre `index.html` localmente o visita el sitio de GitHub Pages: sin cuenta, sin instalación, sin compilación.
2. **Elige el idioma.** Usa el selector EN / PT / ES; toda la interfaz, incluidos datos y cuestionario, cambia de una vez.
3. **Elige tu umbral.** Nombra el espejo que vas a cruzar (el vidrio del armario, el lago al amanecer, la pantalla negra del teléfono) y anota su marco: los marcos son jambas, y las jambas tienen reglas.
4. **Lleva tres cosas.** Un nombre al que respondas, un pequeño recuerdo verdadero como lastre y una frase de regreso que puedas decir al revés. Regístralas en la página antes de cruzar.
5. **Cruza, deambula, regresa.** Mantén cada excursión corta al principio. Al volver, escribe tres líneas: qué cambió, qué te siguió, qué dejaste atrás a propósito.

### Técnicas del guía
- **Etiqueta del umbral.** Golpea dos veces el marco, nunca el vidrio. Anúnciate por tu epíteto, no por tu nombre completo: el otro lado colecciona nombres completos como la aduana colecciona sellos.
- **Disciplina izquierda-derecha.** A través del vidrio, izquierda y derecha intercambian lugares. Átate un hilo en la muñeca izquierda verdadera antes de cruzar, para que el cuerpo recuerde lo que el reflejo olvida.
- **La regla de las tres miradas.** Primera mirada: la habitación. Segunda mirada: qué es diferente. Tercera mirada: qué te está mirando. Nunca des una cuarta mirada en la primera visita.
- **Negocia en especificidades.** Si un guardián de espejo ofrece un trato, ponle precio en cosas exactas ("una tarde de martes", "el olor de la lluvia en 2019"), nunca en favores abiertos.
- **Objetos ancla.** Lleva un objeto que exista a ambos lados: una moneda, una llave, una palabra escrita. Si el ancla cambia, regresa; el cruce se ha desviado.
- **Regresa antes de que cambie la luz.** El anochecer y el amanecer son cambios de turno del otro lado. Cruza de vuelta mientras la luz en la que partiste aún se mantenga.

### Privacidad: local-first
ARA 3094 no hace peticiones de red: sin analíticas, sin fuentes descargadas, sin llamadas a APIs. Tus cruces, listas de equipaje y notas de regreso viven en el `localStorage` de tu dispositivo. Borrar los datos del sitio los elimina, así que copia las entradas importantes a tus propias notas. Como todo es local, la página funciona totalmente sin conexión: un guía que necesita señal no es ningún guía.

### Solución de problemas
- **Las entradas desaparecieron:** el navegador borró los datos del sitio, o cambiaste de navegador/dispositivo: el almacenamiento local no se sincroniza. Guarda una copia en texto de las entradas importantes.
- **Mezcla de idiomas:** cambia EN/PT/ES otra vez; el contenido integrado es totalmente trilingüe, así que cualquier texto restante indica una página en caché: recarga forzando.
- **El cuestionario o los datos parecen erróneos:** ejecuta `node tests/run.mjs` en el repositorio; verifica los conteos del contenido integrado y la paridad trilingüe.
