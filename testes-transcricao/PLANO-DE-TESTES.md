# Plano de testes: transcrição de conversa a 3 com identificação de quem fala

Objetivo: escolher, com testes reais, uma app que grave uma conversa presencial de até 1 hora entre 3 pessoas (telemóvel na mesa), transcreva em português de Portugal, separe quem fala (Falante 1, 2, 3) e faça um resumo no fim. Os nomes dos falantes atribuem-se depois, à mão.

Versão de 9 de dezembro de 2026. Preços e limites a confirmar dentro de cada app no momento do teste.

---

## 0. Antes de começar (5 minutos)

1. **Consentimento.** Todas as pessoas gravadas têm de saber e aceitar. Para a demonstração, usa uma **conversa fictícia ou sobre um tema neutro** com 3 pessoas que aceitem (familiares ou amigos). **Não uses uma sessão clínica real como teste**: estas apps enviam o áudio para servidores fora de Portugal e o áudio de consultas é um dado de saúde (categoria especial no RGPD).
2. Telemóvel carregado (mais de 60 %), em modo **Não incomodar**, sem chamadas a meio.
3. Wi-Fi disponível para o envio dos ficheiros (1 hora de áudio ocupa entre 30 e 60 MB).

## 1. Instalar (10 minutos)

Instala **sempre a partir das lojas oficiais**. Não instales ficheiros APK de outros sítios.

| # | App | Android | iPhone | Conta |
|---|---|---|---|---|
| A | **Soniox** | Play Store: "Soniox" | App Store: "Soniox - Speech to Text" | Grátis: 10 créditos por semana; Pro a 19,99 $/mês |
| B | **TurboScribe** | Sem app: abre turboscribe.ai no Chrome | Safari, turboscribe.ai | Grátis: 3 ficheiros por dia, até 30 min cada; Unlimited a 20 $/mês (ou 10 $/mês se pago ao ano) |
| C | **Otter** | Play Store: "Otter Transcribe Voice Notes" | App Store: "Otter" | Grátis: até 30 min por conversa e poucas importações de ficheiros |
| (extra) | **Gravador de Voz Samsung** | Já vem instalado nos Samsung Galaxy recentes (Galaxy AI) | — | Incluído no telemóvel |

Em cada app: criar conta com o teu email, escolher **português** como língua. Se houver opção "Portugal" e "Brasil", escolhe **Portugal**.

## 2. Gravar uma única vez e usar o mesmo áudio em todas (60 minutos)

Gravar a mesma conversa 3 vezes não é viável, e o Android normalmente só deixa uma app usar o microfone de cada vez. Por isso: **grava com o gravador do próprio telemóvel e envia o mesmo ficheiro às 3 apps**. É também a comparação mais justa.

1. Telemóvel deitado **no centro da mesa**, ecrã para cima, a distância parecida de cada pessoa. Nada por cima do microfone. Sem música nem TV.
2. Abre o gravador do telemóvel (Gravador de Voz da Samsung ou "Gravador" do Google; no iPhone, "Gravações de voz").
3. Grava em **dois blocos de 30 minutos**: ao fim de 30 min, para e começa logo outra gravação. Assim os planos grátis (limite de 30 min por ficheiro) aceitam cada parte.
4. Nos primeiros 2 minutos, **cada pessoa diz o nome e fala sozinha cerca de 20 segundos**. Ajuda-te a pôr os nomes depois e mostra se a app separa bem quando as vozes estão limpas.
5. Durante a conversa, incluam de propósito alguns momentos difíceis: 2 pessoas com voz parecida, interrupções, risos, frases curtas ("sim", "pois").

Ficheiros resultantes: `parte1` (0–30 min) e `parte2` (30–60 min).

## 3. Enviar o áudio a cada app

### A. Soniox (app)
1. Abre a app → botão de **importar ficheiro** → escolhe `parte1`.
2. Confirma que a **separação de falantes** está ligada.
3. Repete com `parte2`.
4. Vê quantos créditos gastou. Se os 10 créditos da semana não chegarem para os 60 min, anota até onde chegou: isso indica se o plano grátis serve ou se é preciso o Pro.

### B. TurboScribe (navegador)
1. turboscribe.ai → **Transcribe File** → escolhe `parte1`.
2. Língua: **Portuguese**.
3. Abre **More Settings** e marca **Speaker Recognition**. Número de falantes: **3**.
4. Envia. No plano grátis demora mais (prioridade baixa). Repete com `parte2`.
5. Nota: com o plano pago aceita o ficheiro de 1 hora inteiro, sem cortar.

### C. Otter (app)
1. Na app → **Import** (importar áudio) → `parte1`. Se não deixar importar no plano grátis, usa a app para gravar diretamente 30 minutos noutra conversa curta de teste.
2. Confirma a língua portuguesa. Atenção: o Otter só lista **português do Brasil**, e o teste serve para ver se percebe bem o sotaque de Portugal.

### Extra: Samsung (se for o teu telemóvel)
Abre a gravação no Gravador de Voz → **Transcrever** (Galaxy AI) → língua português. Vê se aparece "Portugal" ou só "Brasil".

## 4. Pôr nomes aos falantes

Em cada app, abre a transcrição, toca em "Falante 1" (ou "Speaker 1") → **renomear** → nome da pessoa. As 3 apps deixam fazer isto à mão. Usa as apresentações do início (passo 2.4) para saber quem é quem.

## 5. Resumo

- Soniox e Otter: usa a função de resumo da app, se existir no plano grátis.
- TurboScribe: o resumo não é o forte. Exporta o texto (TXT ou DOCX) e cola-o no Claude ou noutro assistente com este pedido:

> Resume esta conversa entre [Nome1], [Nome2] e [Nome3] em português de Portugal: 1) temas principais, 2) o que cada pessoa defendeu ou sentiu, 3) decisões ou próximos passos. Não inventes nada que não esteja no texto.

## 6. Grelha de avaliação (preencher à mão)

Para medir a separação de falantes sem rever tudo: escolhe **3 trechos de 2 minutos** (minutos 5, 20 e 45) e conta, frase a frase, quantas ficaram atribuídas à pessoa certa.

| Critério | Soniox | TurboScribe | Otter | Samsung |
|---|---|---|---|---|
| Aceitou o áudio (30 min / 60 min)? | | | | |
| Falantes certos nos 3 trechos (% de frases) | | | | |
| Identificou exatamente 3 falantes? (não 2, não 5) | | | | |
| Qualidade do português de Portugal (1–5) | | | | |
| Lidou bem com interrupções? (1–5) | | | | |
| Qualidade do resumo (1–5) | | | | |
| Tempo até ter o texto | | | | |
| Ficou dentro do plano grátis? | | | | |
| Dá para apagar o áudio e o texto no fim? | | | | |
| Facilidade para alguém que nunca usou (1–5) | | | | |

**Regra de decisão:** vence a que tiver mais % de falantes certos com português aceitável. Se nenhuma passar dos 80 % nos trechos, separar vozes com um só microfone numa sala não chega para este uso, e vale a pena pensar num microfone de mesa ou numa app à medida.

## 7. Para uso real numa clínica (depois da demonstração, não para hoje)

- Consentimento **por escrito** de cada pessoa gravada, explicando onde fica o áudio e durante quanto tempo.
- Confirmar em cada serviço: onde os dados são guardados, se são usados para treinar modelos (desligar, se der) e como se apagam.
- Confirmar com a Ordem dos Psicólogos e com um jurista as regras para gravar consultas. Este plano **não** é parecer jurídico.
- Apagar o áudio da app depois de guardar a transcrição.
