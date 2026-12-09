<div align="center">

# ml-clipes-bot

```
$ node bot.js --ref BB11-XXXXX
[ref] 214 SKUs carregados do CSV
[skip] 87 já têm clipe
[up]  MLB•••••••  clip ok   (128/214)
[err] MLB•••••••  anúncio não abriu -> próximo
```

**Bot que sobe clipes de vídeo em massa nos anúncios do Mercado Livre.**

![Node](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white&labelColor=0d1117)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white&labelColor=0d1117)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white&labelColor=0d1117)
![escala](https://img.shields.io/badge/escala-milhares_de_anúncios-39FF14?style=flat-square&labelColor=0d1117)

</div>

---

## `> por quê`

Clipes aumentam a conversão de anúncio, mas subir vídeo um por um em milhares de anúncios é inviável. O bot recebe uma **referência de produto**, encontra todos os anúncios ligados a ela e faz o upload automaticamente.

## `> como funciona`

```
 referência ──► CSV de SKUs ──► para cada anúncio:
                                  ├─ já tem clipe?  -> pula (ja-tem-clips.txt)
                                  ├─ já processado? -> pula (processados.txt)
                                  ├─ abre editor    -> upload do vídeo
                                  └─ falhou?        -> loga em erros.txt e segue
```

- **Resiliente:** quando um anúncio não abre, o bot pula e segue para o próximo. Rodadas longas não morrem por um erro.
- **Retomável:** o estado fica persistido em disco, então dá para parar e continuar de onde parou.
- **Sessão por cookies:** importa os cookies de uma sessão já logada, sem senha no código.
- **Multi-conta segura:** trava de conta-alvo para nunca operar na loja errada.

## `> lore`

O SSD onde o bot vivia **queimou**. O bot foi recriado do zero a partir dos logs e do histórico, mais robusto que o original.

## `> stack`

`Node.js` · `Playwright` · `Axios` · `CSV` · `cookie import`

---

<sub>vitrine · código privado porque opera em conta real de vendedor.</sub>
