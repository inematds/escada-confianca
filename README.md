# 🪜 Escada da confiança

🎬 Vídeo: https://www.youtube.com/watch?v=V-7fJ1SjlpQ

🎬 Vídeo 2: https://www.youtube.com/watch?v=8GDrMRq15rc

[![Escada da confiança — seu agente só diz pronto depois de provar](guia/assets/banner.jpg)](https://inematds.github.io/escada-confianca/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

Você pede uma coisa para a IA, ela diz pronto, e você perde a tarde conferindo. Uma engenheira da SpaceX acordou com 20 entregas prontas dos agentes dela. Com a **escada da confiança**, o seu agente só diz pronto depois de provar.

## O que é

Quando a IA diz “pronto” sem ter testado, quem confere é você, e isso come a tarde. A **escada da confiança** é um método em três degraus para o seu agente de programação (Claude Code ou Codex) só entregar com prova: ele usa o que fez como um usuário e mostra um recibo, passa numa avaliação com nota 10 de 10 e transforma cada erro repetido numa regra que o computador cobra sozinho. É para quem já usa agentes de IA no código e quer conferir menos. O kit traz textos prontos para colar no seu projeto e um exemplo que roda só com Python.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/escada-confianca/guia/**

## O kit

- `kit/degrau1-prova/` — skill "provar antes de dizer pronto" + mapa de telas
- `kit/degrau2-nota/` — avaliação com nota e prompt do juiz (outro modelo)
- `kit/degrau3-regra/` — o erro vira regra + registro de erros
- `kit/AGENTS-escada.md` — bloco para colar no CLAUDE.md / AGENTS.md
- `exemplo/escada.py` — os 3 degraus num exemplo que roda só com Python

```bash
python3 exemplo/escada.py cadastro_quebrado    # 0/3 degraus
python3 exemplo/escada.py cadastro_corrigido   # 3/3: PRONTO com prova
python3 -m unittest discover -s tests -v
```

Requer Python 3.9 ou mais novo, sem bibliotecas extras.

## Quanto custa

O guia e o kit são gratuitos, e o exemplo em Python roda sem gastar IA. Para usar o método no seu projeto, você precisa ter acesso ao Claude Code ou ao Codex. O kit não cobra por uso, mas cada teste e correção gasta o limite do seu plano. Confira o preço no site oficial.

- **🧠 IA:** O agente testa o que fez, mostra o recibo, corrige até a nota 10 e propõe regras. Um segundo modelo pode ser o juiz. Tudo isso gasta o limite do plano.
- **⚙️ Programa, sem IA:** O exemplo do cadastro roda no computador só com Python: faz a prova, dá a nota e cobra a regra. Os testes e as regras do seu projeto também rodam sem IA.

## O que vem no kit

Este kit serve para o seu agente de programação só dizer “pronto” depois de mostrar prova, e para você gastar menos tempo conferindo o que ele fez. Para isso, você recebe:

**As peças da escada**

- **[Bloco de instruções para o agente](kit/AGENTS-escada.md)**: diz ao agente para provar, passar na nota e respeitar as regras antes de escrever “pronto”.
- **[Habilidade “provar antes de dizer pronto”](kit/degrau1-prova/SKILL.md)**: guia o agente a repetir o erro, corrigir, conferir de novo e entregar um recibo do que viu.
- **[Mapa de telas](kit/degrau1-prova/mapa-de-telas.md)**: mostra onde fica cada função do app, como chegar e como saber que deu certo. É um modelo para completar.
- **[Guia da avaliação com nota](kit/degrau2-nota/avaliacao.md)**: ensina a montar de 8 a 15 casos de teste e traz o pedido para o agente corrigir até tirar 10.
- **[Prompt do juiz](kit/degrau2-nota/juiz.md)**: pede a outro modelo de IA uma nota de 0 a 10, com dez critérios e o motivo de cada ponto perdido.
- **[Guia “o erro vira regra”](kit/degrau3-regra/erros-viram-regra.md)**: explica como trocar um erro repetido por uma regra automática e traz o pedido pronto para o agente.
- **[Registro de erros](kit/degrau3-regra/registro-de-erros.csv)**: guarda cada erro, onde apareceu, quantas vezes e a regra criada. É uma planilha com uma linha de exemplo.

**O que vem junto**

- **[Exemplo dos três degraus](exemplo/escada.py)**: testa um cadastro de usuários em Python e mostra o recibo, a nota de 0 a 10 e se a regra foi cumprida.
- **[Dois cadastros para comparar](exemplo)**: mostram o antes e o depois: um aceita e-mail inválido e repetido, o outro recusa os dois.
- **[Testes automáticos](tests/test_escada.py)**: conferem se o cadastro com erro reprova, se o corrigido passa com nota 10 e se os arquivos do kit existem.

## Créditos

O método é da **Lauren Tan** (@poteto), engenheira de software na SpaceXAI (time do Grok Bot), antes no Cursor.

- **Entrevista original** — workshop ao vivo na Maven, "How Cursor Turned AI Agents Into Better Engineers" (12/08/2026): https://maven.com/p/e23d9c/how-cursor-turned-ai-agents-into-better-engineers
- **Cópia do workshop no YouTube** (não oficial, postada por terceiros): https://www.youtube.com/watch?v=Cmoh-yR-usA
- **pstack**, o pacote de habilidades dela: https://github.com/cursor/plugins/tree/main/pstack
- Palestra "All Code Is Slop (Except Mine)" (AI Engineer): https://www.youtube.com/watch?v=O_zcc6Xl12g
- Perfil: https://x.com/poteto

Detalhes em [CREDITOS.md](CREDITOS.md). Licença MIT. Feito pelo [INEMA.CLUB](https://inema.club).
