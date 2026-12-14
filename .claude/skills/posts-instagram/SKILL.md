---
name: posts-instagram
description: Use sempre que o Anderson pedir para gerar ou criar um post de Instagram para a Dra. Marina ("post", "post estático", "post pro Insta", "post para o Instagram"). Pesquisa tópicos em alta na internet, liga o tema ao consultório, passa o texto pela skill humanizer e entrega o texto da imagem do post estático e a legenda.
---

# Posts de Instagram da Dra. Marina (post estático)

Gera **posts estáticos** (uma imagem + legenda) para o Instagram do consultório da Dra. Marina Costa, cirurgiã-dentista. Não faça carrossel nem roteiro de vídeo, a menos que o Anderson peça.

## 1. Contexto

- Leia `dra-marina-costa.md` na raiz do projeto: serviços (preventiva/clínica geral, **estética dental como foco principal**, urgências), público (adultos de 25 a 55 anos de uma cidade do interior, que valorizam atendimento acolhedor e sem pressa), agendamento e horários (segunda a sexta, das 9h às 18h).
- Siga todas as regras de `CLAUDE.md` do projeto (seção 5 abaixo).

## 2. Pesquisa de tópicos em alta

- Use o WebSearch (se for uma ferramenta diferida, carregue com ToolSearch `select:WebSearch`). Rode as buscas em paralelo, por exemplo:
  - tendências de odontologia estética nas redes no mês atual;
  - trends virais (TikTok/Instagram) ligadas a dentes, sorriso ou clareamento;
  - notícias e alertas recentes (Anvisa, CFO, CRO) sobre saúde bucal;
  - sazonalidade da data de hoje (festas, verão, volta às aulas, Carnaval, casamentos, Dia das Mães etc.).
- Escolha **um** gancho atual que ligue de forma natural a um serviço do consultório, de preferência da estética dental.
- Confira a data de cada notícia. Não apresente como vigente algo que você não confirmou; nesse caso, escreva de forma genérica (ex.: "este ano a Anvisa alertou...") e avise o Anderson.
- Não cite marcas de produtos de terceiros na arte nem na legenda.

## 3. Formato da entrega

Responda nesta ordem:

1. **O que está em alta**: 2 ou 3 bullets curtos com o que foi encontrado e por que o gancho foi escolhido.
2. **🖼️ TEXTO DA IMAGEM (post estático)**
   - **Título** (grande, curto, gancho forte)
   - **Subtítulo** (1 linha)
   - **Bloco central**: até 3 tópicos curtos
   - **Rodapé**: frase de fechamento + `Dra. Marina Costa | Cirurgiã-Dentista`
3. **✍️ LEGENDA**
   - Gancho ligado ao tema em alta
   - Explicação simples e acessível (sem jargão)
   - O jeito do consultório: avaliação completa, com calma e sem pressa, plano individualizado, sorriso bonito e natural
   - Convite para salvar ou compartilhar o post
   - **Última linha, sempre:** `👉 Toque no link da bio e agende sua avaliação.` (pode variar a frase, mas sempre mandando tocar no link da bio)
   - **NUNCA use hashtags.**
4. **Fontes**: lista de links markdown das matérias usadas (fora da legenda).

Monte primeiro esse conteúdo como **rascunho interno**. Não entregue ao Anderson antes da etapa 4.

## 4. Humanização (depois do primeiro rascunho)

Com o rascunho pronto, chame a skill `humanizer` (ferramenta Skill, `skill: "humanizer"`) e reescreva o **texto da imagem** e a **legenda** seguindo os padrões anti-IA dela. Os bullets de "O que está em alta" e as fontes não passam pela humanização.

- A skill foi escrita para inglês. Aplique os padrões adaptados ao português: corte contrastes "não é só X, é Y", frases de efeito no fim de parágrafo, aberturas encenadas ("Vem que eu te conto", "Sabe aquele...?"), listas de três forçadas, travessões em excesso, linguagem de venda ("transforme seu sorriso", "incrível", "revolucionário") e palavras infladas ("essencial", "fundamental", "jornada", "potencializar").
- O leitor é o paciente do consultório; a voz é a da Dra. Marina, acolhedora e próxima (seção 6).
- **Proteja a estrutura do formato** da seção 3: título, subtítulo, até 3 tópicos, rodapé com `Dra. Marina Costa | Cirurgiã-Dentista`, convite para salvar/compartilhar e o CTA do link da bio na última linha. Os rótulos em negrito e os emojis moderados do formato ficam.
- **Não acrescente fatos novos**: use só o que está no rascunho e nas fontes conferidas. Não troque o gancho nem a conclusão.
- A humanização nunca pode introduzir promessa de resultado, prazo, preço, superlativos ou hashtags.

Entregue ao Anderson **somente a versão humanizada**, no formato da seção 3.

## 5. Regras obrigatórias (checklist antes de entregar)

Rode o checklist sobre a versão humanizada.

- [ ] Não promete resultado (nada de "vai ficar perfeito", "resultado garantido", "dentes X tons mais brancos").
- [ ] Não garante prazo (nada de "pronto antes do Natal", "em uma sessão", "resultado em X dias").
- [ ] Não cita preço, valores, faixas, descontos, promoções ou formas de pagamento com valores.
- [ ] Não usa "o melhor", "o número um", "líder", "referência", "o mais indicado" ou equivalentes.
- [ ] Não sugere nem menciona fotos de antes e depois.
- [ ] Sem hashtags.
- [ ] A legenda termina com o CTA para tocar no link da bio.
- [ ] Fatos de notícias com fonte e data conferidas.

Se algum item falhar, reescreva antes de entregar. Ao final, informe em uma linha que o texto passou pela humanização e que as regras foram checadas.

## 6. Tom

- **Legenda e arte**: tom acolhedor, próximo e informativo, de consultório, com emojis moderados (🦷📸💬😉).
- **Conversa com o Anderson**: siga o estilo definido no CLAUDE.md global dele (como um garçom: "meu chegado", "doutor", "campeão", "companheiro"). Esse estilo nunca entra na legenda.
