# ê°Å¸âÂê¯Â¸Â HOLO MêÂ£os ê¢â¬â controle a tela com as mêÂ£os, em portuguêÂªs

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![HOLO MêÂ£os](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

Camada ARCKHê em cima do **HOLO** (Zubair Trabzada, AI Workshop): um "deck" que roda no
navegador e transforma a sua webcam em interface ê¢â¬â vocêÂª belisca um cartêÂ£o no ar, arrasta,
arremessa, junta duas mêÂ£os pra dar zoom, e faz o sinal de paz pra arrumar tudo de volta.

Nada vai pra nuvem: o rastreamento de mêÂ£o êÂ© o **MediaPipe do Google rodando dentro da
prêÂ³pria pêÂ¡gina**, e os quadros da cêÂ¢mera nêÂ£o saem da sua mêÂ¡quina. Sem API key, sem conta.

> **Este repositêÂ³rio NêÆO êÂ© o projeto original.** O cêÂ³digo do HOLO êÂ© do Zubair Trabzada,
> MIT, e mora em **https://github.com/zubair-trabzada/holo-gestures**. Aqui ficam:
> a **anêÂ¡lise** do que dêÂ¡ pra fazer com isso no ARCKHê ([ANALISE.md](ANALISE.md)), as
> **evidêÂªncias** de que roda no Linux, e a **adaptaêÂ§êÂ£o em PT-BR**.

## Rodar em 2 minutos

```bash
bash scripts/baixar-upstream.sh     # clona o repo oficial em upstream/
python3 scripts/aplicar-ptbr.py     # aplica a camada PT-BR + notas do ARCKHê
cd upstream && python3 server.py    # sêÂ³ a biblioteca padrêÂ£o do Python 3
```

Abra `http://localhost:4890` no Chrome e libere a cêÂ¢mera. Sem cêÂ¢mera? Use
`http://localhost:4890/?sim=1` (mêÂ£os sintêÂ©ticas) ê¢â¬â o mouse tambêÂ©m funciona em tudo.

## Testado aqui (21/09/2026, Linux ê¢â¬â spark-922b)

| Item | Resultado |
|---|---|
| `python3 server.py` | ê¢Åâ¦ sobe na porta 4890, sêÂ³ stdlib |
| `GET /`, `/api/notes`, `/api/props` | ê¢Åâ¦ 200 (pêÂ¡gina 88 KB, notas e 2 modelos 3D) |
| PêÂ¡gina carrega orbes + modelos 3D | ê¢Åâ¦ deck montado, sem erro de JS |
| Bateria interna `?probe=1` (Chromium headless) | ê¢Å¡Â ê¯Â¸Â passou **26/26** uma vez e depois ficou parando em **2/4** ê¢â¬â **tambêÂ©m no cêÂ³digo original**, sem o nosso patch. êâ° o teste tocando o cartêÂ£o antes de a cêÂ¢mera mapear a tela em navegador sem interface; nêÂ£o êÂ© regressêÂ£o da traduêÂ§êÂ£o |

A documentaêÂ§êÂ£o original fala
em Mac/Windows; **roda no Linux sem mudar uma linha**.

## Os gestos

| FaêÂ§a isso | Acontece isso |
|---|---|
| Beliscar um cartêÂ£o (polegar encosta no dedo) | pega, arrasta e arremessa com inêÂ©rcia |
| Belisco rêÂ¡pido (toque) | abre a pasta-orbe / abre a nota |
| Arremessar pra fora da tela | a nota some (volta reabrindo a orbe) |
| Dois beliscos afastando/juntando | zoom; torcendo as mêÂ£os, gira a cena |
| Esticar um cartêÂ£o com duas mêÂ£os | grande = abre o leitor; amassado = a voz lêÂª o resumo |
| Sinal de paz ê¢ÅÅ mantido | **desfaz qualquer bagunêÂ§a** ê¢â¬â o gesto pra decorar |
| Tecla `F` | efeitos: repulsor, puxêÂ£o, desenho, palma, arrumar em grade |
| Tecla `J` | modo JARVIS: fica dourado e a voz narra o que as mêÂ£os fazem |

## A camada em portuguêÂªs

`scripts/aplicar-ptbr.py` aplica 25 substituiêÂ§êÂµes exatas no `holo.html` do upstream:
legenda de gestos, avisos de cêÂ¢mera, falas do mordomo e a escolha da voz (de `en-GB`
fixo para `pt-BR`). Guarda o original em `holo.html.original` e **avisa** se o autor
mudou algum trecho, em vez de traduzir pela metade. Depois de um `git pull` no
upstream, êÂ© sêÂ³ rodar de novo.

As notas de exemplo em `notas-ARCKHê/` substituem as do autor ê¢â¬â o `holo.json` passa a
apontar para elas automaticamente.

## Suas prêÂ³prias notas

`holo.json` aponta pra qualquer pasta de arquivos markdown ê¢â¬â subpastas viram orbes,
arquivos viram os cartêÂµes:

```json
{"folder": "/caminho/para/suas/notas"}
```

## CrêÂ©ditos e licenêÂ§as

- **HOLO** ê¢â¬â Zubair Trabzada / AI Workshop. CêÂ³digo original **MIT**.
  Repo: https://github.com/zubair-trabzada/holo-gestures êÂ· VêÂ­deo: https://www.youtube.com/watch?v=wJ3CFmzMbtA
- **MediaPipe Tasks Vision** (Google) Apache-2.0 êÂ· **three.js** MIT ê¢â¬â embarcados no upstream.
- **Modelos 3D** ê¢â¬â digitalizaêÂ§êÂµes do Smithsonian (Apollo 11, Triceratops), CC0.
- O **PDF "HOLO Start Here"** e o texto do post sêÂ£o material autoral do Zubair: **nêÂ£o sêÂ£o
  redistribuêÂ­dos aqui**, sêÂ³ citados como fonte.
- O que êÂ© nosso (anêÂ¡lise, adaptaêÂ§êÂ£o PT-BR, guia): MIT, ARCKHê.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>