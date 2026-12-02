# Royal Revenue v1.1.0 — aba Compras (04/10/2026)

Continuação de claude/RoyalRevenue-v1.0.md (estrutura, testes e pendências anteriores continuam lá).

- Escopo (decisão do Rafael): **só os materiais do Plano de concentração** (Plan.Build → it.used → parts). Culinária fica fora, como no plano.
- Arquivo novo Craft\Buy.lua (no TOC depois de Plan.lua; mudou o TOC → reiniciar o WoW). TAB = { LIST 1, PLAN 2, BUY 3, QUEUE 4, INVEST 5, SALVAGE 6, SETTINGS 7 } (Compras logo depois do Plano). /rr compras, /lucro compras (/lucro fila continua na Fila), botão no menu do minimapa.
- Histórico de preço (por item comprado = p.buyItem):
  1. Auctionator.Database:GetPriceHistory (menor preço de cada dia, 21 dias na config dele). Dia = SCAN_DAY_0 + rawDay×86400.
  2. Histórico diário do scan próprio (LucroCraftDB.ah[reino].items[id].d, dia UTC).
  3. Amostras com hora em LucroCraftDB.buyHist.items[id] = { t = {...}, p = {...} } (60 dias, até 400 por item, amostras a menos de 10 min viram uma com o menor preço). Entram por: COMMODITY_SEARCH_RESULTS_UPDATED (qualquer busca na AH), scan próprio (Own Process → Buy.RecordScan) e varredura do Auctionator (a cada 30 s com a AH aberta e ao fechar: se o preço guardado m de hoje mudou, anota com a hora; buyHist.atrM guarda o último m; no login só marca a base).
- Análise (Buy.Analyze): série diária = menor preço de cada dia (todas as fontes). Cada dia ÷ média dos dias com preço em ±3 dias (precisa de 4) → razão; média por dia da semana − 1, centrada. Confiança "ok" com 14+ dias, 7 dias da semana e 2+ amostras em cada; "low" com 4+ dias da semana; senão sem melhor dia.
  - Horário: amostras com hora ÷ a mesma média → 6 faixas de 4 h; aparece com 3+ dias diferentes em 2+ faixas.
  - Típico = média dos últimos 7 dias (sem dados: Pricing.Reference). Agora = amostra própria < 3 h → Auctionator de hoje → Pricing.MarketNow → Cost. Vendedor (VendorBuy ≤ AH) = sem padrão.
  - Selo: COMPRE se agora ≤ típico −4% (ou hoje é o melhor dia e ≤ +2%); ESPERE se ≥ +6%; senão NORMAL.
- Quantidade: precisa − (bolsa + banco do personagem); o banco do bando é um só, gasto na ordem dos grupos (logado primeiro). Alts só no tooltip (Plan.Count exposto no Plan.lua; Plan.ResetCounts).
- Tela: cartões (comprar hoje, no melhor dia + economia, quantos com selo verde, dias de histórico) · faixa com os 7 dias para a lista toda (custo típico × índice de cada material, ponderado pelo custo) · faixa de horário · grupos por personagem (ícones das profissões e custo) com ícone/qtd a comprar, preço agora vs típico, selo, 7 células coloridas (verde mais barato / vermelho mais caro, melhor dia com borda dourada) e custo. Materiais que já tem ficam no fim, apagados.
- Botões: "Escanear AH" (Own.StartScan, funciona com qualquer fonte de preço) e "Lista no Auctionator" (lista "Royal Revenue - Compras" com o que falta comprar, somado entre personagens).
- Backups: LucroCraft_backups\RoyalRevenue-v1.0.15-antes-compras.zip e RoyalRevenue-v1.1.0-2026-10-04.zip.
- Testes (container): /tmp/claude-0/t/harness.lua (novo harness: API simulada + SavedVariables reais + ordem do TOC) e t2–t5.lua: Auctionator falso com terça −10%, sábado +8% e alta de 1%/dia → a análise acha terça −9,5% e sábado +8,1% (tendência removida); faixas de horário; busca na AH; troca de todas as abas; inglês; sem Auctionator.
- A conferir no jogo: COMMODITY_SEARCH_RESULTS_UPDATED dispara com o itemID e GetCommoditySearchResultInfo(id, 1).unitPrice; a aba abre e desenha com os dados reais do Auctionator.

## v1.1.1 — comprar para X dias de craft (pedido do Rafael)
- Seletor no topo da aba Compras: agora / 1 / 2 / 3 / 5 / 7 / 14 dias (LucroCraftDB.config.buyDays, 0–30). Também /rr compras N e /lucro compras N.
- Plan.Build(days): orçamento de concentração = estimada agora + days × 24 × Rate() (≈252/dia), sem limitar a 1000 (supõe que fabrica antes de encher). Mesmo Allocate guloso. Plan.Build() sem argumento = Plano de concentração igual a antes. Plan.Rate exposto. item.budget / item.regen.
- Cartão "Comprar hoje" diz para quantos dias; cabeçalho do personagem mostra fabricações e lucro; tooltip da profissão mostra concentração usada (agora + regenerando). "Lucro previsto" ao lado do seletor.
- Teste (/tmp/claude-0/t/t6.lua, SavedVariables reais): 1 dia = 20 fabricações / 37 materiais; 3 dias = 51 / 52; 7 dias = 112 / 52. Plano sem mudança.
- Backup: LucroCraft_backups\RoyalRevenue-v1.1.1-2026-10-04.zip.

## v1.1.2 — andamento do scan da AH (pergunta do Rafael: como sei o progresso e se terminou)
- Antes: só "escaneando..." e "scan concluído: N anúncios" no chat; se a AH fechasse antes de o servidor responder, o scan ficava preso (scanning = true para sempre).
- Own.lua: estado scan = { phase "wait"|"read", i, n, t0 } e Own.ScanStatus(). Ticker de 1 s durante o scan; cancela se a AH fecha na espera ou após 120 s sem resposta (mensagem no chat). Process ignora REPLICATE_ITEM_LIST_UPDATE repetido. Avisa ns.Buy.ScanProgress a cada passo de 4000 anúncios.
- Aba Compras: barra ao lado do botão: "aguardando o servidor… N s" → "lendo N%" → "último scan há X min" (verde enquanto o próximo não está liberado). Botão: "Escaneando…" / "Escanear (N min)" / "Escanear AH". Tooltip com as etapas, hora do último scan e quando libera. No fim a aba é redesenhada (preços novos). Atualiza só a barra e o botão, sem redesenhar a aba.
- Teste: /tmp/claude-0/t/t7.lua (espera, leitura 44% → 88%, fim, cancelamento ao fechar a AH).

## v1.2.0 — aba Vender (pedido do Rafael: "faz para vendas agora")
- Arquivo novo Craft\Sell.lua (TOC depois de Buy.lua → reiniciar o WoW). TAB = { LIST 1, PLAN 2, BUY 3, SELL 4, QUEUE 5, INVEST 6, SALVAGE 7, SETTINGS 8 }. Nome "Vender" (o "Vendas" do Livro-caixa é o histórico). /rr vender [dias], /lucro vender [dias], menu do minimapa.
- Itens: saída de cada craft planejado (r.concItemID ou r.itemID) × crafts × r.expQty, com os mesmos dias da aba Compras (Buy.Days compartilhado) + o que já tem do item (personagem; banco do bando só no primeiro grupo).
- Mesma análise (Buy.Analyze); novo a.bestSell = dia de índice MAIS ALTO. Buy.Tracked passou a incluir as saídas (r.itemID, r.concItemID), então buscas/scans também registram os preços de venda.
- Selo: VENDA se agora ≥ típico +4% (ou hoje é o melhor dia de venda e ≥ −2%); SEGURE se ≤ −6%; NORMAL. Cores invertidas (verde = preço acima da média).
- Tela: cartões (vender hoje − corte da AH, no melhor dia, quantos com VENDA, histórico), 7 dias da lista toda (melhor = maior receita), horário, grupos por personagem com fabrica/tem/vende por dia, preço agora vs típico, selo, 7 células e receita líquida. Barra de scan também nesta aba (Buy.DrawScan por chave). "Lista de venda no Auctionator" (Royal Revenue - Vender).
- Refatoração no Buy.lua: Buy.DrawDays, Buy.DrawScan, Buy.UI (utilidades de desenho), MiniDays(..., sell). Cartão "No melhor dia" diz "hoje já está mais barato/rende mais" quando o preço de agora já bate o melhor dia.
- Teste: /tmp/claude-0/t/t8.lua (sábado +8% → melhor dia de venda; terça continua o de compra; 8 abas abrem; inglês).
- Backup: LucroCraft_backups\RoyalRevenue-v1.2.0-2026-10-04.zip.
- Limitação: equipamento fabricado não é commodity; o Auctionator guarda por link (ilvl), então esses itens aparecem "sem dados"/"SEM PREÇO" no padrão por dia.

## v1.2.1 — Vender = itens da BOLSA + item sendo anunciado (pedido do Rafael, com print da aba)
- A aba deixou de usar o plano: lista os itens da bolsa do personagem logado (bolsas 0..ReagentBag) que podem ir para a AH: não vinculados (info.isBound), qualidade ≥ 1 (sem cinzas), classe ≠ 12 (missão). Empilháveis agrupados por itemID; não empilháveis (equipamento) por link. Itens sem preço nenhum ficam ocultos (contados). Até 80 linhas, ordem por receita. "no plano" marca itens do Plano de concentração. O seletor de dias saiu desta aba.
- Item sendo anunciado (Sell.FindPosting, conferido a cada 0,5 s com a AH aberta): Auctionator = AuctionHouseFrame.AuctionatorSellingFrame.SaleItemFrame.itemInfo (itemLink, count, location); Blizzard = AuctionHouseFrame.CommoditiesSellFrame / ItemSellFrame :GetItem() (ItemLocation). Mudou → se a janela do Royal Revenue está aberta, troca para a aba Vender (config sellFocus, padrão ligado) e mostra o cartão "Anunciando agora": ícone, tem N, vende/dia, conselho (venda agora / segure até X / normal), preço agora × típico, selo, 7 dias grandes com %, receita. A linha do item na lista fica destacada.
- Equipamento: histórico do Auctionator é por link (nível de item), então só o preço da fonte (Pricing.SaleByLink → TSM), sem padrão por dia.
- Buy.ExtraTracked (definido em Sell.lua): itens empilháveis da bolsa entram no registro de preços (buscas, scans, Auctionator). BAG_UPDATE_DELAYED redesenha a aba.
- Teste: /tmp/claude-0/t/t9.lua (bolsa simulada: vinculado, missão e cinza fora; equipamento sem padrão; slot de venda da Blizzard e do Auctionator; troca automática para a aba). t8.lua é da versão por plano (não vale mais).
- Backup: LucroCraft_backups\RoyalRevenue-v1.2.1-2026-10-04.zip.
- A conferir no jogo: nomes dos frames (AuctionatorSellingFrame como filho de AuctionHouseFrame; CommoditiesSellFrame:GetItem) e se info.isBound pega os itens "vinculados ao bando".

## v1.3.0 — histórico de preço do item selecionado (parte de baixo da aba Vender)
- Pedido do Rafael + "veja como outros softwares de venda apresentam esses dados". Referências (04/10): TSM (site: períodos 1S/1M/3M/6M, valor de mercado com % de tendência, taxa de venda, vendidos/dia), The Undermine Journal (gráfico de linhas 7/14/30/90 dias/tudo com mínimo, máximo, média, mediana), BootyBayBroker (séries liga/desliga: mínimo, média, valor de mercado; gráfico de volume em barras; distribuição dos anúncios atuais).
- Seleção: clique numa linha da lista (ou no cartão "Anunciando agora"); padrão = item anunciado, senão o de maior receita. Sell.selected = itemID (empilhável) ou link (equipamento). Item novo no slot de venda limpa a seleção.
- Buy.History(id): dia a dia { min, max, avail, src{atr, own, samp}, samples{t,p} } juntando Auctionator (minSeen/maxSeen/available), scan próprio (l, a) e amostras com hora.
- Desenho: cabeçalho com período 7d/14d/30d/Tudo · 6 resumos (agora vs típico; média 7 dias com seta e % vs semana anterior; menor e maior do período com data e dia; vendas/dia; disponível) · séries liga/desliga (Menor, Maior, Média 7 dias, Típico tracejado, Volume) · gráfico de linhas 150 px (fundo verde no melhor dia de venda, linha branca = hoje, tooltip por dia com amostras com hora) · volume em barras · datas no eixo · tabela dia a dia recolhível. Config em LucroCraftDB.config.sellHist { range, show{}, table }.
- Canvas:Line (Visual.lua, pool "line", CreateLine + SetStartPoint/SetEndPoint). Setas por textura (Interface\Buttons\Arrow-Up-Up/Arrow-Down-Up); "…" e "–" trocados por "..." e "-" (fonte do jogo).
- Teste: /tmp/claude-0/t/t10.lua (30d, 7d + tabela, tudo sem a série Menor, equipamento sem histórico).
- Backup: LucroCraft_backups\RoyalRevenue-v1.3.0-2026-10-04.zip.

## v1.3.1 — lista da bolsa com rolagem própria + grupos minimizáveis (pedido do Rafael, prints da aba Vender)
- Visual.lua: V.CreateSub(cv) = área com rolagem DENTRO de outra tela (ScrollFrame filho do canvas + Slider vertical à direita, polegar dourado proporcional, roda do mouse). Canvas:Place(x, y, w, h), Canvas:UpdateBar; End de sub não força altura mínima. Show/Hide também mostram/escondem a barra.
- Sell.lua: lista da bolsa desenhada em DrawRows(sub, ...) dentro de cv._sellList, altura máx. LIST_H = 360 (9 linhas), encolhe se tiver menos. Sell.Group = cabeçalho minimizável igual ao do Investimento (+/−, faixa azul, filete dourado; LucroCraftDB.config.sellCollapsed[bag|hist]). Grupo "Bolsa de X" com "N itens · receita"; grupo "Histórico de preço · item" com os botões 7d/14d/30d/Tudo no próprio cabeçalho.
- Teste: /tmp/claude-0/t/t11.lua (36 itens → conteúdo 1440 px em 360 px com barra; minimizar/expandir os dois grupos).
- Backup: LucroCraft_backups\RoyalRevenue-v1.3.1-2026-10-04.zip.

## v1.3.2 — lista da bolsa por expansão > profissão de origem (pedidos do Rafael)
- Expansão = 15º retorno de C_Item.GetItemInfo (expansionID); nome = _G["EXPANSION_NAME"..x] (idioma do cliente) com reserva em inglês. Ordem: expansão ATUAL no topo (GetExpansionLevel, ou a maior vista), depois as demais por lançamento (Classic → ... → The War Within); sem expansão = "Outros" no fim. Só aparecem expansões/profissões com itens.
- Profissão de origem (Sell.SourceProf): 1) item que alguma receita sua fabrica (CraftMap: r.itemID/r.concItemID → e.parentID, de todas as profissões salvas); 2) pela classe/subclasse: reagente (7) tecido→Alfaiataria, couro→Esfolamento, metal e pedra→Mineração, erva→Herborismo, culinária→Culinária, encantamento→Encantamento, escrivania→Escrivania, joalheria→Joalheria, peças→Engenharia; consumível (0) poção/elixir/frasco→Alquimia, comida→Culinária, pergaminho/runa Vantus→Escrivania, melhoria→Encantamento, bandagem→Alfaiataria, explosivo→Engenharia; gema→Joalheria; melhoria de item (8)→Encantamento; glifo→Escrivania; equipamento de profissão (19) e receita (9) pela subclasse; resto = "Outros". Nome pelo C_TradeSkillUI.GetTradeSkillDisplayName (reserva PT/EN). Profissões em ordem ALFABÉTICA, "Outros" no fim.
- Grupos minimizáveis: expansão (Sell.Group, chave "x:N") e profissão (ProfHeader, "x:N:p:skillLine"), com "N itens · receita". Linha do item = DrawRow.
- Testes: /tmp/claude-0/t/t12.lua e t13.lua (Midnight, Classic, Dragonflight, The War Within; Alquimia, Encantamento, Herborismo, Outros).
- Atenção ao instalar: um commit para o mesmo nome de arquivo no PC ficou com o conteúdo antigo; usar nome novo (v1.3.2b) e conferir md5.
- Backup: LucroCraft_backups\RoyalRevenue-v1.3.2-2026-10-04.zip.

## v1.3.3 — ordem das expansões (pedido do Rafael)
- Atual no topo; depois da mais recente para a mais antiga (Midnight → The War Within → Dragonflight → ... → Classic); "Outros" no fim. Profissões continuam em ordem alfabética.
- Backup: LucroCraft_backups\RoyalRevenue-v1.3.3-2026-10-04.zip.

## v1.4.0 — reorganização da navegação (pedidos do Rafael)
- Menu de cima (Shell.Decorate): **Craft | Mercado | Livro-caixa**. Craft e Mercado usam a mesma janela (LucroCraftFrame); só muda o grupo de abas e o título ("Royal Revenue — Craft/Mercado"). root.UpdateNav(frame, atual) destaca o módulo. root.Switch(nil, destino) descobre a origem; Craft↔Mercado não esconde a janela. RoyalRevenueDB.last = craft | mercado | livro.
- Abas: TAB = { LIST 1, PLAN 2, INVEST 3, SALVAGE 4, QUEUE 5, SETTINGS 6, BUY 7, SELL 8 }. Craft = Receitas, Plano de concentração, Investimento, Destruir, Fila de craft (rótulo novo; EN "Craft queue"). Mercado = Compras, Vender. UI.ModeOf(id), UI.LayoutTabs(mode) (mostra/encadeia só as do grupo), UI.Mode(), UI.LastTab(mode) (lembra a última de cada grupo).
- Abas no TOPO: penduradas acima da janela (BOTTOMLEFT da 1ª aba no TOPLEFT da janela), nas duas janelas (Craft/Mercado e Livro-caixa). Modelo PanelTopTabButtonTemplate se C_XMLUtil.GetTemplateInfo achar (root.TopTabTemplate no Brand.lua); senão o de baixo. SetClampRectInsets(0, 0, 30, 0) para as abas não saírem da tela.
- Configurações do Craft saíram das abas: engrenagem no título (como no Livro-caixa, TOPRIGHT −30,−4). Clique abre, clique de novo volta para a aba anterior; não troca o grupo (ModeOf(SETTINGS) = grupo atual).
- Comandos: /rr mercado; /rr compras|vender [dias] abrem no Mercado; menu do minimapa com seção Mercado.
- Teste: /tmp/claude-0/t/t14.lua (troca Craft/Mercado/Livro, última aba de cada grupo, comandos, engrenagem nos dois grupos). Harness: campos minúsculos ausentes agora são nil.
- A conferir no jogo: aparência do PanelTopTabButtonTemplate e se o PanelTemplates não reposiciona as abas.
- Backup: LucroCraft_backups\RoyalRevenue-v1.4.0-2026-10-04.zip.

## v1.4.1 — menu Craft | Mercado | Livro-caixa acima das abas (print do Rafael)
- Shell.Decorate: botões do menu 96×20, primeiro com BOTTOMLEFT no TOPLEFT da janela (+10, +30): ficam numa linha acima das abas (que continuam penduradas logo acima da janela). SetClampRectInsets(0, 0, 56, 0) nas duas janelas.
- Backup: LucroCraft_backups\RoyalRevenue-v1.4.1-2026-10-04.zip.

## v1.4.2 — menu de cima como barra (print do Rafael: "ficou estranho")
- Os 3 botões UIPanelButton soltos acima das abas viraram uma barra (frame.rrBar): faixa azul-noite da largura da janela, presa em cima das abas (BOTTOM na janela +28, altura 26), filete dourado em cima e embaixo, ícone do addon + "Royal Revenue" + separador, módulos como texto (Craft | Mercado | Livro-caixa); o atual em dourado com fundo azul e sublinhado dourado. root.UpdateNav atualizado.
- Backup: LucroCraft_backups\RoyalRevenue-v1.4.2-2026-10-04.zip.

## v1.5.0 — menu e abas DENTRO da janela (print do Rafael: "ainda estranho")
- Barra de título: ícone + "Royal Revenue" + separador + Craft · Mercado · Livro-caixa (texto, atual em dourado com fundo azul e sublinhado); o título antigo "Royal Revenue — X" fica escondido (frame.titleFS). Engrenagem e fechar continuam à direita.
- Faixa de abas dentro da janela, logo abaixo do título (root.MakeTabStrip: y −23, 25 px, azul-noite escuro, filete dourado embaixo). Abas planas root.MakeTab (texto, ativo dourado + sublinhado), root.SelectTab no lugar do PanelTemplates (removido nas duas janelas). Sem SetClampRectInsets.
- Conteúdo desceu 26 px: Craft (linha de controles −56, lista −102, cabeçalhos −82, pane −56/−82, barra da Fila −54, canvas da Fila −82, Visual.Create −56, Settings −56, altura padrão 128 + linhas, cálculo de slots −128); Livro (entidade/período −58, fundo/linha −94/−93, canvas −100).
- Teste: t14 (navegação), t11 (lista com rolagem), t15 (abas do Livro).
- Backup: LucroCraft_backups\RoyalRevenue-v1.5.0-2026-10-04.zip.

## v1.5.1 — números no formato 000.000.000,00 (pedido do Rafael)
- root.Num(n, casas) no Brand.lua: milhar com ponto, decimal com vírgula; zero nunca sai negativo. Vale em qualquer idioma do cliente.
- Ouro (Craft Pricing.FormatGold, Livro P.FormatGold e P.Acct) sempre com 2 casas: 12.761,00o; valores menores que 0,005o sem sinal.
- Todos os string.format("%.Nf", x) de exibição em Craft e Livro (exceto Locale) viraram root.Num(x, N); BreakUpLargeNumbers → root.Num(x, 0). Mercado: "tem/precisa/comprar/bando" com root.Num; tooltips e histórico (disponível, volume máx.) também.
- Teste: t16.lua (0 → 0,00; 42632 → 42.632; 1234567,891 → 1.234.567,89; −12761,5 → −12.761,50).
- Backup: LucroCraft_backups\RoyalRevenue-v1.5.1-2026-10-04.zip.

## v1.6.0 — Plano: SEGURE a concentração para a receita mais lucrativa (caso do Madunz)
- Problema: Allocate é guloso; sem concentração para a receita de maior ouro/ponto, gastava na próxima (pior), queimando pontos que rendem mais esperando.
- Plan.Build: best = 1ª receita (ordem ouro/ponto) cujo concCost cabe na barra (≤ max). Com planHold (padrão ligado, Configurações > Plano de concentração), o Allocate só usa a best e as que rendem até HOLD_TOL = 5% a menos por ponto.
  - Sem concentração para a best mas o guloso faria algo: item.hold = { row, need = concCost, waitH = (need − orçamento)/Rate, altGain/altUsed/altPts (o que o guloso faria), extra = altPts × best.perConc − altGain }.
  - Fez crafts e sobrou: item.kept = { pts, row, waitH } (a sobra fica para o próximo craft da best).
- Plano (visual): ícone da best apagado com borda dourada + selo SEGURE + "até X de concentração · ~Yh" + "+Zg vs. gastar agora em <receita>"; tooltip com o que o guloso faria e o ganho por esperar. "guarda ~N / próximo em Xh" no lugar de "sobram ~N". Texto: linha "SEGURE até…".
- Compras/Vender (Plan.Build(dias)) usam a mesma regra.
- Teste: /tmp/claude-0/t/t17.lua (300 de conc. → SEGURE até 600, ~29h, +13.500g; 900 → 1× boa e guarda 350; desligado → 3× pior).
- Backup: LucroCraft_backups\RoyalRevenue-v1.6.0-2026-10-04.zip.

## v1.6.1 — DRE: receitas de atividades em colunas Ouro | Itens + linhas coloridas (pedido do Rafael)
- Livro/UI.lua RenderDRE: colunas Ouro | Itens | Período | AV % | Anterior | AH % (Ouro/Itens só preenchidas nas receitas de atividades). 3.1 "Receitas de atividades" = ouro + itens; uma linha por atividade (código 3.1.xx) com as duas formas lado a lado e o total; tooltip com ouro, itens e os itens recebidos. A antiga seção 3.2 sumiu da DRE (o Diário continua com os códigos 3.2.xx nos lançamentos de itens). 3.3 continua 3.3.
- StmtRow (todas as demonstrações do Livro): faixa dourada nos grupos principais, faixa azul nos subgrupos (código, recuo 1), zebra azul leve nas linhas de detalhe; recomeça a cada desenho.
- Percentuais no formato BR (P.Pct e % de vendas da lista de receitas): 64,0%.
- Teste: /tmp/claude-0/t/t18.lua (DRE com SavedVariables reais).
- Backup: LucroCraft_backups\RoyalRevenue-v1.6.1-2026-10-04.zip.

## v1.6.2 — zebra padrão em todas as listas longas (pedido do Rafael)
- Brand.lua: root.ZEBRA = azul pomerano a 10% e root.Zebra(cv, i, x, y, w, h) (pinta as linhas pares).
- Aplicado em: Receitas (linhas da lista principal, antes branco 4%), tabelas da aba Destruir (V.Table), Fila de craft (fila e lista de compras, antes branco 3%), Compras (materiais), Vender (itens da bolsa, recomeça em cada profissão; tabela dia a dia do histórico). Livro-caixa: COL.alt passou a 10% (Painel, Centros, Diário, Vendas etc.); StmtRow só faz a zebra automática quando a tela não passa alt (evita pintar duas vezes).
- Teste: t19.lua (todas as abas do Craft/Mercado sem erro), t2, t11, t12, t14, t18.
- Backup: LucroCraft_backups\RoyalRevenue-v1.6.2-2026-10-05.zip.

## v1.7.0 — materiais próprios usados em pedidos de fabricação (pergunta do Rafael)
- Antes: o Livro-caixa só lançava consumíveis usados (classe 0, 4.5.01); reagentes que saíam da bolsa num pedido sumiam sem custo (comissão 3.3.03 parecia lucro inteiro).
- Material do cliente: nunca passa pelas bolsas do artesão (fica no pedido e é consumido direto) → não é lançado, e está certo. Recompensas de pedidos de NPC (itens, Moxie) chegam pelo correio e entram como Pedidos de fabricação · itens (3.1.13, coluna Itens) quando a carta é aberta; a comissão em ouro entra na entrega (3.3.03).
- Livro/Ledger.lua: TRADE_SKILL_CRAFT_BEGIN(receita) com C_CraftingOrders.GetClaimedOrder() da mesma receita → fotografa as bolsas (BagAll); UNIT_SPELLCAST_SUCCEEDED do player marca feito; no BAG_UPDATE_DELAYED seguinte (ou CRAFTINGORDERS_FULFILL_ORDER_RESPONSE) o que diminuiu = material próprio. Cada item → Diário 4.5.02 "Materiais próprios em pedidos de fabricação" (histórico = nome do item do pedido, a preço de mercado P.Value) e day.act.orders.cost.mat (+ sub por pedido). Interrompido/falhou → descarta. O consumo de consumíveis não conta durante o craft do pedido.
- Visão gerencial (como os consumíveis), não entra na DRE: o material já entrou na DRE quando foi comprado (4.3) ou ganho (3.1 itens).
- Centros de resultado: nova faixa "Serviços" com "Pedidos de fabricação" = comissão (m.inc.order) − materiais próprios (act.orders.mat), tooltip por pedido. Agregações (dia/período/merge) somam .mat.
- Teste: /tmp/claude-0/t/t20.lua (pedido usando 4+2 reagentes → 2 lançamentos 4.5.02; outra receita com pedido reivindicado não conta) e t21.lua (Centros: 3.3.03 11.227,06 − 6,00 = 11.221,06).
- A conferir no jogo: TRADE_SKILL_CRAFT_BEGIN passa o spellID da receita; GetClaimedOrder().spellID igual; reagentes consumidos antes do BAG_UPDATE_DELAYED seguinte ao SUCCEEDED.
- Backup: LucroCraft_backups\RoyalRevenue-v1.7.0-2026-10-05.zip.

## v1.8.0 — Investimento > Segunda profissão (pedido do Rafael)
- Arquivo novo Craft\SecondProf.lua (TOC depois de InvestView → reiniciar o WoW). Grupo minimizável "Segunda profissão" no fim da aba Investimento (também na tela de coleta e quando não há profissão aberta). Só aparece se o personagem logado tem menos de 2 profissões principais (GetProfessions/GetProfessionInfo → skillLine).
- Candidatas: as 11 principais menos as que ele tem (sem repetir).
  - Fabricação: lucro por semana com a concentração = Invest.WeeklyValue(entrada) na MELHOR entrada da conta com aquela profissão (e.parentID); racial de perícia = WeeklyValue(e, { skill = bônus }) − base. Tooltip com as melhores receitas e de qual personagem vêm os dados (aviso: conhecimento/equipamento daquele personagem).
  - Coleta: valor por hora = Gather.Analyze(valor de 100 coletas / 100 × coletas/h) dos registros de todos os personagens; racial de Fineza = fin.per × pontos / 100 × coletas/h; Destreza 25% conta metade (parte do tempo é deslocamento).
  - Ranking por total (valor + racial), em duas listas (semana × hora não se comparam). "combina com X" quando completa a profissão que ele tem (Herborismo↔Alquimia/Escrivania, Mineração↔Ferraria/Joalheria/Engenharia, Esfolamento↔Couraria, Encantamento↔Alfaiataria). Sem dados → apagado, "abra esta profissão em algum personagem".
- Raciais (UnitRace raceFile; pesquisa warcraft.wiki.gg 05/10, valores desde o 10.0.2): Draenei Joalheria +5; Gnomo Engenharia +5; Elfo Sangrento Encantamento +5; Goblin Alquimia +5; Filho da Noite Escrivania +5; Draeneiano Forjado a Luz Ferraria +5 (com a Forja da Luz invocada); Anão Ferro Negro Ferraria +5 e +10% velocidade; Tauren Herborismo +5 e +25% Destreza; Tauren Altamontês Mineração +5 e +25% Destreza; Worgen Esfolamento +5 e +25% Destreza; Kultireno +2 em todas; Terrano +25 Fineza (coletas); Mecagnomo ferramentas próprias (sem valor em ouro). Pandaren Culinária +5 fica fora (secundária).
- Teste: /tmp/claude-0/t/t22.lua (Gnomo com Alquimia: Ferraria 1.784/sem, Escrivania, Joalheria, Encantamento, Engenharia +7 racial, Couraria, Alfaiataria; coleta Herborismo 462/h combina com Alquimia, Mineração; com 2 profissões o grupo some).
- Backup: LucroCraft_backups\RoyalRevenue-v1.8.0-2026-10-05.zip.

## v1.8.1 — Destruir: recuperação da Culinária (print do Rafael: Practically Pork)
- Midnight tem receitas de recuperação na Culinária (Practically Pork de partes de animais, Thalassian Fillet, Plant Protein; saída depende da perícia). A captura já pegava qualquer isSalvageRecipe, mas o filtro da aba (ns.MyProfessions) só olhava as 2 principais. Agora inclui as secundárias (GetProfessions: arqueologia, pesca, culinária).
- No SavedVariables de 05/10 nenhuma receita de Culinária estava capturada: entra ao abrir a Culinária (scan) ou ao selecionar a receita.
- Teste: /tmp/claude-0/t/t23.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.8.1-2026-10-05.zip.

## v1.8.2 — Destruir: Desenvoltura medida (pedido do Rafael, druida Radunz fazendo recuperação na Culinária)
- Diagnóstico (SavedVariables 05/10): Radunz tinha 170 recuperações de Plant Protein (1296450) e 6 de Practically Pork (1296449) registradas com casts e saídas, mas nenhum registro do material devolvido. O custo por destruição usava sempre a quantidade cheia (perCast) → Desenvoltura = 0. As receitas normais de Culinária têm res 8,78% no scan (ok); o problema era só na aba Destruir.
- Salvage.lua: duas medições por receita × material, em salvage.obs[char][receita][material]:
  - bolsa: na chamada de CraftSalvage guarda a quantidade do material na bolsa (pend.base); a cada destruição (UNIT_SPELLCAST_SUCCEEDED) pend.n++; no BAG_UPDATE_DELAYED soma bagCasts/bagUsed (diferenças acumuladas; ignora se entrou material de outro lugar).
  - jogo: TRADE_SKILL_ITEM_CRAFTED_RESULT.resourcesReturned (uma vez por destruição) → saved; savedCasts conta toda destruição; só vale se o campo já apareceu (resSeen).
- S.UsePerCast(receita, material, perCast): com 5+ destruições medidas, gasto real = bagUsed/bagCasts (preferido) ou perCast − saved/savedCasts. Custo da linha = preço × gasto real. Tabela: "Qtd" mostra o gasto real (2 casas) e coluna nova com o nome da Desenvoltura do cliente = % economizado ("—" sem medição). Stats dos alts somam a medição.
- As 170 destruições antigas não têm a medição; conta a partir de agora.
- Teste: /tmp/claude-0/t/t24.lua (10 destruições, 2 sem gastar → 0,80 por destruição, 20%). Backup: LucroCraft_backups\RoyalRevenue-v1.8.2-2026-10-05.zip.

## v1.8.3 — Desenvoltura 100% na aba Destruir (print do Rafael: addon 100%, jogo 9%)
- SavedVariables 05/10 (Radunz, Practically Pork 1296449): Gamey Flank 57 destruições bagUsed=0 / resourcesReturned 1 (1,8%); Folded Wing 55 bagUsed=0 / 4 devolvidos (7,3%). resourcesReturned funciona e bate com os ~9% do jogo; a medição pela bolsa conferia no BAG_UPDATE_DELAYED, que chega ANTES de o material sair → 0 gasto → 100%.
- Correções: (1) bolsa confere 3 s depois da última destruição (C_Timer) ou na próxima chamada de CraftSalvage, não mais no BAG_UPDATE; (2) resourcesReturned (jogo) tem prioridade; bolsa só se não houver o campo e bagUsed > 0; (3) limpeza única (salvage.bagFix1) apaga bagCasts/bagUsed gravados pela v1.8.2.
- Teste: /tmp/claude-0/t/t25.lua (dados reais → 1,8% e 7,3% "game"; simulação com consumo atrasado e uma chamada por destruição → 10 destruições, 9 gastas, 10%). Backup: LucroCraft_backups\RoyalRevenue-v1.8.3-2026-10-05.zip.

## v1.9.0 — vender direto pela aba Vender + o addon segue a casa de leilões (pedido do Rafael)
- Proteção: colocar o item no slot de venda não é protegido (AuctionHouseFrame:SetPostItem, como Auctionator/TSM); postar (C_AuctionHouse.PostCommodity/PostItem) precisa de clique do jogador → só pelo botão.
- Sell.lua: BagItems guarda bag/slot da maior pilha de cada item. Com a AH aberta (e fora de combate):
  - clique na linha → Sell.PutOnAH: SetPostItem(ItemLocation) (reserva: SetDisplayMode + SellFrame:SetItem); 0,6 s e 1,8 s depois aplica PriceInput:SetAmount(preço sugerido) e QuantityInput:SetQuantity(qtd) (a Blizzard ajusta o preço quando a busca volta). Também seleciona o histórico.
  - botão "Postar" na linha (selo ≠ SEM PREÇO) → Sell.Post: commodity PostCommodity(loc, 24 h, qtd, preço/un.); equipamento PostItem(loc, 24 h, 1, nil, preço). Eventos: AUCTION_HOUSE_AUCTION_CREATED (chat "anunciado: Nx item a preço"), POST_WARNING (confirmar na janela da AH), POST_ERROR.
  - Preço sugerido (Sell.SuggestPrice): menor anúncio de agora; selo SEGURE → preço típico; commodity em múltiplos de 1 prata. Quantidade: GetAvailablePostCount (limitado ao que tem na bolsa); equipamento 1.
- AUCTION_HOUSE_SHOW → abre o addon em Mercado > Compras (config ahAutoOpen, padrão ligado, Configurações > Geral). Hook em AuctionHouseFrame:SetDisplayMode: CommoditiesSell/ItemSell → Vender; Buy/ItemBuy/CommoditiesBuy → Compras (só com a janela do addon aberta). OnShow da aba Selling do Auctionator → Vender.
- Teste: /tmp/claude-0/t/t26.lua (AH abre → Compras; modos da AH → Vender/Compras; PutOnAH com preço 30.100 e qtd 30; PostCommodity(slot 1, 24 h, 30, 30.100); PostItem do equipamento; 3 botões Postar). Harness: GetMoneyString.
- A conferir no jogo: nomes PriceInput/QuantityInput nos SellFrames; se SetPostItem existe com esse nome; avisos de preço.
- Backup: LucroCraft_backups\RoyalRevenue-v1.9.0-2026-10-05.zip.

## v1.10.0 — Mercado > Comprar receitas (pedido do Rafael: comprar no servidor populoso receitas que os alts não têm)
- Arquivo novo Craft\RecipeShop.lua (TOC depois de Sell.lua → reiniciar o WoW). TAB.RECIPES = 9, grupo Mercado (Compras · Vender · Comprar receitas). /rr livros (ou /rr recipes), menu do minimapa.
- Faltando = receita em algum e.unknown e em nenhum e.rows de toda a conta. Origem (texto da receita): Drop/Tesouro/Criaturas/sem origem → "ah"; Vendedor → "vendor" (mostra onde comprar); treinador, especialização, descoberta, missão, pesca etc. ficam ocultas (contadas). SV 05/10: 143 compráveis (37 drop, 106 vendedor), 71 ocultas.
- Quem aprende = personagem com aquela profissão (e.unknown) de maior WeeklyValue. Ganho/semana = concentração da semana (Invest.ConcPerWeek, exposto) passa da melhor receita atual (info.perConc) para a nova se lucro/ponto for maior, limitada a vendas/dia × 7: n × (lucro − concCost × perConc atual). Sem concentração → lucro por craft.
- Receita não é commodity: memória por servidor LucroCraftDB.recipeAH[reino] = { name, scanT, items[recipeID] = { item, min, n, t } }. Entra pelo scan completo (Own Process: todo anúncio cujo nome tem ":" e casa "Receita: <nome>" com uma faltante; o scan substitui a lista do reino) e pelas buscas (AUCTION_HOUSE_BROWSE_RESULTS_UPDATED/ADDED → GetBrowseResults).
- Tela: cartões (faltando, à venda aqui + hora do scan, melhor ganho/semana, servidores vistos) · filtros "Mostrar de vendedor" / "Só com anúncio aqui" (config rsVendor/rsOnlyHere) · grupos por profissão (alfabético, minimizáveis) com zebra: ícone, nome, "aprende: Alt · origem", lucro/craft, ganho/semana, preço aqui (qtd) ou o de outro servidor, "paga em" (semanas ou crafts), selo COMPRE (≤4 sem ou ≤10 crafts) / NORMAL / CARO (>12 sem ou >50 crafts) / SEM PREÇO / VENDEDOR. Tooltip: quem aprende, origem, outros servidores (preço, há quanto tempo), dica do banco do bando. Clique no nome com a AH aberta busca a receita. Botões Escanear AH e "Lista no Auctionator" (Royal Revenue - Receitas, só as de drop, não exata).
- Teste: /tmp/claude-0/t/t27.lua (scan com "Recipe: Puffer Plate" → COMPRE, 5,7 crafts; outro servidor no tooltip; busca da navegação captura 12,34g; aba 9 no Mercado; inglês).
- Instalação: unzip no PC não sobrescreve ("cannot delete old") → extrair com python (open 'wb'); md5 do conjunto conferido.
- A conferir no jogo: nome do anúncio no GetReplicateItemInfo ("Receita: X" / "Pattern: X" bate com o nome da receita), AUCTION_HOUSE_BROWSE_RESULTS_UPDATED com receitas.
- Backup: LucroCraft_backups\RoyalRevenue-v1.10.0-2026-10-05.zip.

## v1.10.1 — Comprar receitas: grupos por expansão + lucro realista (pedido do Rafael: "alguns não vendem por esse preço")
- Grupos expansão > profissão como na aba Vender (atual no topo, depois da mais recente à mais antiga; profissões em ordem alfabética; minimizáveis "rx:N" / "rx:N:p:prof"). Expansão = e.expansion do scan da profissão; linhas com nome de continente (Dragon Isles, Khaz Algar, Kul Tiran/Zandalari, Draenor...) mapeadas. Sell.Group/ProfHeader aceitam onToggle; Sell.ProfHeader/ProfIcon exportados.
- Preço realista = menor entre: preço do scan da profissão, preço × (1 + tendência) quando a tendência (DBRecent vs DBHistorical) cai mais de 5%, e Pricing.FlipReference (DBMarket / DBRegionMarketAvg / DBRegionSaleAvg). Lucro/craft e ganho/semana usam esse preço; o do scan aparece embaixo em cinza quando é bem maior. Ex.: Thalassian Competitor's Cloth Leggings 3.999g no scan, tendência −87% → 533g, lucro 3.779g → 486g.
- Coluna Vende/dia (região; laranja se vende pouco). "Vende pouco" = vendas/dia < minSoldPerDay ou DBRegionSaleRate < 5% → selo VENDE POUCO (laranja) no lugar de COMPRE/NORMAL. Tooltip: preço do scan, preço realista e por quê, lucro no preço do scan, vendas/dia, chance de vender.
- Teste: /tmp/claude-0/t/t28.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.10.1-2026-10-05.zip.

## v1.10.2 — Comprar receitas: preço no NPC + preço visto na AH + "não vai para a AH" (print do Rafael)
- Coluna "Preço NPC / AH" (2 linhas): NPC = custo do texto da origem (1º vendedor; moedas/itens com ícone 12 px; ouro vira cobre e entra no "paga em") ou o preço lido no próprio vendedor; AH = preço aqui (qtd) · outro servidor (preço, "há X" se não estava no último scan) · "AH x · há X" (já esteve aqui) · "não está à venda aqui" · "nunca vista na AH" · laranja "vinculada: não vai para a AH" / "vinculada ao bando: sem AH".
- Memória por servidor guarda o último visto: item sumido no scan fica n=0 com seenMin/seenT. Receitas de vendedor também entram no índice de nomes (AH e buscas).
- LucroCraftDB.recipeInfo[recipeID] = { item, bind (14º retorno do GetItemInfo), vendor (cobre), vendorT }: preenchido no MERCHANT_SHOW/UPDATE (GetMerchantItemLink "[Receita: X]" + C_MerchantFrame.GetItemInfo price) e a cada anúncio visto. bind 1/4 = vinculada ao pegar; 7/8/9 = ao bando/conta → sem AH.
- "Paga em" usa o mais barato entre AH daqui e NPC em ouro. Origem na linha sem "Cost:" e só o 1º vendedor. Colunas reposicionadas (preço 180 px).
- Teste: /tmp/claude-0/t/t29.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.10.2-2026-10-05.zip.

## v1.10.3 — Comprar receitas: mais barato entre os servidores (pedido do Rafael)
- m.cheap = menor preço entre os servidores com anúncio no último scan (aqui + outros com n > 0); m.ahRealms = quantos. Linha AH: "AH preço (qtd)" + "aqui" (cinza) ou nome do servidor em verde quando o mais barato é em outro. "Paga em" e selo usam o mais barato (ou o NPC em ouro, se menor). Tooltip: "Mais barato: preço · servidor".
- Teste: /tmp/claude-0/t/t30.lua (aqui 999g, Stormrage 400g → Stormrage). Backup: LucroCraft_backups\RoyalRevenue-v1.10.3-2026-10-05.zip.

## v1.11.0 — Transmutações (análise do craft do Madunz, 05/10 17:47)
- Dado real: Transmute: Mote of Light (10 Primal Energy + 2× 242651 → 8 Light), mc 6,4%, saiu 18 (proc +10). Esperado 8,67.
- Problemas achados: (1) 242651 é VINCULADO → custava 0. Sai da recuperação "Recycle Potions" (1233129; Madunz 16× com 268954 → 32, 2 por destruição, 3 entradas). (2) Entrada dos transmutes custada pelo "fabricado" de outro transmute (ciclo Light ← Primal ← Void ← Wild ← Light) também com o 242651 a 0.
- Salvage.lua: S.BoundCost(itemID) = min sobre as receitas de recuperação que já deram o item e suas entradas de (S.UnitCost(entrada) × S.UsePerCast) ÷ saída medida por destruição (por entrada com 3+ destruições, senão média da receita). Cache 30 s. Hoje ≈ 3,9g por 242651.
- Scanner.lua: ApplyBoundCost (p.boundCost, p.boundSrc, r.boundExtra) antes da 1ª passada (r.cost = buyCost + boundExtra) e em FinalizeUnknown; ApplyCraftedReagents usa boundCost para vinculados (mesmo com useCrafted desligado), guarda de ciclo (fonte que consome o item desta receita) e transmutação não usa outra transmutação como fonte; usesCrafted só quando trocou por fabricado. ns.IsTransmute(r) (nome começa com "transmut").
- Afeta também Voidlight Potion Cauldron (5×), Primal Philosopher's Stone (2×), Bouquet of Herbs, Box of Rocks.
- Receitas: grupo novo "Transmutações" (posição 4; desconhecidas foi para 5; config.collapsed migrado uma vez com secMig5). Tooltip: chance de multicraft, lucro sem proc / esperado / com proc (qty + extra/mc) e "empata com N itens"; vinculado mostra custo e "feito em: <recuperação> (aba Destruir)".
- Resultado com preços do audit: Light −10,7g/craft esperado (antes +1,47g), Primal −7,3g, Void −13,9g, Wild −9,8g; empate do Light ≈ 32,6 motes.
- Teste: /tmp/claude-0/t/t31.lua (sv5 = SavedVariables 05/10 17:48). Backup: LucroCraft_backups\RoyalRevenue-v1.11.0-2026-10-05.zip.

## v1.11.1 — transmutações sem "Transmute:" no nome (Rafael: "tenho mais 2 receitas que são transmutação")
- Candidatas na Alquimia de Midnight (usam o 242651 e viram outro tipo de material): Bouquet of Herbs (1230892), Box of Rocks (1230891), School of Gems (1230893). Não confirmado quais são as 2.
- Scanner: cada receita guarda category / categoryParent (C_TradeSkillUI.GetCategoryInfo do info.categoryID) no scan. ns.IsTransmute: marcação manual (config.transmute[recipeID]) > nome/categoria/categoria-pai contendo "transmut".
- Lista de Receitas: Ctrl+Shift+clique marca/desmarca como transmutação (reprecifica e redesenha). Dica no tooltip.
- Teste: /tmp/claude-0/t/t32.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.11.1-2026-10-05.zip.

## v1.11.2 — cargas das transmutações (Rafael: com os pontos do Madunz só 1 transmute por dia)
- Scanner: no scan, C_TradeSkillUI.GetRecipeCooldown(recipeID) → r.cd = { cool (s até a próxima), day, charges, max, t } quando há cargas ou recarga.
- ns.Charges(r): cargas agora estimadas desde o scan (1ª recarga = cool, depois 1 a cada 24 h), máximo, segundos até a próxima, cargas/dia.
- Grupo Transmutações: título com "cargas X/Y (+1 em Hh)" e "use em: <transmutação de maior lucro esperado>" ou "nenhuma dá lucro hoje". Tooltip: cargas, lucro por dia (esperado × cargas/dia), aviso de que a carga é o limite.
- A conferir no jogo: retorno do GetRecipeCooldown nas transmutações (cool = até a próxima carga?) e se as cargas são compartilhadas entre todas.
- Teste: /tmp/claude-0/t/t33.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.11.2-2026-10-05.zip.

## v1.12.0 — transmutações na aba Destruir (ideia do Rafael: mesmo tratamento do salvage, só muda o limite de cargas)
- Salvage.lua: S.IsCraftDestroy também aceita transmutação (IsTransmuteInfo: nome, categoria/categoria-pai da janela de profissão ou marcação manual) → capturada como kind "craft": entrada = 1º reagente obrigatório (perCast = qtd), outItem/outQty.
- r.extras = demais reagentes básicos obrigatórios; S.ExtraCost(r) = AH/vendedor ou, se vinculado, S.BoundCost (custo de fazer). Custo/vez da linha = entrada × gasto + extras. Cabeçalho mostra "+ por vez: 2x <catalisador> Xg (vinculado: custo de fazer)"; tooltip da linha lista os extras.
- r.transmute e r.cdBy[char] = GetRecipeCooldown na captura; S.Charges(r) → cabeçalho "cargas X/Y (+1 em Hh)". Sem cargas = sem limite (salvage normal).
- Saída: registros reais de cada transmutação (TRADE_SKILL_ITEM_CRAFTED_RESULT, quantidade já com multicraft); sem registro, a quantidade esperada do scan da profissão (expQty do personagem) em vez da fixa.
- O grupo Transmutações da aba Receitas continua (resumo + melhor uso da carga).
- Teste: /tmp/claude-0/t/t34.lua (Mote of Light: 10 Primal 0,42g + 2× catalisador 3,89g → custo 11,97g, retorno 3,87g, lucro −8,10g; cargas 0/1 +1 em 3h). Backup: LucroCraft_backups\RoyalRevenue-v1.12.0-2026-10-05.zip.

## v1.13.0 — pontos de especialização que dão cargas (pergunta do Rafael)
- O jogo descreve os dentes em texto (C_ProfSpecs.GetDescriptionForPerk). Vistos no SavedVariables: "Gain an additional charge of Wondrous Synergist", "Gain 2 additional charges of ...", "... recharges quicker" (Synthesis Synergy, aba Transmutation Authority), "Gain a second/third charge of Sharpen Your Knife". Os textos das cargas de transmutação do Madunz ainda não estavam salvos (só guardava descrição de dente sem dados do CraftSim).
- Invest.lua: a descrição agora é lida sempre. ChargePerk(desc, nó) → { kind = cap (mais cargas) | rate (recarrega mais rápido), n, target (nome entre as cores ou "transmut" pelo nome do nó), text }; t.cd, node.cdPerks. Invest.ChargePerks(entry[, filtro]) lista os dentes não conquistados por pontos (nó bloqueado +1); Invest.ChargeValue(entry, alvo) = lucro esperado da melhor receita afetada (0 se prejuízo); Invest.NextCharge = a mais barata das transmutações.
- Sem valor em ouro/semana: carga a mais só aumenta o acumulado; recarga mais rápida aumenta por dia, mas o jogo não diz quanto.
- InvestView: seção "Cargas e recarga" (até 8, zebra): rótulo, nó (aba), pontos, "1 carga = Xg (receita)" ou "1 carga dá prejuízo hoje". Nó com dente de carga aparece na árvore com "<rótulo> em N pts". Destruir (transmutação): "próximo: <rótulo> em <nó> (N pts)".
- Teste: /tmp/claude-0/t/t35.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.13.0-2026-10-05.zip.

## v1.14.0 — transmutações que viram baú (Box of Rocks, Bouquet of Herbs, School of Gems)
- Rafael: fora os motes, essas transmutações fazem um baú; os itens finais saem ao abrir. As 3 (1230891/1230892/1230893) agora são transmutação por padrão (KNOWN_TRANSMUTE em ns.IsTransmute).
- Arquivo novo Craft\Containers.lua (TOC depois de Pricing.lua → reiniciar o WoW). Aprende o conteúdo ao abrir: (1) janela de saque com origem "Item-..." (GetLootSourceInfo) → conteúdo direto; (2) sem janela: item com hasLoot diminui na bolsa e outros aumentam no mesmo BAG_UPDATE_DELAYED (ou em até 8 s). LucroCraftDB.containers[itemID] = { opens, out, seen, t }.
- CT.Value(itemID) = soma(qtd média × Pricing.Sale do conteúdo); Pricing.Sale cai nisso quando o item não tem preço próprio (TSM/Auctionator/scan); SoldPerDay (com TSM) usa o do conteúdo de maior valor. Assim o lucro das transmutações de baú, a aba Destruir e o resto do addon passam a ter valor depois das primeiras aberturas.
- Destruir: saída que é baú mostra "Ao abrir X (N aberturas): vale Y em média" + tabela do conteúdo (chance, média, preço, valor); sem aberturas, avisa para abrir alguns.
- Teste: /tmp/claude-0/t/t36.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.14.0-2026-10-05.zip.

## v1.14.1 — validação dos custos com o SavedVariables de 05/10 18:43 (após reload)
- Conferido: Mote of Light 10× Primal 0,63g + 2× catalisador 1,47g = 9,29g (lucro esperado −5,01g); Primal −1,74g; Pure Void −8,96g; Wild Magic −4,18g. Bouquet of Herbs 1× catalisador + 20× 243599 0,88g + 4× 243602 2,06g = 27,31g. Box of Rocks 8× 238525 94,78g + 18× 238520 + 18× 238518 + 1 catalisador = 993,05g.
- Catalisador 242651 caiu de 3,89g para 1,47g: o Radunz reciclou 1 Silvermoon Health Potion (241305, ~1g) → 3 catalisadores; o addon usa a poção mais barata da Recycle Potions com a saída média da receita (35 em 17 destruições = 2,06).
- Baú aprendido: Bouquet of Herbs (245650) aberto 1×: 9× 236778 + 17× 236761 ≈ 37,24g (1 amostra). Box of Rocks/School of Gems sem aberturas.
- Cargas lidas: motes 0/1 (próxima em ~17 h 26), baús 0/2 (~17 h 04) — dois grupos separados.
- O jogo põe também Wondrous Synergist e Composite Flora na categoria Transmutações (entram como transmutação).
- Correções: material principal na aba Destruir = espaço negociável de maior quantidade (Bouquet = 20 ervas, não o catalisador vinculado do 1º espaço); S.UnitCost cai no BoundCost para vinculado (fonte "fazer"), com proteção contra recursão.
- Teste: /tmp/claude-0/t/t37.lua (sv6). Backup: LucroCraft_backups\RoyalRevenue-v1.14.1-2026-10-05.zip.

## v1.15.0 — Destruir/transmutação: todos os materiais, combinação mais barata e projeção com concentração (print do Rafael, Bouquet of Herbs)
- Transmutação: as entradas eram listadas por qualidade (Eversinging Dust q1 e q2) → fica só a combinação mais barata (cada espaço na qualidade mais barata). Bloco novo "Materiais por vez (qualidade mais barata)": todos os espaços com qtd, preço un. (fonte), total e soma. O texto "+ por vez" do cabeçalho (cortado) saiu.
- Projeção com concentração: S.ScanRow (linha do scan do personagem) + S.ConcProjection: com concItemID/concCost, valor da qualidade de cima = preço/aberturas do baú de cima; sem isso, Containers.ProjectHigher = mesmo conteúdo do baú comum com cada item trocado pela qualidade de cima (mapa q1→q2 tirado dos qualityItems das receitas salvas). Mostra sem/com concentração (valor, lucro), ganho por craft e por ponto, e de onde veio o valor.
- Scanner.PriceRow: sem concSale e com baú aprendido → concSale = projeção (r.concProjected), então Receitas/Plano de concentração também enxergam o baú com concentração.
- Bouquet of Herbs (1 abertura): sem conc. valor 37,24g, lucro ~10g; com conc. (449 pts) projeção 209g (17× Tranquility Bloom q2 1,90g + 9× Mana Lily q2 19,66g), lucro ~174g, +163g por craft = 0,36g/ponto. Atenção: Mana Lily q2 a 19,66g puxa quase tudo.
- Teste: /tmp/claude-0/t/t38.lua (sv6). Backup: LucroCraft_backups\RoyalRevenue-v1.15.0-2026-10-05.zip.

## v1.15.1 — Destruir: ordem (pedido do Rafael)
- Primeiro o conteúdo do baú ("Ao abrir X…"), depois o bloco "Com concentração". Backup: LucroCraft_backups\RoyalRevenue-v1.15.1-2026-10-05.zip.

## v1.15.2 — Receitas: grupo Transmutações removido (pedido do Rafael: a parte dedicada fica na aba Destruir)
- Transmutações voltam para Volume / Baixo volume / Sem lucro conforme o lucro. collapsed migrado de volta (secMig6). As cargas e a projeção com concentração ficam na aba Destruir.
- "Não calcula": Box of Rocks e School of Gems ainda sem nenhuma abertura registrada (SavedVariables 19:29: só Bouquet of Herbs, 1×). Sem conteúdo conhecido não há valor; os motes calculam (prejuízo) e estavam abaixo na rolagem.
- Backup: LucroCraft_backups\RoyalRevenue-v1.15.2-2026-10-05.zip.

## v1.15.3 — Destruir: layout próprio da transmutação (print do Rafael: sobrava a tabela antiga "o que pode ser destruído" com 1 material)
- Transmutação: cabeçalho "transmutação: todos os materiais da receita"; a tabela de entradas não aparece; seção "Materiais por craft" (cada espaço na qualidade mais barata, total) + "Com o que você tem dá para fazer N"; parte 2 = "O que pode sair de <receita>" com "Retorno por craft". Destruições/Estilhaçar continuam iguais.
- Backup: LucroCraft_backups\RoyalRevenue-v1.15.3-2026-10-05.zip.

## v1.15.4 — Destruir: lista do meio com rolagem própria (pedido do Rafael)
- Tabela "O que pode ser destruído" desenhada num V.CreateSub (cv._salvIn) com barra; altura = janela − topo − parte de baixo (medida no desenho; 2ª passada quando muda, mínimo 120 px). Topo (botões das receitas, cabeçalho) e parte de baixo (o que sai, baú, concentração) ficam visíveis. Transmutação não usa a lista.
- Teste: /tmp/claude-0/t/t40.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.15.4-2026-10-05.zip.

## v1.15.5 — Destruir: só os botões da profissão/expansão aberta (pedido do Rafael)
- S.OpenSkillLine(): ProfessionsFrame aberto → C_TradeSkillUI.GetChildProfessionInfo().professionID (expansão escolhida no filtro da janela, ex.: 2906 Midnight Alchemy); fechado → LucroCraftDB.last.professionID. S.Recipes filtra r.skillLine == essa linha (Desencantar com qualquer expansão do Encantamento, pai 333). Sem receita naquela expansão → aviso para trocar profissão/expansão.
- Eventos TRADE_SKILL_SHOW/CLOSE/LIST_UPDATE redesenham quando a linha muda.
- Teste: /tmp/claude-0/t/t41.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.15.5-2026-10-05.zip.

## v1.15.6 — janela fora da tela ao redimensionar (Rafael perdeu o canto)
- SetClampedToScreen só segura ao mover; redimensionar passava da tela. Brand.lua: root.FitToScreen(f) (encolhe para caber e traz para dentro) e root.ScreenMax(f). Craft e Livro-caixa: limite máximo do redimensionamento = tamanho da tela; FitToScreen ao soltar a alça e ao abrir a janela (salva pos/tamanho corrigidos).
- /rr reset: tamanho padrão e centro da tela nas duas janelas. Sem o addon novo: /run LucroCraftDB.size=nil LucroCraftDB.pos=nil ReloadUI()
- Teste: /tmp/claude-0/t/t42.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.15.6-2026-10-06.zip.

## v1.15.7 — DRE: reparo por atividade (pedido do Rafael)
- Abaixo de 4.1.01 Reparo: uma linha por atividade com reparo rateado (m.act[k].repair, com período anterior/AH) + "Sem origem" (out.repair − rateado). Tooltip da atividade lista as instâncias (sub.repair). Livro/UI.lua RenderDRE; traduções no Livro/Locale.lua.
- Ex. (save 05/10 19:29): Masmorra 2.616,77g · Mundo aberto 707,91g · Imersão 448,68g · Sem origem 6.366,18g de 10.164,42g.
- Teste: /tmp/claude-0/t/t43.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.15.7-2026-10-06.zip.

## v1.15.8 — DRE: centros de custo liga/desliga (pedido do Rafael)
- Caixa "Centros de custo nas contas" na linha de cabeçalho das colunas da DRE (LucroLivroDB.config.dreCenters, padrão desligado). Ligado: abre o reparo (4.1.01) por atividade + Sem origem, como na v1.15.7. Hoje só o reparo tem rateio por atividade.
- Backup: LucroCraft_backups\RoyalRevenue-v1.15.8-2026-10-06.zip.

## v1.16.0 — Compras com histórico de preço + Fila: pegar pedidos de fabricação (pedidos do Rafael)
- Sell.DrawHistory(cv, y, W, m, refresh, key) reutilizável. Compras: clique na linha do material seleciona (Buy.selected; padrão = 1º a comprar), destaque azul, e o mesmo bloco de histórico (grupo "bhist") no fim da aba. Cores do histórico seguem a lógica de venda (verde = acima do típico).
- Fila: botão "Pegar pedidos" na barra. Queue.ReadOrders lê C_CraftingOrders.GetCrafterOrders() (lista carregada na janela de pedidos: Público/Guilda/Pessoal/Patrono); por pedido: comissão − corte do consórcio + recompensas do patrono (preço de venda) − materiais que você põe (espaços que o cliente não preencheu, custo da receita). Seção "Pedidos de fabricação" na fila (até 15, receitas conhecidas primeiro, por lucro) com botão "Pegar pedido" (C_CraftingOrders.ClaimOrder(orderID, profissão) + 1 na fila manual). Shift+clique no botão da barra pega direto o de maior lucro.
- A conferir no jogo: campos do CraftingOrderInfo (reagents, npcOrderRewards, consortiumCut) e se ClaimOrder funciona fora do botão da Blizzard.
- Teste: /tmp/claude-0/t/t44.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.16.0-2026-10-06.zip.

## v1.16.1 — Compras: lista do meio com rolagem própria (como a aba Vender)
- Grupos por personagem desenhados num V.CreateSub (cv._buyList), altura máx. 360 px (encolhe se tiver menos); cartões/dias em cima e histórico embaixo ficam fora da rolagem. X_COST = W − 144 (barra de 14 px).
- Backup: LucroCraft_backups\RoyalRevenue-v1.16.1-2026-10-06.zip.

## v1.17.0 — Fila: controle de pedidos e da ordem (print do Rafael, Uriuri pegou Skinner's Cap; "como o outro addon")
- Problemas vistos: pedido pego continuava na lista de disponíveis e não aparecia na fila.
- LucroCraftDB.queue.claimed[orderID] = { recipeID, char, prof, profEnum, type, customer, tip, cut, rew, profit, given, exp, crafted }. Pegar pedido grava aqui e tira da lista. Pedido pego pela janela do jogo entra via GetClaimedOrder (TRADE_SKILL_SHOW / CRAFTINGORDERS_* events). Expirado sai.
- Queue.Build: pedidos pegos primeiro (source "pedido"). Botões na linha: Fabricar (C_TradeSkillUI.CraftRecipe(receita, 1, só os espaços que você preenche, nil, orderID)) → depois do cast vira Entregar (C_CraftingOrders.FulfillOrder(orderID, "", profissão)); Soltar (Shift, ReleaseOrder); x tira só da fila. FULFILL/RELEASE_RESPONSE (0) remove.
- Fila manual: ^ / v reordenam, > fabrica aquela linha agora (Queue.CraftItem), - + x como antes. Fabricar próximo usa CraftItem (pedido primeiro).
- Pedidos disponíveis: tooltip mostra cada material como "cliente" ou o seu custo; LucroCraftDB.ordersDebug guarda os 8 primeiros pedidos lidos (campos do jogo) para conferir o cálculo.
- Teste: /tmp/claude-0/t/t45.lua (sv8). Backup: LucroCraft_backups\RoyalRevenue-v1.17.0-2026-10-07.zip.

## v1.17.1 — pedidos lidos presos na fila (print do Rafael, Dakael com 3 pedidos de receitas que não sabe)
- Botão "Limpar" no cabeçalho "Pedidos de fabricação" (Queue.ClearOrders). Pedidos de receitas que o personagem não sabe ficam ocultos ("+N ... (ocultos)"). A lista some ao trocar de personagem e ao abrir outra profissão (Queue.ordersChar / ordersProf).
- Teste: /tmp/claude-0/t/t46.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.17.1-2026-10-07.zip.

## v1.18.0 — Fila de craft em 3 partes (pedido do Rafael)
- Painel (cartões) em cima; Fila (esquerda) e Lista de compras (direita), cada uma com a própria barra de rolagem (V.CreateSub: cv._qList / cv._sList; altura = janela − painel; empilhadas se a janela tiver menos de 900 px).
- A barra de botões antiga (frame.queueBar) fica escondida; canvas da Fila volta para −56. Botões dentro de cada parte: Fila = incluir plano · Fabricar próximo · Pegar pedidos · Limpar manuais; Compras = Lista no Auctionator · Copiar p/ TSM.
- Teste: /tmp/claude-0/t/t47.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.0-2026-10-07.zip.

## v1.18.1 — pedido com qualidade mínima falhava (Rafael: "quando a ordem tem que usar concentration o craft falha")
- Queue.CraftOrder passava applyConcentration = false sempre. Agora Queue.OrderPlan(c): GetCraftingOperationInfoForOrder(receita, seus reagentes, orderID, conc) (reserva GetCraftingOperationInfo) sem e com concentração; se a qualidade sem < c.minQ e com ≥ minQ → fabrica com concentração (avisa os pontos); se nem com concentração chega → não fabrica e avisa. Linha do pedido mostra "concentração N" ou "qualidade mínima inalcançável".
- Teste: /tmp/claude-0/t/t48.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.1-2026-10-07.zip.

## v1.18.2 — pedido na fila cobrava materiais do cliente (print do Rafael, Saalla: Sunforged Skinning Knife)
- Jogo: cliente manda 2 Majestic Claw, 20 Fused Vitality, 5 Sterling Alloy; você põe só 2 Dazzling Thorium. O lucro do addon (50,98g = sua parte 64,91g − 2 Dazzling Thorium) já estava certo, mas a lista de compras e o "faltam 2" usavam todos os materiais da receita (Sterling Alloy 256g, Majestic Claw 127g).
- Queue.Build: item de pedido leva it.parts = só os espaços que você preenche (c.given). Needs (lista de compras) e Plan.Materials (materiais ok/faltam) usam it.parts.
- Teste: /tmp/claude-0/t/t49.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.2-2026-10-07.zip.

## v1.18.3 — Vender: preço sugerido dava undercut (Rafael)
- Causas: (1) o preço sugerido usava o "agora" guardado (Auctionator/TSM/scan, pode estar velho) e sobrescrevia, 0,6 s e 1,8 s depois, o preço que a Blizzard acabou de pegar da busca; (2) commodity arredondava PARA BAIXO na prata.
- Sell.LivePrice(m): menor anúncio ao vivo (GetCommoditySearchResultInfo(id,1).unitPrice; equipamento: GetItemKeyFromItem + GetItemSearchResultInfo). Sell.SuggestPrice: ao vivo > guardado > típico; iguala o menor (sem undercut); commodity arredonda para cima na prata; SEGURE nunca abaixo do típico; piso 85% do típico (avisa no chat quando segura). PutOnAH recalcula a cada aplicação.
- Teste: /tmp/claude-0/t/t50.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.3-2026-10-07.zip.

## v1.18.4 — Destruir: saída pela bolsa (Shatter Essence não registrava o que saía)
- SV 07/10: Shatter Essence (1235731, Radünz-Medivh) com 6 destruições (1 por mote + 274777/274781) e out vazio → o jogo não manda TRADE_SKILL_ITEM_CRAFTED_RESULT. Radiant Shatter ok (4 → 12 Eversinging Dust).
- Salvage.lua: BagAll(); pend.snap no CraftSalvage; CommitOut 3 s depois da última destruição: se nenhum CRAFTED_RESULT chegou no lote (pend.evt), o que entrou na bolsa (menos o material) vira saída (o.out/o.seen, o.bagOut). Limpeza única (clean2): destruições sem saída registrada zeram casts.
- Teste: /tmp/claude-0/t/t51.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.4-2026-10-07.zip.

## v1.18.5 — Shatter Essence fora da aba Destruir (Rafael: não dá item, só buffa o encantador)
- Salvage.lua: NoItemRecipe (1235731 Midnight, 445466 TWW, nome "Shatter Essence"/"Estilhaçar Essência"): não é capturada (e a já salva é apagada) e não aparece nos botões. Radiant Shatter / Dawn Shatter / Desencantar continuam.
- Backup: LucroCraft_backups\RoyalRevenue-v1.18.5-2026-10-07.zip.

## v1.18.6 — Pedidos: materiais na lista de compras já no "Pegar pedidos" + recompensas / conhecimento
- Queue.ShopItems(items): fila + pedidos lidos (que você sabe fazer, ainda não pegos) com só os materiais que VOCÊ põe (os do cliente ficam de fora). Usado pela lista de compras da tela, pelo texto, pela lista do Auctionator e pela cópia para TSM. Ao pegar (claim) o pedido sai de Queue.orders e entra pela fila → não conta duas vezes.
- Queue.KnowledgeOf(link, id): lê o tooltip do item de recompensa (C_TooltipInfo.GetHyperlink) e procura "knowledge"/"conhecimento" + número ("by 2" / "em 2"); senão, nome com Treatise/Tratado/Notes/Anotações = 1. Cache por item.
- Eval: rewList = { link, id, n, v, kp, icon }; x.kp = total de pontos de conhecimento.
- Ordem dos pedidos: sabe fazer → mais conhecimento → maior lucro.
- Linha do pedido: "+N conhecimento" em verde e até 4 ícones de recompensa (borda verde se dá conhecimento; tooltip com o item, pontos e valor na AH).
- Teste: /tmp/claude-0/t/t52.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.6-2026-10-07.zip.

## v1.18.7 — Fabricar pela fila confere a bolsa (pedido do Nazdru falhou)
- Causa (registro do Nazdru 07/10): Smuggler's Leather Tunic pede 15× Hide q1 (238513); só havia 3 q1 + q2 na bolsa. O addon mandava 15× q1 → o jogo recusa. A lista de compras conta o estoque de todos os personagens/banco do bando, então "não comprar" não garante material na bolsa de quem fabrica. Pela janela da Blizzard deu certo porque ela completa com q2.
- Scanner.FitToBags(tbl, parts): por espaço, mantém o planejado onde há; o que faltar vem da outra qualidade disponível (C_Item.GetItemCount com banco, banco de reagentes e banco do bando). Confere também reagentes de uma qualidade só. Faltou → avisa "faltam materiais para X: item tem/precisa" e não tenta.
- CraftOrder e CraftItem usam CheckBags antes de CraftRecipe.
- Registro (/rr log): "fila: ..." para pegar, fabricar (reagentes enviados, concentração), entregar, resposta da entrega/soltar e erros do jogo (UI_ERROR_MESSAGE, UNIT_SPELLCAST_FAILED/INTERRUPTED) até 5 s depois do comando.
- Teste: /tmp/claude-0/t/t53.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.7-2026-10-07.zip.

## v1.18.8 — Lista do Auctionator se atualiza sozinha (como o CraftSim)
- Stock.lua: Stock.Terms(rows), Stock.LiveList(nome, kind, terms), Stock.RegisterListBuilder(kind, fn); LucroCraftDB.liveLists[nome] = { kind, sig }.
- Ao exportar (Fila → "Royal Revenue"; Mercado > Comprar → "Royal Revenue - Compras") a lista fica "viva": BAG_UPDATE_DELAYED / MAIL_CLOSED (1,5 s de espera) → recalcula o que falta (estoque recontado) e recria a lista com o mesmo nome se mudou. Item comprado por completo some; compra parcial baixa a quantidade; nada a comprar → DeleteShoppingList e aviso "tudo comprado". Persiste entre /reload.
- Queue.ExportAuctionator / Buy.ExportAuctionator usam QueueRows / BuyRows (mesmos geradores da atualização).
- Teste: /tmp/claude-0/t/t54.lua. Backup: LucroCraft_backups\RoyalRevenue-v1.18.8-2026-10-07.zip.

## v1.19.0 — DRE reestruturada (modelo contábil) + Gear Upgrade
Estrutura (Livro > DRE):
1. Receita operacional bruta: 3.1/3.2 atividades (ouro + itens a valor de mercado), 3.3 comerciais (AH bruto, vendedor, pedidos, troca, outras).
2. (-) Deduções: 3.4.01 comissão da AH (5%).
3. (=) Receita operacional líquida.
4. (-) CPV (decisão do Rafael: por consumo): 4.0.01 material gasto em pedidos, 4.0.02 material gasto na fabricação própria, 4.0.09 "ah" antigo (compras + depósitos antes da v1.19).
5. (=) Lucro bruto + margem bruta.
6. (-) Despesas operacionais: 4.1 Manutenção (reparo), 4.2 Logística (voos), 4.3 Compras para uso (vendedor não-reagente, item comprado na AH via PlaceBid), 4.4 Taxas e serviços (4.4.07 depósito da AH, correio, treinador, transmog, barbeiro, taxa de pedido, troca), 4.5 Consumíveis usados (só dias v2), 4.6 Gear Upgrade, 4.9 Outras.
7. (=) Resultado operacional (EBIT). 8. (=) Lucro ou prejuízo líquido (= EBIT; sem juros nem impostos no jogo) + margem líquida.
Fora do resultado: 5.4 Material comprado para o estoque (5.4.01 AH commodity, 5.4.02 reagente no vendedor), transferências, ajustes.

Captura nova (Ledger.lua):
- AH: ganchos PostItem/PostCommodity → "ahdep"; Start/ConfirmCommoditiesPurchase → "ahbuy" (estoque); PlaceBid → "ahitem". Sem marca (15 s) → "ahbuy".
- Vendedor: gancho BuyMerchantItem; reagente de profissão (GetItemInfo 17º retorno) → "vendmat" (estoque), senão "vendor".
- Craft (todo craft, não só pedido): TRADE_SKILL_CRAFT_BEGIN guarda as bolsas; UNIT_SPELLCAST_SUCCEEDED da receita + BAG_UPDATE_DELAYED → gasto a valor de mercado = CPV (d.cpv.orders/craft, d.cpvProf[profissão], act orders cost.mat por pedido); produzido → c.made. Item de c.made gasto depois sai sem custo (inclusive como consumível). Receita fica "armada" 15 s para crafts em sequência.
- day.v2 = true: dias com o controle novo. CPV e consumíveis na DRE só desses dias (evita contar duas vezes com o "ah" antigo).
- Ledger.DRE: cpv, grossProfit, grossMargin, netIncome, netMargin, stock, cashOut (todo ouro pago; usado no Fluxo de caixa e nas conciliações no lugar de d.out).
- Centros de custo (liga/desliga) continuam: CPV pedidos por item, CPV fabricação por profissão, reparo por atividade (+ Sem origem), consumíveis por atividade.
- NPC com conta fixa: Ledger.NPC_CAT = { Cuzolth = "upgrade" } (+ LucroLivroDB.config.npcCat). Migração única fixNpc1: 194 lançamentos antigos do Cuzolth (4.9.01) → 4.6.01 Gear Upgrade, dias corrigidos (8.140g em 30 dias na base de 07/10).
- Teste: /tmp/claude-0/t/t55.lua (DRE com dados reais), t56.lua (CPV de craft + c.made).

## v1.19.1 — Reclassificação dos lançamentos antigos (casada com o TSM)
- Livro/Reclass.lua (ns.RECLASS1, 461 linhas): gerado offline casando cada lançamento 4.3.02/4.3.01 do diário (desde 01/10) com o csvBuys do TSM de todos os reinos (Goldrinn, Medivh, Illidan, Stormrage, Azralon), mesmo personagem, janela -20 s/+5 s, somando até cobrir o valor. Commodity/reagente (Multiple Sellers, qtd > 1 ou item de receita) → ahbuy; item avulso → ahitem; sem compra → ahdep. Resultado: material 98.958g, itens de uso 9.736g (enchant scrolls, armor kit, receita, arma), depósitos 1.353g (302), vendedor material 6g. Sobram ~94g no "ah" antigo.
- FixReclass (uma vez, LucroLivroDB.fixReclass1): troca o código no diário e move o valor de day.out.ah/vendor para a chave nova.
- Corte do controle de consumo: LucroLivroDB.v2From = dia seguinte à instalação; dias anteriores ficam sem v2 (o dia da troca teve crafts sem registro).
- Dia antigo: material comprado (ahbuy/vendmat) entra no CPV do dia da compra (4.0.08 "Material comprado (antes do controle de consumo)"), não no estoque. Collect → t.stockLegacy; DRE: cpvLegacyMat + cpvLegacyAH; estoque = compras de material só dos dias v2.
- DRE 30 dias na base de 07/10 22h: receita bruta 287.316g · CPV 99.058g · lucro bruto 184.048g (64,1%) · despesas 42.503g · EBIT/lucro líquido 141.545g (49,3%).
- Teste: /tmp/claude-0/t/t57.lua (sv11 = SV de 07/10 22:24Z), gerador rc.lua.

## v1.19.2 — Diferença não conciliada de 33.356g resolvida
Origem (tudo no dia 01/10, instalação):
- 30.320g: Riwariel e Drafael sem saldo de abertura em 01/10 (dia criado por correção antiga) → o personagem saía da soma de saldos mas os movimentos (7.961g + 22.359g) entravam na variação. Não era ouro perdido.
- 2.857g: Radunz 01/10 com inc.ahsale 3.014,62g no total do dia, mas só 157,84g no Diário — a correção v0.5.x (correio preso) passou os lançamentos para "Saque · Reclassified (stuck mailbox)" no Diário e não tirou do total do dia → vendas na AH contadas duas vezes.
- 200g: Nazdru 01/10 com transferência recebida de 200,39g sem lançamento no Diário.
- 20,6g: "ah" antigo sem lançamento (Radunz 9,49g, Nazdru 11,14g).
Prova: o saldo corrido do Diário do Radunz em 01/10 (abertura + lançamentos com ouro) fecha exatamente no cashClose (225.551,51g), e bate com o goldLog do TSM.
FixCashDays (uma vez, fixCash1): para cada dia em que o total NÃO fecha com o saldo e o Diário fecha, as contas 3.3, 4.x/5.4 e transferências passam a valer o Diário (venda de item de atividade ao vendedor: 3.3.02 do Diário − inc.itemsale). Dia sem abertura: abertura = abertura do dia seguinte − movimento do dia. Ledger.DayMv(day). Resultado: diferença 0, todos os personagens conciliados. Receita bruta 30 dias cai ~3.000g (AH contada em dobro).
Cuidado aprendido: o Diário nem sempre está completo nos primeiros dias (Saalla 01/10 tinha 207g de vendas ao vendedor só no total) → só corrigir quando o Diário fecha e o total não.
Teste: t65.lua (debug FIX), t58.lua (fluxo de caixa), t66.lua (DRE).

## v1.20.0 — Investimento das profissões de coleta: modificadores por hora
Captura nova (Gather.lua):
- Nome do nó pelo UNIT_SPELLCAST_SENT (alvo) → rec.n; objectID do GUID → rec.o.
- Extras do nó: CHAT_MSG_LOOT do próprio personagem (LOOT_ITEM_SELF*/PUSHED*/CREATED*) até 45 s depois (120 s com Overload); desconta o que já veio no saque do nó; só classe 7 ou motes → rec.x (orbes do Lightfused/Primal, bichos do Wild, orbes do Overload).
- Overload: UNIT_SPELLCAST_SUCCEEDED com nome "Overload"/"Sobrecarg" → marca a coleta (até 20 s antes/depois) rec.ov e guarda o recarregamento (C_Spell.GetSpellCooldown) rec.ovcd.
- Gather.Classify(g): modificador pelo nome (Lightfused/Wild/Primal/Voidbound) ou pelo mote no saque (236949 Light, 236951 Wild, 236950 Primal, 236952 Void) — funciona para as coletas antigas; tipo Rich/Lush/Seam só pelo nome.
Análise: valor do nó = saque + extras; grupos por modificador/tipo/Overload; vs nó comum; Gather.NodesPerHour(prof) = ajuste do jogador (config.gatherRate) > medido (sessões, pausas > 5 min) > 60.
Tela (Investimento, profissão de coleta): "Por hora" com nós/h ajustável (-10/+10, "usar medido"), valor por hora, +10 nós/h; "Modificadores dos nós": % dos nós, valor/nó, vs comum, ganho/h = nós/h × % × delta, amostra; Overload por modificador (ganho × min(nós desse tipo/h, 3600/recarga)); Wild Perception (+150 Perception × 5 min de nós). Buffs temporários usam o mesmo nós/h.
Dados em 07/10: erva 127 coletas (Drafael, ~91 nós/h, 25 Lightfused pelo mote); minério 129 (~66 nós/h, 19 Lightfused, 2 Wild). Coletas antigas não têm os extras (orbes) → Lightfused subestimado até juntar coletas novas.
Teste: /tmp/claude-0/t/t67.lua.

## v1.21.0 — Coleta: usar buffs da bolsa, pontos de conhecimento em ouro/h, WoW Token no painel
- Buffs temporários (Investimento, coleta): contagem na bolsa (C_Item.GetItemCount), fundo verde = melhor de cada grupo (comida/frasco/pedra) entre os que você tem com saldo positivo ("USAR"), borda azul + "ativo" quando o buff do item está ativo (C_Item.GetItemSpell → C_UnitAuras.GetPlayerAuraBySpellID). Clique no ícone USA o item: Canvas:SecureItem (SecureActionButtonTemplate, type=item, pedra com target-slot = ferramenta da profissão via Gather.ToolSlot). Só cria/move fora de combate; redesenha em BAG_UPDATE_DELAYED / UNIT_AURA / PLAYER_REGEN_ENABLED.
- Pontos de conhecimento (coleta): Invest._ReadGatherSpec lê a árvore do jogo (C_ProfSpecs, sem CraftSim para coleta na Midnight); atributos tirados do texto do nó (por ponto) e dos dentes (GatherTextStats: Finesse/Perception/Deftness/Skill em EN/PT; flags montado/Overload). Próximo dente de cada nó: pontos, o que dá, ganho/h = atributo × valor de 1 ponto por nó (an.fin/an.per ÷ 100) × nós/h, e por ponto. Deftness/montado: entram via nós/h (texto explica). Perícia só se medida.
- Livro > Painel: card "WoW Token" (C_WowTokenPublic.UpdateMarketPrice a cada 5 min + TOKEN_MARKET_PRICE_UPDATED), variação vs. preço anterior (>1 h), resultado do período e caixa em fichas. LucroLivroDB.token = { price, prev, t, asked }.
- Teste: t68.lua (árvore simulada + buffs), t69.lua (painel).

## v1.21.1 — WoW Token movido para o topo da lista de compras
- Saiu do Livro > Painel. Agora é o primeiro grupo da lista de materiais em Mercado > Comprar (Buy.DrawToken), minimizável (Sell.Group, chave "buyToken" em config.sellCollapsed).
- Resumo no cabeçalho: preço + variação 24 h. Aberto: ícone (item 122284), preço, 24 h, faixa de 7 dias (mín/máx + barra de posição: verde perto do mínimo, vermelho perto do máximo), seu ouro em fichas (soma do lastMoney de todos os personagens).
- Buy.TokenPrice: C_WowTokenPublic.UpdateMarketPrice a cada 5 min + TOKEN_MARKET_PRICE_UPDATED; LucroCraftDB.token = { price, t, asked, hist = {t, p} por hora, 14 dias }.
- Teste: t70.lua.

## v1.21.2 — WoW Token como item comum
- O preço do C_WowTokenPublic vira amostra normal (Buy.Record(122284, preço)) no histórico de compras (LucroCraftDB.buyHist.items[122284]); o histórico da v1.21.1 (token.hist) é migrado uma vez.
- Linha do token igual à de um material: preço agora × típico 7 dias, selo (COMPRE/NORMAL/ESPERE), faixa dos dias da semana e melhor dia, custo de 1; "seu ouro = N fichas". Clique na linha → Buy.selected = 122284 → gráfico "Histórico de preço" embaixo (Sell.DrawHistory), como os materiais.
- Continua no grupo minimizável "WoW Token" no topo da lista. Amostra nova quando o preço muda ou a cada 10 min.
- Teste: t71.lua.

## v1.21.3 — Ícones que não carregavam
- V.ItemIcon (usado em todas as abas): aceita link ou id; se GetItemIconByID não devolve (item nunca visto pelo cliente, ex.: recompensa de pedido), tenta GetItemInfoInstant e pede o item (C_Item.RequestLoadItemDataByID); em ITEM_DATA_LOAD_RESULT/GET_ITEM_INFO_RECEIVED redesenha a aba aberta (lote, 0,3 s).
- Pedidos: id da recompensa tirado do próprio link (formato novo "|cnIQ1:|Hitem:...|h[]|h|r", às vezes sem nome); ícone calculado na hora de desenhar (não mais guardado no Eval); tooltip pelo id.
- KnowledgeOf: nome "[]" vazio cai para GetItemNameByID; item ainda não carregado não grava "não dá conhecimento" no cache; no desenho, recompensa sem avaliação é conferida de novo e soma em x.kp.

## v1.21.4 — Lista de compras: só bolsa + banco do bando; some ao comprar
- Stock.Usable(id) = C_Item.GetItemCount(id, false, false, false, true): bolsas (com a de reagentes) + banco do bando, leitura direta (sem cache/TSM). Alts e banco do personagem não contam (Rafael: não estão disponíveis para craftar).
- Queue.Shopping: tem = Stock.Usable; tooltip "Tem para usar N (bolsa · bando)" + "Em alts (não conta)". Faixa da lista: "descontando bolsa + banco do bando". Scanner.Usable (FitToBags) idem.
- Causa provável de não sumir: o estoque vinha do TSM (GetPlayerTotals), que atualiza depois do BAG_UPDATE_DELAYED → a recontagem via o número velho e não mudava a lista. Agora: leitura direta + passes em 1 s e 4 s; também COMMODITY_PURCHASE_SUCCEEDED, AUCTION_HOUSE_PURCHASE_COMPLETED, ITEM_PURCHASED, PLAYERBANKSLOTS_CHANGED, BANKFRAME_CLOSED.
- Aba Fila/Comprar aberta redesenha 1 s depois de BAG_UPDATE_DELAYED (lista da tela também encolhe).
- Teste: t72.lua (harness antigo; timers do Scanner ignorados no teste porque o rescan simulado esvazia as receitas).

## v1.21.5 — Lista de compras atualiza no ato da compra na AH
- Stock.lua: gancho C_AuctionHouse.ConfirmCommoditiesPurchase(itemID, qtd) guarda a compra pendente; COMMODITY_PURCHASE_SUCCEEDED confirma → Stock.Usable soma a quantidade comprada na hora (antes de chegar na bolsa) e AfterBuy recria a lista do Auctionator e redesenha Fila/Comprar. COMMODITY_PURCHASE_FAILED descarta. A soma sai sozinha quando a bolsa alcança base + comprado (ou 2 min).
- Item não-commodity (PlaceBid) continua pela bolsa (não dá o itemID na compra).
- Teste: t75.lua (harness_ah.lua com ConfirmCommoditiesPurchase).

## v1.22.0 — Lista de compras vai para Mercado > Comprar; compra direta; comprar × fabricar
- Auctionator fora da compra: botões "Lista no Auctionator" removidos da Fila e do Comprar (RecipeShop mantém o dele, receitas não são commodities). Stock.UpdateLists desligado e LucroCraftDB.liveLists apagado.
- Fila (aba Fila de craft): o painel da direita virou resumo (nº de materiais, total, 5 mais caros) + botão "Comprar em Mercado > Comprar".
- Comprar: grupo "Fila e pedidos" no topo (depois do WoW Token), feito de Queue.Shopping (fila + pedidos lidos/pegos; estoque = bolsa + banco do bando); os grupos do plano continuam embaixo.
- Compra direta (AH aberta): botão "Comprar N" na linha → C_AuctionHouse.StartCommoditiesPurchase → COMMODITY_PRICE_UPDATED → botão "Confirmar <total>" (vermelho se > 30% acima do típico; "x" cancela) → ConfirmCommoditiesPurchase → COMMODITY_PURCHASE_SUCCEEDED (amostra de preço gravada; Stock conta na hora). Falhas/sem oferta avisam no chat. Só commodities (GetItemCommodityStatus); preço vale 50 s. Cabeçalho mostra se a AH está aberta.
- Comprar × fabricar: Scanner.BuildCraftMap() (receita mais barata de qualquer personagem) → m.craft {unit, name, char}; fabricar < 97% do preço agora → selo azul "FABRIQUE", texto "fabricar Xg/un (-N%)" na linha, tooltip com quem fabrica e quanto economiza na compra.
- Teste: t76.lua.

## v1.22.1 — Mensagens do addon vão para a aba de chat "Log"
- Brand.lua: root.Out(...) escreve na aba de chat chamada Log/Logs/Royal Revenue/RR/Registro (ou a escolhida com /rr log <nome>, RoyalRevenueDB.logTab); sem aba assim, chat padrão. root.LogFrame() procura via GetChatWindowInfo (cache 30 s).
- Todos os print do addon (Craft/Core ns.Print e depuração, Alerts, Livro Core/Ledger/Minimap, Shell) passam por um print local = root.Out.
- /rr log mostra a aba em uso; /rr log <nome> escolhe outra.
- Teste: t77.lua.

## v1.22.2 — Pedidos: concentração mostrada e descontada do lucro
- Bug: "qualidade mínima inalcançável" no Flask of the Shattered Sun (Radunz). Queue.OrderPlan pedia a qualidade com applyConcentration=true, mas a API devolve a mesma qualidade (concentrationCost é o custo para subir 1 nível — o Scanner já tratava assim). Agora: com concentração = q0 + 1 se concentrationCost > 0. O craft do pedido também passa a usar a concentração certo.
- Queue.ConcPointValue(char, prof): valor de 1 ponto = maior r.perConc das receitas do personagem/profissão (custo de oportunidade: o que a melhor receita renderia com os pontos).
- Queue.OrderConc(x, c): concPts, concPer, concFrom, concValue; unreach. Eval (ao ler pedidos) desconta concValue do lucro; claim e SyncClaimed guardam. Pedido pego antes da versão: desconta na hora de desenhar.
- Tela: lista de pedidos "conc N" (azul) ou "qualidade inalcançável"; tooltip "Concentração (N pontos) −Xg" + de onde vem o valor por ponto. Fila (pedido pego): "concentração N (≈Xg)".
- Teste: t78.lua (188 pts × 5,74g/pt = 1.079g).

## v1.23.0 — Comprar: barra de listas + clique procura na AH
- Barra de listas no topo de Mercado > Comprar (config.buyList): "Plano de concentração" (padrão: só o personagem logado; caixa "Mostrar todos os personagens" = config.buyAllChars), "Fila de craft" (grupo da fila + pedidos) e "Consumíveis" (WoW Token como item comum + histórico; espaço para outros itens). Buy.Build filtra os grupos pela lista → cartões, melhor dia e horário são da lista escolhida. "Comprar para: N dias" só no plano.
- Clique num material: além do histórico embaixo, Buy.ShowInAH → AuctionHouseFrame:SetDisplayMode(Buy) + SelectBrowseResult({ itemKey = MakeItemKey(id) }) (abre a lista de preços do item na AH); plano B: escreve o nome na busca e pesquisa.
- Botão da Fila "Comprar em Mercado > Comprar" abre direto a lista "Fila de craft".
- Teste: t79.lua.

## v1.23.1 — Lista "Consumíveis": reposição do que cada personagem usa
- Buy.ConsGroups: lê o Diário do livro-caixa (conta 4.5.01 = consumível usado, com item e quantidade; só o que foi pago — o ganho de graça não entra) dos últimos 14 dias; ritmo pelo período jogado (3 a 14 dias); repor para N dias (3/7/14, config.consDays, padrão 7) − o que tem (bolsa/banco do personagem + bando). Grupo por personagem; "Mostrar todos os personagens" vale aqui também.
- "Esconder poções" (config.consHidePots): tira classe 0 subclasse 1 (poções), deixa frascos, comida, tambores, itens de reviver etc.
- WoW Token continua no topo da lista Consumíveis; linhas dos consumíveis iguais às de material (preço × típico, selo, dias, comprar direto, clique procura na AH, fabricar × comprar).
- Limite: só registra itens de classe Consumível (0) que somem da bolsa fora de vendedor/AH/correio/banco/troca; item com cargas que não some (ex.: aparelho de engenharia) não aparece.
- Dados de 07/10: Radunz 98 + 28 poções, 51 de 212264, frasco 241325 etc.; 11 personagens com consumo.
- Teste: t80.lua.

## v1.23.2 — Consumíveis: só masmorra, raide e imersão
- Ledger (consumível usado): o lançamento 4.5.01 grava a atividade (e.k = raid/dungeon/delve/world/...).
- Buy.ConsGroups: só conta lançamentos com atividade dungeon/raid/delve. Lançamentos antigos (sem e.k): atividade achada pela subconta do dia com o mesmo nome (h) e custo de consumível.
- Resultado em 07/10: some o uso de profissão/mundo (Radunz 98 + 28 de 241301/241305, chás/frascos de coleta do Drafael, 268954 do Madunz, 241307 do Zaubeber); fica Radunz 35 de 212264, frasco 241325, 243733, 242306; 8 personagens.

## v1.24.0 — Sugestão de consumíveis (abaixo dos usados, lista Consumíveis)
- Craft/Consum.lua (novo, depois de Buy.lua no TOC). Perfil do personagem ao entrar/trocar spec/equip (LucroCraftDB.charInfo[char] = role, atributo principal, ratings de crit/haste/mastery/vers, maior e 2º secundário, tipo de arma).
- Por personagem, o melhor de cada tipo (ids conferidos nos SVs em 08/10): frasco do maior secundário (Magisters 241323 maestria, Blood Knights 241325 haste, Shattered Sun 241327 crit, Thalassian Resistance 241321 vers); poção de combate (Recklessness 241289 se o maior secundário ≥ 15% acima do 2º, senão Light's Potential 241309); vida (Concentrated Silvermoon 271883/271884); mana (curador ou classe de mana com INT, Lightfused 241300/241301); comida (Hearty Royal Roast 242747 / Royal Roast 242275); arma (tanque/curador Oil of Dawn 243735/6; INT/hunter/ranged Thalassian Phoenix Oil 243733/4; impacto Weightstone 237367; lâmina Whetstone 237370); runa Void-Touched 259085.
- Itens de grupo (caixa "Itens de grupo" = config.consGroup, ou se o personagem já usou): Void-Touched Drums 244639, Emergency Soul Link 248486/269586, Void-Shrouded Tincture 241303, Cauldron of Sin'dorei Flasks 241319, banquetes Silvermoon Parade 255845 / Harandar Celebration 255846.
- Quantidade: horas em dungeon/raid/delve (day.time) nos últimos 14 dias → 1/h para frasco, comida, arma, runa; chefes mortos (act.n) → 1 poção de combate por chefe, 1 de vida a cada 2; tudo pelos dias de reposição (3/7/14). Mínimo 1.
- Qualidade: entre as do item, a melhor que custa até 50% acima da mais barata (Consum.Pick). Item já na lista de usados do personagem não repete.
- Linha mostra a categoria em azul ("Frasco · Maestria") + tooltip com o porquê. Cabeçalho "Sugestão · Personagem · X h e N chefes".
- Teste: t81.lua (Radunz BM simulado: 2,9 h e 37 chefes em 7,6 dias).

## v1.24.1 — Tambor e battle res pela classe
- Consum.HAS_LUST = Shaman, Mage, Hunter (pet), Evoker; HAS_BRES = Druid, Death Knight, Warlock, Paladin.
- Classe sem Heroísmo/Bloodlust → Void-Touched Drums sempre na sugestão; classe sem reviver em combate → Emergency Soul Link sempre. Quantidade = chefes/3 (mín. 1). A caixa "Itens de grupo" continua para invisibilidade, caldeirão, banquete (e tambor/Soul Link para quem já tem a habilidade).
- Ex.: Hunter → Soul Link; Druid/Paladin → tambor; Warrior → os dois; Shaman → Soul Link.

## v1.24.2 — Mago recebia tambor
- Causa: a caixa "Itens de grupo" estava marcada (config.consGroup = true) e ela forçava tambor/Soul Link mesmo para classe que tem Heroísmo/reviver.
- Agora tambor e Soul Link seguem só a classe (sem a habilidade → sempre) ou o histórico (já usou → aparece). A caixa vale só para invisibilidade, caldeirão e banquete.

## v1.24.3 — Pedido com todos os materiais no vermelho (beta tester) + tamanho da janela
- Causa provável: a qualidade do pedido era calculada só com os SEUS reagentes (GetCraftingOperationInfoForOrder recebia a tabela sem os do cliente). Com o cliente mandando tudo em qualidade máxima, a tabela ia vazia → qualidade baixa → "precisa de concentração" → o valor dos pontos (~200g) saía do lucro.
- Agora: Eval guarda os reagentes do cliente (x.custR = itemID, quantidade, dataSlotIndex) e OrderReagentsFull manda seus + do cliente para a API. Pedido pego antes desta versão sem essa lista e com tudo fornecido: não pede concentração. Claim/SyncClaimed guardam custR.
- Tooltip do pedido: "Sai sem concentração: ★N (reagentes do cliente + os seus)" e "O cliente mandou todos os materiais.".
- Tamanho da janela: botões A- / A+ na barra de título (5% por clique, 50–150%), /rr escala 80; vale para Craft/Mercado e Livro-caixa (RoyalRevenueDB.scale), mantém o canto de cima no lugar e cabe na tela.
- Teste: t83.lua.

## v1.24.4 — Lista de compras ignorava reagente de outra qualidade (beta tester)
- Causa: Queue.Shopping conferia o estoque só do item mais barato (qualidade de baixo); 6 mil da qualidade máxima no banco não contavam → mandava comprar a inferior.
- Agora Needs guarda todas as qualidades do espaço (x.qual) e o "tem" soma bolsa + banco do bando de todas (Stock.Usable de cada uma); tooltip em Comprar (lista Fila) mostra quanto tem de cada qualidade. O plano já somava as qualidades (m.ids).
- Lembrete: banco do personagem não conta (só bolsa + banco do bando), como pedido antes.
- Teste: t84.lua (6.000 da qualidade de cima → comprar 0).

## v1.24.5 — Banco do personagem logado conta
- Stock.Usable: bolsas + banco do personagem LOGADO (GetItemCount includeBank/includeReagentBank, sempre do personagem atual) + banco do bando. Alts continuam fora. Scanner.Usable (conferência antes de craftar) idem.
- Textos: "descontando bolsa, banco e banco do bando"; tooltip "N (bolsa+banco X · bando Y)".
- Teste: t85.lua (5 bolsa + 100 banco + 7 bando = 112).

## v1.24.6 — Warlock recebia pedra de afiar (poder de ataque) na sugestão de arma
- Causa: a escolha da arma dependia só do atributo principal lido (info.primary == 4); personagem ainda não lido (ou leitura sem atributo) caía no "else" → Refulgent Whetstone.
- Consum.lua: CASTER_CLASS (Mage, Warlock, Priest, Evoker) = sempre Intelecto → Thalassian Phoenix Oil (ou Oil of Dawn se curador). PHYS_CLASS (Warrior, Rogue, DK, DH, Hunter) = físico. Híbrido (Druida, Xamã, Paladino, Monge) sem leitura fica sem sugestão de arma até entrar no personagem. ReadMe: se a spec não der o atributo, usa o maior UnitStat (For/Agi/Int); classe caster grava 4.
- Poção de mana usa a mesma regra (classe de mana com Intelecto).
- Teste: t86.lua (Warlock sem leitura / com leitura errada → óleo; Priest curador → Oil of Dawn; Druida sem leitura → nada; Druida INT → óleo; Druida feral → weightstone; Rogue → whetstone).

## v1.24.7 — erro "secret string" em raide (Gather.lua:291, 3229x)
- Midnight: em combate/instância o nome do alvo do UNIT_SPELLCAST_SENT chega como valor secreto; o código comparava a2 ~= "" ANTES de conferir issecretvalue → erro a cada cast.
- Brand.lua: root.AnySecret(...) (true se algum argumento é secreto). Os handlers de evento que comparam argumentos ignoram o evento nesse caso: Gather (SENT/SUCCEEDED/CHAT_MSG_LOOT), Ledger (UNIT_SPELLCAST_* e CHAT_MSG_LOOT), Queue (craft concluído e registro de erros), Salvage, InvestView (UNIT_AURA), Consum (troca de spec).
- Teste: t88.lua (AnySecret) e t87.lua (todos os handlers com argumentos secretos, sem erro).

## v1.25.0 — otimização de desempenho (revisão do código todo)
Medido no harness com o SavedVariables real (sv11, 9 MB), base v1.24.7 → v1.25.0:
- Reprecificar todos os personagens (login e depois do scan da AH): 259 → 107 ms no total; pior passo 40 → 12 ms. BuildCraftMap não monta mais entradas/"é transmutação" de todo item (só de quem é consultado, SourceInfo); ns.IsTransmute guarda o resultado por linha (tabela fraca, confere nome/categoria; marcação manual sempre conferida).
- Profissão aberta: TRADE_SKILL_LIST_UPDATE chega a cada craft e disparava o scan completo (todas as receitas) a cada um. Agora (Core.lua): fabricando em sequência, espera 3 s sem eventos e não repete antes de 8 s (no máx. 30 s); abrir a janela ou trocar profissão/expansão escaneia logo. Teste t92: 10 crafts em 20 s → 0 scans extras (antes 10).
- Mercado > Comprar: 6,1 → 1,4 ms (Scanner.CraftMapAll guarda o mapa até o próximo Finalize).
- Comprar receitas: 29 → 18 ms (WeeklyValue de cada profissão uma vez por montagem; Invest.WeeklyValue base guardado por entrada até Scanner.gen mudar, troca de personagem ou 30 s).
- Livro-caixa: Painel 12 → 5,6 ms, DRE 8,8 → 3,0, Fluxo 10,4 → 4,4, Centros 12,1 → 4,6 (Collect+Merge+DRE do período atual e anterior guardados enquanto Ledger.rev não muda, máx. 10 s). Diário 93 → 26 ms: root.DayKey (date() com cache de 15 min) e listas por personagem já em ordem intercaladas em vez de ordenar ~9 mil lançamentos; resultado guardado por Ledger.rev.
- Preço: root.TSMPrice / root.AtrPrice (Brand.lua) guardam o valor do TSM/Auctionator por 60 s (Craft Pricing e Livro Price). Não aparece no harness (sem TSM); no jogo é a chamada mais cara das telas.
- Bolsas: root.BagCounts() = uma leitura por quadro para Livro (consumíveis, venda ao NPC, CPV do craft), Destruir e Baús (tabelas compartilhadas, só leitura; relidas a cada BAG_UPDATE). Classe do item (consumível?) guardada por itemID.
- ns.CharKey (Craft e Livro) e RealmKey (Own, RecipeShop) guardados na sessão. Ledger.rev sobe a cada evento do livro e no Tick.
- Testes: suíte inteira (88 arquivos) igual à v1.24.7 (só horários/linhas). Harness: GetTime avança 0,0001 s a cada FIRE (quadro novo); _ResetCharKey nos testes que trocam de personagem. Novos: t89 (Diário intercalado = varredura simples; fora de ordem cai no sort), t90 (custo dos eventos), t91 (reprecificação), t92 (agendamento do scan); prof.lua/prof2/prof3 = perfis.

## v1.25.1 — Comprar: anúncio absurdo (print do Rafael: Sienna Ink 11.111,06g, +591%, "Tuesday -106%")
- Causa: tinta com mercado vazio → o menor anúncio era um preço de provocação (11.111,06g). Ele virava o "agora", entrava na média dos 7 dias (típico 1.608g) e na média de cada dia da semana; o índice era média aritmética centrada → passava de −100%. A linha cobrava 14 × 11.111g (155.554g) mesmo com o selo FABRIQUE.
- Buy.Analyze: típico = MEDIANA dos mínimos diários dos últimos 7 dias; "dias em volta" (Around) também mediana; razão de cada dia em log, limitada a 1/3..3x; índice = média geométrica centrada (nunca abaixo de −100%). Faixas de horário usam a mesma razão limitada.
- a.outlier: agora > 2,5x o típico → selo ESPERE, preço em laranja + "anúncio fora do normal" e o típico; tooltip explica. Custo da linha = custo de fabricar se FABRIQUE, senão o típico (com anúncio absurdo) ou o agora. Economia de fabricar comparada com esse preço de referência e mostrada no máx. "-99%".
- Nome de item ainda não carregado ("item 274781"): V.ItemName pede ao servidor e redesenha a aba quando chega (como os ícones). Usado em Comprar, Fila, Plano, Vender e Receitas.
- Teste: t93.lua (14 dias a 20g com 3 dias de 11.111g e agora 11.111g → típico 20g, fora do normal, ESPERE, dias entre −21% e +93%). t2 (terça −10% / sábado +8%) continua igual.

## v1.26.0 — Consumíveis: botão de qualidade na barra "Sugestão" (pedido do Rafael)
- Causa: `Consum.Pick` escolhia a melhor qualidade comparando `GetItemCraftedQualityByItemInfo`, mas os consumíveis com 2 IDs (poção de vida, de mana, comida, óleo de arma, Emergency Soul Link, banquete) não são itens de qualidade fabricada — a API sempre devolve 0 para os dois, então a comparação nunca decidia e a função ficava sempre com `ids[1]` (a 1ª qualidade).
- 1ª tentativa (revertida: "ficou muito ruim"): mostrar as duas qualidades lado a lado em cada linha. Trocado por um botão só, na barra "Sugestão".
- Consum.lua: `Consum.Quality()`/`SetQuality(n)` (1 ou 2, `LucroCraftDB.config.consQuality`, padrão 1). `Pick(ids)` usa essa escolha quando o item tem as 2 (senão a única que existir). "Tem"/"precisa" somam as duas qualidades (uma vale pela outra), mas a linha mostra só a qualidade escolhida (`m.ids = { id }`, como antes da v1.26.0); `m.hasQuality` marca que esse consumível tem escolha.
- Buy.lua (`Render`): na barra "Sugestão", só o ícone da qualidade (`ns.QIcon`, o chevron de profissão, 1 ou 2 — sem caixa/texto). Clique abre um menu (`MenuUtil.CreateContextMenu`, com `CreateRadio` pra cada qualidade); sem `MenuUtil` (não devia acontecer no jogo), alterna direto entre as duas. Vale pra todos os personagens (configuração única). Linha de cada material com 1 ícone/preço/selo/custo/botão de comprar, como antes da v1.26.0.
- Teste: conferido com o SavedVariables real (sv11) — trocar a qualidade muda o item escolhido (poção de vida 271883 ↔ 271884, comida 242747 ↔ 242275) e a aba continua desenhando sem erro nas duas qualidades.

## v1.26.1 — janela Craft/Mercado mudando de tamanho ao trocar de aba (pedido do Rafael)
- Causa: `UI.ApplyTabSize` (chamada em toda troca de aba) usava `math.max(w, minW)` com o mínimo de LARGURA da aba atual (`TabMinWidth`, diferente por aba: lista de receitas, fila ≥700, a maioria ≥760, configurações etc.) — mesmo já tendo um tamanho salvo (`LucroCraftDB.size`), a janela crescia na hora se a aba nova pedisse mais largura que a escolhida.
- `UI.ApplyTabSize`: com tamanho salvo, usa ele direto (só limitado pela tela, nunca pelo mínimo da aba); sem tamanho salvo (1ª vez), continua usando o padrão de cada aba como antes. O limite de redimensionar na mão (`SetResizeBounds`/`SetMinResize`) usa o menor entre o mínimo da aba e o tamanho atual, pra não forçar a janela a crescer até lá.
- A janela do Livro-caixa é outra (não compartilha o tamanho com Craft/Mercado) e já não tinha esse problema — não mudei nada nela.
- Teste: com `LucroCraftDB.size = {800,500}`, trocar entre Receitas, Configurações e Comprar manteve 800×500 nas 3 (antes a aba de Receitas/Comprar, que pedem mais largura, crescia a janela).

## v1.26.2 — mesmo tamanho nas janelas Craft/Mercado e Livro-caixa (pedido do Rafael)
- Causa: eram duas janelas com tamanho salvo cada uma na sua conta (`LucroCraftDB.size` e `LucroLivroDB.size`) — redimensionar uma não refletia na outra.
- Tamanho agora é um só, em `RoyalRevenueDB.winSize` (a tabela já compartilhada entre os dois módulos, usada pra idioma/escala/última aba). Cada janela continua com o próprio mínimo (Craft: o da aba atual; Livro: 780×460 fixo) e o próprio máximo (tamanho da tela).
- Redimensionar a alça de uma janela aplica o novo tamanho na outra na hora, se ela já existir (`root.ApplyLivroSize()` / `root.ApplyCraftSize()`). Abrir o Livro-caixa (`OnShow`) também confere o tamanho compartilhado, pro caso de ter mudado com a janela fechada.
- `/rr reset`: volta as duas pro tamanho padrão de cada uma (limpa `RoyalRevenueDB.winSize`), e ao centro da tela (posição continua por janela, não é compartilhada).
- Teste: redimensionar o Craft pra 820×550 e chamar `ApplyLivroSize` deixou o Livro em 820×550 também; redimensionar o Livro e chamar `ApplyCraftSize` fez o Craft seguir (largura exata; altura limitada pela tela quando passa do que cabe, como já era antes).

## v1.26.3 — Receitas: curva ABC só com item vinculável à AH (pedido do Rafael)
- Antes, qualquer receita com venda/dia (`r.spd`) entrava na curva ABC e no % de vendas, mesmo que o item fabricado fosse vinculado (ao pegar ou ao bando/conta) e não pudesse ir pra casa de leilões de jeito nenhum.
- Scanner.lua: `ns.IsAuctionable(itemID)` olha o tipo de vínculo (14º retorno do `GetItemInfo`, mesma classificação já usada em Comprar receitas — `BIND_BOP` = 1/4, `BIND_WARBAND` = 7/8/9); item ainda não carregado não exclui por engano (assume vinculável até saber). `ApplyABC` marca `r.notAuctionable` e tira esses itens do total e da lista antes de calcular A/B/C e o % — igual já acontecia com item também obtido por coleta (`r.gathered`).
- UI.lua: tooltip novo explicando o "—" na coluna ABC quando é por causa do vínculo (separado do aviso de "também por coleta").
- O resultado fabricado continua sendo o item da própria receita (`r.itemID`) — isso já era garantido pela forma como cada linha da lista de Receitas é montada; o que faltava era só o filtro de vinculável.
- Teste: receita fabricando item vinculado (bind=1) com a maior venda/dia das três não participa da curva nem do %; as outras duas (sem vínculo) dividem 100% do % de vendas entre si normalmente.

## v1.27.0 — curva ABC = melhor uso da concentração (pedido do Rafael)
- Antes a curva ABC era só VOLUME: ordenava por vendas/dia da região e cortava A/B/C pelo acumulado das vendas. Não olhava lucro nenhum, então um item de giro alto e lucro ruim virava A.
- Agora entra na curva só receita que **dá lucro** (com concentração, `perConc > 0`, ou sem ela, `profit > 0`), cujo item **vai para a AH** (v1.26.3) e que tem **giro** (`minSoldPerDay`). Métrica = **ouro por ponto de concentração**: a ordem é a prioridade de gasto dos pontos e o corte A/B/C é pelo % acumulado desse ouro/ponto. A = onde a concentração rende mais.
- Receita que lucra **sem gastar concentração** (ex.: quase toda a Culinária) não disputa pontos: entra como A (`r.abcFree`), e no `Recommendable` vale pela regra de giro, como já era com item de coleta.
- Receita que só lucra COM concentração continua dentro (ex.: Light's Potential: −6,4k sem concentração, +2,1 ouro/ponto com ela) — o filtro de "sem lucro" olha os dois casos, não só `profit`.
- `r.abcShare` = parte da receita no ouro/ponto da profissão (tooltip). `r.spdShare` continua sendo o % de VENDAS, que é o que o `recoMinShare` filtra — nada mudou nessa configuração nem no tooltip de vendas/dia.
- **Por que não ponderar por vendas/dia** (testado e descartado): `spd`/`concSpd` são da REGIÃO inteira (10 mil a 270 mil/dia), não o que você consegue vender. Usando "vendas/dia × lucro" como peso, o Bouquet of Herbs (0,3 ouro/ponto, 270.218 vendas/dia e ainda limitado a 2 cargas) ficava com 85,3% do "lucro da profissão" e a curva degenerava para A=28, B=0, C=1 na Alquimia. Com a métrica de ouro/ponto ele vai para C, que é o certo: é o pior uso possível de concentração.
- Teste (SavedVariables real, sv11, Radunz): Alquimia A=16 B=4 C=5 (fora: 14 sem lucro/sem giro); Culinária A=12 (todas livres, a profissão não usa concentração); Escrivania A=16 B=4 C=2. As melhores da Alquimia por ouro/ponto: Liquid Luster 4,4 · Haranir Phial of Perception 3,1 · Potion of Recklessness 3,0. As piores: Bouquet of Herbs 0,3 e Composite Flora 0,2, as duas em C. O Plano de concentração continua montando para os 16 personagens/profissões e passou a escolher Liquid Luster no Radunz.

## v1.27.1 — curva ABC por ITEM, não por receita (print do Rafael: Light's Potential Q1 como A)
- Causa: a lista de Receitas mostra uma linha por RESULTADO (`UI.Variants`: `base` Q1, `conc` Q2, `mix`, revenda NPC), mas `r.abc` ficava na receita salva e as views herdam tudo por `__index` — então as duas linhas mostravam a mesma classe. O Light's Potential Q1 (item 241309, −6,4k de prejuízo fabricado) aparecia como A porque a receita tinha entrado na curva pelo Q2 (item 241308, +2,1 ouro/ponto com concentração).
- `ApplyABC` agora classifica cada resultado pelo SEU item: `r.abc`/`r.abcFree` = resultado base (pelo lucro do craft normal, `r.itemID`), `r.concAbc`/`r.concAbcShare` = resultado com concentração (curva do ouro/ponto, `r.concItemID`), `r.mixAbc` = qualidade de cima com reagentes melhores (`r.mix.itemID`).
- `UI.Variants`: a view `conc` sobrescreve `abc`/`abcShare` com os campos de concentração e o vínculo do item de cima (`concNotAuctionable`); a `mix` usa `mixAbc`; a revenda NPC é sempre A (só existe dando lucro e não gasta concentração).
- `Recommendable(r, forConc)` escolhe o campo pelo resultado pedido: com concentração olha `concAbc` (Plano e Investimento), sem concentração olha `abc`.
- Também corrigido: receita SEM `concItemID` sai no mesmo item do base, então o vínculo do resultado com concentração é o do item base. Antes o teste do vínculo só valia quando os ids eram diferentes, e um item vinculado entrava na curva de concentração (`concAbc = A`) mesmo fora da AH.
- Teste: t94.lua — Light's Potential base (item 241309, prejuízo) fica sem classe e o Q2 (241308) é A com 4,4%; Liquid Luster lucra nas duas (base A livre, Q2 A com 9,1%); Bouquet of Herbs base A livre e Q2 em C (0,3 ouro/ponto); `Recommendable` devolve "classe sem lucro" para o base e `true` para o conc da mesma receita; item vinculado fica fora dos dois (`abc` e `concAbc` nulos). Alquimia: conc A=16 B=4 C=5, 6 bases lucrativos livres, 14 fora.

## v1.28.0 — Receitas: abas Concentração / Sem concentração, fim da divisão por volume (pedido do Rafael)
- A divisão por VOLUME saiu: as seções "Volume" (lucro vem da quantidade, a partir de X vendas/dia) e "Baixo volume, alto lucro" viraram um grupo só, **Com lucro**. A lista agora tem 3 seções: Com lucro · Sem lucro · Receitas desconhecidas (`SECTIONS`, `UNKNOWN = 3`, `NOPROFIT = 2`).
- Abas novas no estilo da barra de listas do Mercado > Comprar, entre a linha de controles e os cabeçalhos: **Concentração** e **Sem concentração** (`LucroCraftDB.config.recipeList`, padrão "conc"; `UI.RecipeList`/`UI.SetRecipeList`). A aba ativa fica em dourado com a contagem de receitas com lucro.
- O que cada aba lista (por RESULTADO, aproveitando as views da v1.27.1): **Concentração** = só os resultados que gastam concentração (`variant == "conc"`, a qualidade de cima); **Sem concentração** = o resto (craft normal/qualidade baixa, reagentes superiores, revenda de NPC). Vale também para as receitas desconhecidas.
- Layout desceu 30 px para abrir espaço da barra: cabeçalhos −82 → −112, lista −102 → −132, cálculo de linhas `altura − 128` → `− 158`. `frame.listBar` entrou em `recipeWidgets` (aparece/esconde junto com a aba Receitas) e as abas se redimensionam na `UI.Layout` acompanhando a largura da janela.
- `config.collapsed` migrado uma vez (`secMig7`): Volume + Baixo volume viram o grupo 1 (só fica minimizado se os dois estavam), Sem lucro 3 → 2, desconhecidas 4 → 3.
- `volumeMinSpd` continua existindo, mas só ancora a COR da coluna Vendas/dia — a configuração foi renomeada para "Bom volume a partir de (vendas/dia)" e o texto de ajuda não fala mais de seção.
- Teste: t95.lua — aba Concentração 25 com lucro / 5 sem lucro / 1 desconhecida, só variantes `conc`; aba Sem concentração 10 / 51 / 3, só variantes `base`; 0 linhas na aba errada nas duas; e a mesma receita (Light's Potential) aparece com o resultado certo em cada aba (base item 241309 sem classe e prejuízo, conc item 241308 classe A com lucro).

## v1.29.0 — concentração com o ícone do jogo, pedido "sem concentração" e ícone do Moxie (print do Rafael, Madunz)
- **Bug do pedido** (print: dois "Potion of Recklessness", um com `conc 177` e outro sem nada): o addon só calculava concentração quando o pedido exigia qualidade mínima maior que 1 (`Eval`: `(o.minQuality or 0) > 1`). Os dois pedidos são da MESMA receita (recipeID 1230859, `concCost` 179, `quality` 1, `maxQuality` 2): o do Auctioneer Jenath tem `minQuality = 2` (precisa subir de qualidade) e o do Astalor Bloodsworn tem `minQuality = 1` (aceita a qualidade de baixo). O jogo e o CraftSim mostram o custo de concentração nos dois, porque a receita tem o custo de qualquer jeito.
  - `OrderConc` agora cai no custo da receita escaneada quando a concentração não é obrigatória, e marca `x.concOpt`. O lucro **só desconta** os pontos quando a concentração é obrigatória (opcional você escolhe se gasta) — a linha e o tooltip dizem "(opcional)" e explicam.
  - Receita que já sai na qualidade máxima continua sem mostrar nada (concentração não ajuda).
- **Ícone da concentração**: `ns.ConcTexture`/`ns.ConcStr` (Pricing.lua, do lado do `ns.QIcon`) pegam a MOEDA de concentração da profissão (`C_TradeSkillUI.GetConcentrationCurrencyID` → `C_CurrencyInfo.GetCurrencyInfo().iconFileID`), que é exatamente o que o jogo e o CraftSim usam. Sem a API ou com profissão desconhecida, fica só o número (como antes). Aplicado em: coluna Conc e tooltip da lista de Receitas, barra e tooltip do Plano, "SEGURE até X", linha/tooltip dos pedidos e da fila, Investimento ("Concentração que custa hoje") e a projeção da aba Destruir.
- **Moxie sem ícone**: as recompensas de patrono vinham como `|Hcurrency:ID|h` (Moxie é moeda, uma por profissão — 3256 Alquimia … 3266 Alfaiataria), mas o código só extraía `item:(%d+)` do link, então ficava sem id, sem ícone e sem nome. Agora lê `currency:(%d+)`, usa o `iconFileID` da moeda no ícone, `SetCurrencyByID` no tooltip e o nome dela na lista de recompensas.
- Teste: t96.lua — `ConcStr` com e sem a API (só o número no fallback, ícone + valor com ela, só o ícone quando não passa número); pedido com `minQuality` 2 → obrigatória (`concPts` 177, `concOpt` nil), com `minQuality` 1 → opcional (`concPts` 179, `concOpt` true), receita já no máximo → nada; e o lucro descontando só a obrigatória.

## v1.30.0 — cada aba de Receitas com a sua curva ABC (pergunta do Rafael)
- Pergunta: "cada aba (Concentração e Sem concentração) deve ter sua própria curva ABC, isso acontece?" — **não acontecia**. A aba Concentração tinha a curva do ouro/ponto (A=16 B=4 C=5 na Alquimia do Radunz), mas a aba Sem concentração jogava tudo que dava lucro em A (`abcFree` da v1.27.1, "não gasta concentração = lucro livre"): A=6, B=0, C=0, sem `share`. O Wondrous Synergist (94,2% de margem, 56g/craft) e o Haranir Phial of Finesse (3,6%, 3g/craft) eram os dois "A".
- Agora cada aba tem a SUA curva, porque o recurso escasso é diferente: **Concentração** = ouro por ponto de concentração (`r.concAbc`, como na v1.27.0); **Sem concentração** = **margem** (lucro ÷ custo do material, `r.abc`/`r.mixAbc`), que é o ouro que volta por ouro parado em reagente. As duas usam os mesmos cortes `abcA`/`abcB`.
- O resultado `mix` (qualidade de cima com reagentes melhores) também não gasta concentração, então entra na mesma curva da margem (`r.mixAbc`/`r.mixAbcShare`).
- Receita lucrativa sem custo conhecido (não dá para calcular margem) continua como A, com o tooltip explicando.
- `Recommendable` deixou de dar bypass nos resultados sem concentração: agora eles valem pela classe da curva da margem, como os de concentração valem pela do ouro/ponto. Item de coleta (`gathered`) continua fora das duas, pela regra de giro.
- Descartada a métrica "vendas/dia × lucro" também nesta aba: pelo mesmo motivo da v1.27.0, o Bouquet of Herbs (270.218 vendas/dia na REGIÃO) sozinho ficaria com quase todo o total e a curva degenerava para A=1, C=5.
- Teste: t97.lua — Alquimia do Radunz: Concentração A=16 B=4 C=5, Sem concentração A=3 B=2 C=1; a ordem da curva da margem (Wondrous Synergist 94,2% → Haranir Phial of Finesse 3,6%); e a mesma receita com classe diferente em cada aba (Bouquet of Herbs A sem concentração com 43,9% de margem, C com concentração com 0,3 ouro/ponto; Wondrous Synergist A e B).

## v1.30.1 — metade da lista de Receitas sem texto (print do Rafael, Uriuri/Couraria)
- Print: o grupo "Sem lucro" dizia "46 · 1–40 de 46", mas só ~9 linhas apareciam com texto; abaixo delas iam ~30 linhas só com ÍCONE e a zebra, sem nome nem números.
- Causa: `sec.MakeRow` cria as FontStrings das colunas com largura e alinhamento, mas **sem ponto de ancoragem** — quem ancora é o `UI.Layout` (`fs:SetPoint("LEFT", row, "LEFT", x - 12, 0)`). As linhas criadas no início (`for j = 1, cfg.rows`) pegam o `UI.Layout` que roda logo depois, mas o `UI.LayoutRows` cria linhas NOVAS quando uma seção ganha mais espaço (`for k = #sec.rows + 1, n do sec.MakeRow(k) end`) e ele roda DENTRO do `UI.Refresh`, depois do `UI.Layout`. FontString sem âncora não desenha: sobrava o ícone (que tem ponto próprio) e a zebra.
- Era um problema antigo (qualquer seção que crescesse além das linhas iniciais), mas a v1.28.0 deixou evidente: com 3 grupos em vez de 4, o "Sem lucro" da aba Sem concentração passou a receber ~40 espaços tendo só 5 widgets criados no começo.
- `UI.Layout` agora guarda a geometria das colunas em `frame.colGeom` (chave, largura, x, e quais estão ocultas) e o `MakeRow` aplica essa geometria na linha que acabou de criar. Sem mudar nada do layout.
- Conferido também o caminho do ícone de item (pedido do Rafael): `V.ItemIcon` já usa `C_Item.GetItemIconByID` (resolve item fora do cache), cai no 5º retorno do `GetItemInfoInstant`, pede `C_Item.RequestLoadItemDataByID` e redesenha quando o item chega — a interrogação (134400) só aparece sem itemID. O caso real da interrogação com "30" em cima era o Moxie, corrigido na v1.29.0 (era moeda, não item).
- Teste: t98.lua — janela de 1200 px cria 6 linhas novas e todas herdam a largura da coluna Receita (250), em vez de ficarem sem âncora; e o link `|Hcurrency:3256|h` resolve para o ícone da moeda em vez da interrogação.

## v1.31.0 — Pedidos de fabricação em tabela com colunas (pedido do Rafael)
- A lista era uma linha solta por pedido: ícone, nome, um subtexto com tudo junto ("Patron · Nome · +1 conhecimento · conc 162"), ícones de recompensa colados no nome, o lucro e o botão. Virou **tabela com cabeçalho e colunas alinhadas**: Item · Custo · Recompensa · Lucro · Reagentes · Tempo · Pegar pedido.
- **Item**: ícone do item fabricado e, logo em seguida, o nome na cor da qualidade (`GetItemQualityColor`), sem nada entre os dois nem por cima; o patrono ficou como subtexto. Nome longo trunca na largura da coluna.
- **Custo**: o que sai do seu bolso (só os materiais que VOCÊ fornece), com a lista item a item no tooltip.
- **Recompensa**: comissão líquida (comissão − consórcio + itens) e, abaixo, os ícones — conhecimento primeiro, depois Moxie e os itens —, cada um com a quantidade sobreposta e tooltip.
- **Conhecimento**: saiu do subtexto "+1 conhecimento" e virou ícone de recompensa (atlas `Professions_Icon_FirstTimeCraft`, o mesmo que o CraftSim usa) com a quantidade no canto e borda verde.
- **Reagentes**: ícones dos reagentes que você fornece, com a quantidade sobreposta; **a concentração entra como mais um reagente** (ícone da moeda de concentração da profissão + pontos), saindo do subtexto. Quantidade em **vermelho** quando falta reagente (`Stock.Usable`) ou concentração (`Plan.EstimatedConc`).
- **Tempo**: tempo restante do pedido (`expirationTime`, que já vinha do jogo e não era usado) — vermelho abaixo de 1 h, amarelo abaixo de 1 dia.
- **Ordenação**: clique no título ordena (Item, Custo, Recompensa, Lucro, Tempo); clicar de novo inverte. Guardado em `LucroCraftDB.config.orderSort`, padrão lucro decrescente.
- **Só um pedido pego por vez** (pedido do Rafael): com um pedido já reivindicado neste personagem, o botão dos outros fica desabilitado, com o tooltip explicando. A leitura dos pedidos e o `ClaimOrder` não mudaram.
- Visual.lua: `Canvas:Icon` ganhou `o.atlas` (ícone por atlas, p/ o conhecimento) e `o.countColor` (quantidade em vermelho); `Canvas:Button` agora volta sempre habilitado do pool (quem precisa chama `:Disable()`).
- Dois bugs de `and/or` encontrados no caminho (`a and b or c` cai no `c` quando `b` é falso): o comparador da ordenação invertia errado e o clique repetido no título não alternava a direção. Os dois viraram `if` explícito.
- Harness: `Enable`/`Disable`/`IsEnabled` nos widgets (eram noop), para dar para testar botão desabilitado.
- Teste: t99.lua — colunas em ordem sem sobreposição, tempo (expirado/15min/2h/2d), ordenação por cada coluna e a inversão no segundo clique, o desenho da tabela com títulos, e os botões "Pegar pedido" habilitados (2/0) sem pedido pego e desabilitados (0/2) com um pego.

## v1.31.1 — ajustes da tabela de pedidos (print do Rafael)
- **Colunas por cima do nome**: as larguras eram fixas e o `itemW` tinha um `math.max(120, ...)`. Com o painel em ~750 px a coluna Custo começava em x=80 enquanto o nome ia até x=126 — sobrepostos. Agora a coluna Item tem um mínimo garantido (170 px) e as OUTRAS encolhem proporcionalmente, cada uma até um mínimo próprio (`OCMIN`); o `itemW` nunca passa do começo da coluna Custo. Conferido de 520 a 1200 px de largura.
- **Ordem das colunas** (pedido do Rafael): Item · Custo · **Reagentes** · **Recompensa** · **Lucro** · Tempo · Pegar pedido. Antes Recompensa e Lucro vinham antes de Reagentes.
- **"Todas as ordens usam concentração"**: a coluna Reagentes mostrava também a concentração OPCIONAL (a da v1.29.0, que aparece quando o pedido aceita a qualidade de baixo) — ou seja, em quase todas as linhas. Agora só a concentração **obrigatória** (exigida pela qualidade mínima) vira reagente; a opcional continua no tooltip do item.
- **Número saindo do ícone**: a quantidade usava `NumberFontNormal` num ícone de 22 px e vazava por cima do ícone vizinho (no print virava "2.394", "8.294"). `Canvas:Icon` agora usa `NumberFontNormalSmall` em ícone pequeno ou número de 4+ dígitos, e abrevia acima de mil ("1,2k" / "12k"). O espaçamento entre ícones subiu de 23 para 25 px (recompensas) e 26 px (reagentes).
- Teste: t99.lua atualizado — colunas em 1200/750/520 px, sempre na ordem e sem o nome invadir a coluna Custo; e a concentração obrigatória virando reagente enquanto a opcional não.

## v1.31.2 — livro amarelo só no bônus de primeira fabricação (print do Rafael)
- O ícone `Professions_Icon_FirstTimeCraft` (o livro amarelo) estava sendo usado para QUALQUER recompensa de conhecimento, então aparecia em quase toda linha. Mas esse ícone é o de **primeira fabricação** — é para o que o CraftSim usa.
- `Queue.IsFirstCraft(r)`: lê `firstCraft` do `C_TradeSkillUI.GetRecipeInfo` ao vivo (a receita pode ter sido fabricada depois do último scan) e, sem a API, cai no `r.firstCraft` guardado no scan. Cache de 30 s.
- Scanner: a linha da receita passou a guardar `r.firstCraft` (do `info.firstCraft`), para valer também nos outros personagens.
- Na coluna Recompensa o livro só aparece quando a receita ainda não foi fabricada, com borda dourada e tooltip "Primeira fabricação". O conhecimento vindo de item de recompensa voltou a ser marcado pela **borda verde** no ícone do próprio item (que já aparece na coluna), em vez de um ícone separado.
- Teste: t99.lua ganhou a checagem — scan com/sem `firstCraft`, e o dado ao vivo do jogo prevalecendo sobre um scan desatualizado nos dois sentidos.

## v1.31.3 — Moxie finalmente com o ícone certo (print do Rafael, CraftSim x Royal lado a lado)
- Causa (achada no SavedVariables real do Saalla/Ferraria): a recompensa de Moxie **não tem `itemLink` nenhum**. O jogo manda `{ count = 30, currencyType = 3257 }`, enquanto as outras vêm como `{ count = 1, itemLink = "|cnIQ2:|Hitem:246448...|h[Artisan's Ledger]|h|r" }`. A v1.29.0 passou a ler `currency:(%d+)` do LINK — mas como não há link, continuava sem id, sem ícone e caindo na interrogação, com o tooltip genérico "Valor na AH: vinculado / sem preço".
- Agora lê `rw.currencyType` direto (o parse do link fica como reserva). O 3257 é o Moxie de Ferraria, o mesmo mapa que o CraftSim usa (3256 Alquimia … 3266 Alfaiataria).
- Visual.lua: `V.CurrencyIcon(id)` e `V.CurrencyName(id)` com cache, num lugar só — Queue.lua usa os dois em vez de repetir `C_CurrencyInfo.GetCurrencyInfo` em três pontos.
- Tooltip da recompensa: moeda mostra o tooltip da própria moeda (`SetCurrencyByID`) e a quantidade, **sem** a linha "Valor na AH" (que só faz sentido para item).
- Teste: t99.lua ganhou os 3 formatos reais de recompensa (item com nome, moeda por `currencyType` sem link, item com nome vazio ainda não carregado) — nenhum cai na interrogação.

## v1.31.4 — dois pedidos iguais, um sem o custo de concentração (print do Rafael, Madunz)
- Print: dois "Potion of Recklessness" quase idênticos, um mostrando concentração 177 na coluna Reagentes e o outro sem nada. Conferido no SavedVariables: **os dois têm `minQuality = 2`**, ou seja, os dois precisam de concentração — não era o filtro de "opcional" da v1.31.1.
- Causa: `Queue.OrderPlan` juntava três situações diferentes numa linha só — `if minQ <= 1 or not q0 or q0 >= minQ then return false ...`. O `not q0` é "**a API não respondeu a qualidade deste pedido**" (acontece quando o pedido não está aberto/selecionado na janela do jogo), e o addon tratava isso como "não precisa de concentração". Resposta errada e silenciosa, e que muda de pedido para pedido conforme o que o jogo tem carregado — daí dois pedidos iguais saírem diferentes.
- Agora os três casos são separados: `minQ <= 1` → opcional; `q0 >= minQ` → realmente não precisa; **`q0` nil** → cai no que o scan da profissão sabe (se a qualidade normal da receita não alcança a mínima e existe `concCost`, a concentração é obrigatória), marcando `x.concEst`. O número aparece com "(~)" no tooltip e a explicação de que é estimativa.
- `OrderConc` passa a receita (`c.row`) para o `OrderPlan` usar nessa reserva.
- Snapshot de diagnóstico (`LucroCraftDB.ordersDebug`): copiava só 3 níveis e truncava o resto em `"{...}"` — o itemID do reagente do cliente fica em `reagents[i].reagentInfo.reagents[j].itemID` e ficava escondido, o que atrapalhou este diagnóstico. Agora copia até 5 níveis.
- Teste: t99.lua — os 4 casos (API responde e falta qualidade → obrigatória; API responde e já alcança → opcional; **API não responde e minQ 2 → obrigatória, estimada**; API não responde e minQ 1 → opcional).

## v1.31.5 — revisão e otimização do que entrou da v1.26 à v1.31 (pedido do Rafael)
Revisão do código desta leva, medindo com `tests/prof.lua` e relendo as partes novas. O que foi encontrado:
- **`ns.IsAuctionable` sem cache** (v1.26.3): chamava `C_Item.GetItemInfo` até 2× por receita, e o `ApplyABC` roda em todo `Finalize` — reprecificação do login (todos os personagens) e depois de cada scan da AH. Com ~935 receitas salvas, eram ~1.800 chamadas de uma das APIs mais caras do jogo, por passada. O tipo de vínculo **nunca muda**, então agora fica em cache para sempre. Item ainda não carregado (a API devolve nil) não entra no cache, mas só é perguntado de novo depois de 30 s, em vez de a cada `Finalize`.
- **`ExcludedFromShare` lia a configuração por linha** dentro do loop do `ApplyABC`. A leitura saiu para fora do loop (é a mesma para todas as receitas) e a função, que só tinha esse uso, saiu.
- **`Canvas:Icon` quebrava atlas** (v1.31.0): o `SetTexCoord` era chamado DEPOIS do `SetAtlas`, sobrescrevendo as coordenadas da região do atlas — funcionava por acaso porque o `Professions_Icon_FirstTimeCraft` ocupa a textura inteira, mas qualquer atlas que seja um recorte apareceria errado. Agora o recorte de borda (0,07..0,93) só se aplica a ícone de item.
- **`FinalizeUnknown` não limpava `r.mixAbcShare`** (v1.30.0), diferente dos outros campos da curva.
- Procurei mais casos do `a and b or c` que já tinha mordido duas vezes na v1.31.1: os que sobraram no código novo são seguros (o termo do meio nunca é falso).
- Conferido que o resultado não mudou: t94 e t97 com os mesmos números de antes, e a suíte inteira igual.

## v1.32.0 — custo de concentração de uma qualidade com o custo de outra (print do Rafael, Devouring Banding)
- Print: a receita mostrava **concentração 180** e o jogo pedia **379**. A auditoria que o addon já grava (`/lucro audit`) entregou a causa: `enviado p/ API: slot 1: 1x 244636`, mas o reagente guardado na receita era o `244635`.
- Causa: no scan, a qualidade mais barata NA AH do Sin'dorei Armor Banding era a **q2** (69,16g), então a API calculou a operação com ela — perícia 440, concentração 180. Logo depois, o `ApplyCraftedReagents` viu que **fabricar a q1** sai por 63,30g e trocou o reagente — mas perícia, qualidade de saída e concentração **não eram recalculadas**. A receita ficava com o custo de uma qualidade e a concentração de outra.
- `RefreshOps` (novo, roda no `Finalize` logo depois do `ApplyCraftedReagents`): para as receitas em que a troca mudou a QUALIDADE (`r.opDirty`), refaz a operação e atualiza perícia, atributos, qualidade de saída, item de saída, custo de concentração e devolução da engenhosidade. A API só responde pela profissão aberta; nos outros personagens a troca é **desfeita** (volta para a qualidade da AH, com o custo dela), que é melhor do que misturar as duas.
- A receita passou a guardar `qIDs` (item de saída por qualidade), que o `RefreshOps` precisa quando a qualidade muda.
- Troca de reagente que **não** muda a qualidade (fabricar a mesma qualidade mais barato) continua como era, sem recalcular nada.
- Teste: t100.lua — reproduz a Devouring Banding com a q2 escolhida pela AH e a q1 mais barata de fabricar: com a profissão aberta vira reagente q1 + perícia 240 + concentração **379** (igual ao jogo); sem a API volta para q2 + 440 + 180 (consistente); e a troca de mesma qualidade não marca recálculo.

## v1.32.1 — equipamento de craft não postava na AH (relato do Rafael, Couraria)
- Relato: consumíveis postam normalmente, mas no equipamento fabricado de Couraria o botão Postar não fazia nada.
- Causa: o filtro da bolsa (`BagItems`) só olhava `info.isBound`, que é **falso** em equipamento "vinculado ao bando até equipar" — comum no craft de Couraria/Alfaiataria no Midnight. O item não está vinculado ainda (dá para mandar pelo banco do bando), então entrava na lista e ganhava botão, mas o jogo **recusa anunciar** na casa de leilões.
- O filtro agora usa o `ns.IsAuctionable` (o mesmo teste de tipo de vínculo da v1.26.3, que já tira esses itens da curva ABC): vinculado ao pegar (1/4) e vinculado ao bando/conta (7/8/9) não aparecem mais na aba Vender.
- `Sell.Post` ganhou mensagens separadas: as três falhas possíveis (item vinculado, item não encontrado na bolsa, sem preço) davam todas o mesmo "item não encontrado na bolsa (atualize a aba)", que não ajudava a entender o que estava errado.
- Teste: t101.lua — bolsa com poção, equipamento normal, equipamento vinculado ao bando e equipamento já vinculado: entram só os dois primeiros.

## v1.33.0 — Receitas: coluna Lucro/ouro e colunas de concentração só na aba delas (pedido do Rafael)
- Coluna nova **Lucro/ouro** na aba Sem concentração: o ouro de lucro para cada 1 de ouro gasto em material, que é o par do **Lucro/conc** da outra aba e a métrica que ordena a curva ABC daquela aba (v1.30.0). É a mesma razão da coluna Margem, em ouro em vez de porcentagem (94% → 0,94o). `UI.PerGold` devolve em cobre (razão × 10.000), senão o `FormatGold` mostraria "0,00o" para tudo.
- As colunas **Conc** e **Lucro/conc** passam a aparecer só na aba Concentração, e a Lucro/ouro só na aba Sem concentração: cada coluna ganhou um campo `tab` e o `VisibleColumns` filtra por ele, junto com o mostrar/ocultar que já existia no menu do botão direito.
- `UI.SetRecipeList` passou a refazer o layout além do refresh — as colunas mudam com a aba, e sem isso os cabeçalhos ficavam na posição da aba anterior.
- Coluna nova entra sozinha na ordem salva (o `ColCfg` já cuidava disso), logo depois da Lucro/conc; dá para mover e ocultar como as outras, e ordenar clicando no título.
- Teste: t102.lua — colunas certas em cada aba, o valor batendo com a margem (94% → 0,94o) e a ordenação pela coluna nova.

## v1.34.0 — aba Auditoria (relato do Rafael: "Alt+clique diz audit e não acontece nada")
- O Alt+clique **funcionava** — o problema era o destino. A auditoria sai pelo `root.Out`, que procura uma aba de CHAT chamada Log/Logs/Royal Revenue/RR/registro e aceita aba apenas **encaixada** (`shown or docked`): o texto ia para uma aba que não estava selecionada, então na prática "não acontecia nada". O addon nunca criou essa aba nem avisou que ela precisava existir.
- Aba nova **Auditoria** (10, no grupo Craft): mostra o cálculo completo da receita dentro da janela, sem depender de chat nenhum. Alt+clique numa receita enche a aba e **troca para ela**.
- `ns.AuditTo(query, alsoPrint)`: roda a auditoria recolhendo as linhas em `ns.auditOut` em vez de imprimir. O `print` do Core.lua ganhou um "sink" — com ele ligado as mensagens vão para a tabela, então `ns.Print` e os `print` internos são capturados sem reescrever as ~50 linhas do `Audit`.
- `/lucro audit <nome>` continua mandando o texto para o log (quem usa o comando espera isso) **e** passou a encher a aba, trocando para ela se a janela estiver aberta.
- Botão "Copiar p/ log" na aba, para jogar as linhas no chat quando quiser dar Ctrl+C.
- Nenhum arquivo novo no `.toc`: `/reload` basta, não precisa reiniciar o WoW.
- Teste: t103.lua — a aba existe e começa com a explicação; o Alt+clique coleta 26 linhas e troca para a aba **sem mandar nada ao log**; o comando manda as 26 linhas ao log.

## v1.34.1 — erro de aba que não chegava no BugGrabber
- O Rafael não conseguiu capturar um erro no BugGrabber. Motivo provável: o desenho das abas roda dentro de `pcall`, então o erro **não** vira erro de Lua — fica só escrito dentro da aba e some ao trocar de aba. BugGrabber/BugSack nunca veem.
- `RenderVisual`, `RenderPane` e o 2º desenho da aba Destruir agora registram a falha com `ns.Log` antes de mostrar o texto. O log fica no SavedVariables (`LucroCraftDB.log`, 300 linhas), então dá para investigar depois mesmo sem reproduzir.
- Sem mudança de comportamento: a aba continua mostrando o mesmo aviso.

## v1.34.2 — rastro do anúncio no log (Rafael: "não consigo postar o item no Uriuri, olhe os logs")
- O log não tinha **nada** sobre anúncio: todo o retorno do `Sell.Post` e dos eventos da casa de leilões ia por `ns.Print`, que cai na aba de chat — a mesma que pode nem estar visível (foi o que já tinha escondido a auditoria na v1.34.0).
- Agora cada tentativa de anunciar grava em `ns.Log` (SavedVariables): nome e id do item, se é equipamento ou commodity, bolsa/espaço, quantidade, preço e o resultado (chamada aceita ou o erro do `pcall`). As três falhas antes da chamada (item vinculado, não achado na bolsa, sem preço) também ficam registradas.
- Os eventos do jogo depois da chamada entram no log também: anunciado (`AUCTION_HOUSE_AUCTION_CREATED`), pedido de confirmação de preço (`POST_WARNING`) e recusa (`POST_ERROR`). É o que separa "o addon nem chamou" de "o addon chamou e o jogo recusou".
- Só registro: nenhuma mudança no comportamento do anúncio.

## v1.34.3 — anúncio de equipamento descartado em silêncio pelo limite da AH
- Com o rastro da v1.34.2 deu para ver o padrão: de 10 anúncios seguidos, **todas as 5 commodities saíram** e dos 5 equipamentos **só o primeiro** saiu. Os outros quatro registraram "chamada aceita" e **nenhum** evento de resposta — nem anunciado, nem erro, nem aviso.
- A casa de leilões limita as mensagens ao servidor e **descarta** as que passam do limite, avisando por `AUCTION_HOUSE_THROTTLED_MESSAGE_DROPPED` — evento que o addon não escutava. Daí o anúncio sumir sem rastro: o `pcall` devolve ok (a chamada foi feita) e o jogo joga a mensagem fora.
- Agora o addon escuta esse evento (registra no log e avisa no chat) e, antes de anunciar, confere `C_AuctionHouse.IsThrottledMessageSystemReady()`: com a AH ocupada, avisa para esperar 1 ou 2 segundos em vez de mandar um anúncio que vai ser descartado.
- Com isso o log passa a distinguir os quatro casos: o addon nem chamou · chamou e deu erro na hora · chamou e o jogo recusou (`POST_ERROR`) · chamou e o jogo **descartou** (limite).

## v1.34.4 — a diferença de 371.797,88 na conciliação do Livro ("verifique a diferença que tenho no meu ledger")
- Causa: `CheckAdjustment` recebe o último saldo gravado e lança a diferença como "ajuste de
  conciliação" quando o ouro real não bate (sessão que o jogo não salvou). O teste era `if last and
  now ~= last`, e **em Lua o `0` é verdadeiro**: num personagem cujo `lastMoney` havia sido gravado
  como 0 (o servidor ainda não tinha mandado o ouro no login anterior), o login seguinte calculava
  `diff = ouro - 0` e lançava um ajuste **do tamanho do saldo inteiro**. No Uriuri saiu 371.797,88 em
  09/10, num dia em que o caixa variou -3.445,95 — exatamente a diferença que aparecia na aba.
  O guard do login (`if GetMoney() == 0 and (saved or 0) > 0`) só esperava quando já existia saldo
  gravado, então era ele mesmo que semeava o `lastMoney = 0`, e tentava de novo uma única vez.
- O que mudou:
  - `Livro/Ledger.lua` `CheckAdjustment`: exige `last > 0 and now > 0`; nunca grava `lastMoney = 0`.
  - `Livro/Ledger.lua` PLAYER_LOGIN: `GetMoney() == 0` nunca vale no login (com ou sem saldo gravado)
    e agora tenta de novo a cada 5 s, por até 30 s.
  - `Livro/Ledger.lua` `Ledger.FixAdj0` (correção única, flag `LucroLivroDB.fixAdj0`): apaga o ajuste
    indevido do dia e do Diário. Remove só o que é demonstrável — o dia fecha SEM o ajuste e não fecha
    COM ele. Ajuste legítimo faz o contrário e fica.
  - `Livro/Locale.lua`: tradução EN do aviso de remoção.
- Resultado nos dados reais: os 15 personagens passaram a conciliar, diferença total 0,00 (antes
  -371.797,88, toda no Uriuri).
- Teste: t104.lua (ajuste indevido removido, ajuste legítimo intacto, as duas contas conciliadas,
  e a correção roda uma vez só).

## v1.34.5 — atributos do acessório fabricado diferentes dos da aba Investimento (print do Rafael)
- Causa: `LinkTier` (Craft/Invest.lua) só sabia ler a qualidade no formato **antigo** de link, pelo
  bônus 12499..12502. Medindo os 1.937 links `item:` do SavedVariables real, os dois formatos
  convivem:
  - antigo (78 links): bônus 12499..12502 = Q2..Q5 **e** modificador 38 = qualidade+3 (5..8);
  - Midnight (~1.800 links): nenhum bônus de qualidade, modificador 38 = **a própria** qualidade (1..5).
  Todo o equipamento de profissão atual é do 2º formato (bônus 3524, modificador 38:2..5), então
  `LinkTier` devolvia `nil` para todos — e quem chama lê `nil` como "já está na qualidade máxima"
  (`LinkTier(g.link) or BEST_TIER`). Efeitos:
  - a peça equipada era tratada como Q5, então **a melhoria "refazer na qualidade máxima" era
    descartada** (Invest.lua:861) e `sameUpgrade` nunca acendia;
  - `BuildCraftedLink` exigia o bônus antigo e devolvia `nil` sempre, matando o caminho reserva:
    candidato sem `outLink` do scan passava a mostrar os atributos do **item base** (qualidade mais
    baixa, que é o que o tooltip pelo itemID dá) — e o ícone prometia **★5 fixo** mesmo assim;
  - se o `BuildCraftedLink` chegasse a rodar, ainda gravava modificador 38 = qualidade+3 (8 para Q5),
    que é a convenção do formato antigo.
- O que mudou:
  - `Craft/Invest.lua` `LinkFields` (nova): quebra o link em campos uma vez só, respeitando o nº de
    bônus e o nº de modificadores (o `LinkTier` antigo varria o link inteiro com `gmatch`).
  - `Craft/Invest.lua` `LinkTier`: lê as duas convenções e devolve 1..5; `nil` só quando não há marca
    de qualidade nenhuma.
  - `Craft/Invest.lua` `BuildCraftedLink`: aceita o formato da Midnight e grava o modificador 38 na
    convenção do link-modelo (qualidade+3 no antigo, qualidade direta no novo).
  - `Craft/InvestView.lua`: o ★5 do ícone do candidato só aparece quando os atributos vieram do link
    na qualidade máxima; o tooltip passa a dizer de onde vêm (`★5` ou `(item base)`) e o aviso de
    "mesma peça refeita" informa a qualidade que você usa hoje.
  - `Craft/Locale.lua`: tradução EN do aviso novo.
  - `Craft/Invest.lua`: pontas de teste `Invest._LinkTier` e `Invest._BuildCraftedLink`.
- Teste: t105.lua (as duas convenções, link sem qualidade = nil, remontagem do link, e o efeito na
  decisão do Investimento: Q2/Q3 passam a oferecer refazer na Q5 e Q5 segue descartado).

## v1.34.6 — revisão e otimização das duas correções anteriores ("revise, otimize")
Revisão do que entrou na v1.34.4 e v1.34.5. Dois defeitos reais encontrados no meu próprio código,
mais duas otimizações.

- **`Ledger.FixAdj0` zerava o dia e deixava o Diário sujo** (defeito introduzido na v1.34.4).
  `day.adj` **acumula** (`d.adj = (d.adj or 0) + diff`), então um dia com dois ajustes guarda a soma e
  nenhum lançamento casava com `e.v == adj`: o dia era zerado e os lançamentos ficavam no Diário, que
  passaria a discordar do dia. Agora soma os lançamentos de ajuste do dia e **só mexe se a soma
  explicar exatamente o `day.adj`**; caso duvidoso fica intocado. (Na conta do Rafael havia um só, e
  a correção já rodou no jogo — flag `fixAdj0` gravada, `day.adj = 0`, Diário sem ajustes.)
- **`LinkTier` passou a custar caro e era chamado 3× por avaliação** (consequência da v1.34.5).
  Antes ele desistia num `gmatch`; agora quebra o link em campos. `EvalAgainst` o chamava 1× na
  entrada e 2× na linha do `sameUpgrade`. Agora calcula `myTier` uma vez.
- **`sameUpgrade` saiu do `a and b or c`.** A expressão era
  `same and (LinkTier(..) or BEST_TIER) < BEST_TIER and LinkTier(..) or nil` — funcionava, mas é
  exatamente o padrão que já custou três erros neste addon (regra 2 do CLAUDE.md). Virou `if` explícito.
  De quebra: o aviso em texto (Invest.lua, `"mesma peça que você usa, refeita em ..."`) já esperava
  `sameUpgrade` como número de qualidade desde sempre — ou seja, **aquele aviso nunca apareceu** antes
  da v1.34.5, o que confirma o diagnóstico.
- **`FindCandidates` retestava o mesmo itemID sem parar.** O `seen[id]` só era marcado para peça da
  profissão; item que não é peça caía no `C_Item.GetItemInfoInstant` **em cada linha de receita que o
  mencionasse**, e as receitas repetem muito o mesmo item de saída. Agora há um `notGear[profName]`
  que guarda a rejeição (só quando o cliente já sabe o `equipLoc`, para não cravar item sem dados).
- **`ToolStatOptions` para nas 3 opções** (só existem 3 stats). Já tinha entrado na v1.34.5; aqui só
  registrando, porque o custo de até 101 tooltips por ferramenta ficou escondido enquanto o
  `BuildCraftedLink` devolvia nil sempre.
- Teste: t104.lua ganhou dois casos — dia com **dois** lançamentos somando o total (remove os dois) e
  dia cujo Diário **não** explica o total (não toca em nada). O baseline v1.34.5 falha nos dois.

### Ressalva conhecida (não mexi)
`BuildCraftedLink` monta o link do candidato a partir do link da peça equipada e troca só o itemID e a
qualidade — o modificador 40, que é por item, continua sendo o do modelo. É o desenho original e só
vale como reserva (o `CraftedStats` prefere sempre o `outLink` que o jogo devolve). Para confirmar se
isso distorce algum tooltip precisa de teste no jogo.

## v1.34.7 — interface 120105 (patch 12.1.5 do jogo)
- O jogo subiu para **12.1.5** (build 70391, lido de `.build.info`), então a interface passa a ser
  `120105`. Conferido por duas fontes independentes: 29 addons instalados já declaram `120105`
  (incluindo o `!BugGrabber` do BigWigs) e os SavedVariables registram `12.1.5` / `70391`.
- `RoyalRevenue.toc`: `## Interface: 120105, 120100, 120007, 120005`. O valor novo entra **primeiro**
  porque o passo `Build release.json` do workflow extrai com `cut -d, -f1` — fora de primeiro, o
  release.json diria ao WowUp a interface errada.
- Validação do resto do `.toc`: os 35 arquivos listados existem e nenhum `.lua` de `Craft/`/`Livro/`
  ficou de fora (35 = 35).
- Validação contra o patch: zero erros do Royal Revenue no BugGrabber em todas as sessões (atual: 66;
  os 7 registrados são do Blizzard e de outros addons). Das 1.641 receitas, 1.641 calculam a operação
  normalmente; os 2 `opError` são iscas de pesca (profissão 2911), receitas sem níveis de qualidade,
  onde a API devolver nil é o correto — condição anterior ao patch.

## v1.35.0 — lista de compras abaixo da fila e exclusão de itens um a um (pedido do Rafael)
Pedido: "coloque a lista de compras abaixo da lista de craft, e quero que seja possível excluir da
lista ordens individuais... eliminar ordens que têm valor muito alto ou que o usuário não veja a
necessidade de fazer".

- **Lista de compras abaixo da fila.** Em janela com `W >= 900` ela ia para a direita (duas colunas,
  `twoCols`). Agora é sempre coluna única: fila em cima com a largura cheia, compras embaixo.
  Efeito colateral bom: o sub-canvas da fila passou de ~523px para ~946px, então a tabela de pedidos
  deixa de encolher — **coluna do nome de 85 → 290px** e a de reagentes de 70 → 132 (2 → 5 ícones).
  É o que muda o `t52` (9 → 12 ícones) e o `t99` (todas as colunas 28px à esquerda, ver abaixo).
- **Excluir uma fabricação do plano.** Antes só dava para desligar o plano inteiro (`incluir plano`):
  o item do plano mostrava o texto "plano" e nenhum botão. Agora tem um `x`. A chave é a mesma que o
  `Queue.Build` já usava para não repetir item que está na fila manual
  (`char#prof#recipeID#variant`), e vai gravada na linha (`it.skipKey`) para o botão não ter de
  remontá-la e arriscar divergir.
- **Excluir um pedido lido.** A tabela de pedidos só tinha "Limpar" (todos). Ganhou uma coluna `x`
  (`ODEL`, 20px, à direita do Pegar) — por isso as outras colunas andaram 28px (20 + `OGAP`).
  O filtro é aplicado no `Queue.ReadOrders`, então o pedido continua fora mesmo relendo os pedidos.
- **Fica gravado**, em `LucroCraftDB.queue.skip` (plano) e `.skipOrd` (pedidos, com data). Sem isso o
  plano reporia no `Refresh` seguinte e o pedido voltaria na próxima leitura, que é o que torna a
  exclusão útil. `skipOrd` é limpo depois de 30 dias (pedido expira em dias; não vale guardar para
  sempre).
- **Atende o objetivo pelo caminho certo:** a lista de compras é *derivada* da fila + pedidos, então
  não existe "excluir item da lista de compras" — o que gera a compra é a fabricação. Excluindo a
  linha, o material sai da lista sozinho. No teste: 9 → 4 materiais ao excluir uma fabricação.
- **Caminho de volta:** no fim da lista de compras aparece "Excluídos por você: N do plano · N
  pedidos" com o botão "Mostrar excluídos", senão o usuário se tranca fora do que escondeu.
- `Queue.Render` passou a guardar a geometria resolvida em `cv._layout` — o harness não registra
  `SetPoint`, então sem isso não havia como um teste afirmar que uma coisa está abaixo da outra.
- Teste: t106.lua (coluna do `x` em 3 larguras sem invadir nada; exclusão do plano grava, não volta no
  Build seguinte e encolhe a lista de compras; exclusão de pedido grava; contagem e restauração;
  e o empilhamento conferido em `cv._layout` a 960px, que é justamente a largura em que o código
  antigo abria duas colunas). Falha na v1.34.7.

### Pendência encontrada de passagem (não mexi)
`tools` de conferência de locale: 241 chaves `L["..."]` do módulo Craft não têm tradução EN —
`Buy.lua` (44), `Sell.lua` (41), `RecipeShop.lua` (27), `SecondProf.lua` (17), `UI.lua` (2) e outras.
É anterior a esta versão e contraria a regra 3 do CLAUDE.md. O `Livro` está completo (0 faltando), e as
12 chaves novas desta versão têm EN.

## v1.35.1 — concentração com coluna própria na tabela de pedidos (pedido do Rafael)
Pedido: "separa o uso de concentração da lista de reagentes, agora que tem espaço de uma coluna
própria para a concentração". O espaço veio da v1.35.0, que empilhou a lista de compras e devolveu a
largura cheia para a fila.

- Nova coluna **Conc**, entre Reagentes e Recompensa: `OCOL/OCMIN/OORDER` ganham `conc` (44px, mín. 34)
  e o `Queue.OrderCols` a posiciona na cadeia da direita para a esquerda.
- **Dois defeitos reais que o formato antigo escondia:**
  - a concentração era desenhada *dentro* da faixa de reagentes, sob a condição `gx <= gmax`. Num
    pedido com muitos reagentes o ícone simplesmente **não saía** — some justamente o número que mais
    pesa na decisão de pegar ou não o pedido. No teste, com 12 reagentes só 6 ícones cabem; agora a
    concentração aparece sempre, porque não disputa mais o espaço.
  - a concentração **opcional** nunca aparecia na tabela (a condição era `not x.concOpt`), só no
    tooltip do item. Agora aparece, com borda cinza em vez de azul para distinguir da obrigatória
    sem precisar passar o mouse.
- **Coluna ordenável** (`OSORT.conc`), como as outras: clicar no título ordena. A opcional conta como
  0, porque o pedido aceita a qualidade de baixo e ela não desconta do lucro — ordenar por "quanto
  custa de concentração" tem de ignorar o que não custa.
- Tooltip da obrigatória passou a mostrar "Desconta do lucro" com o valor, que antes só existia no
  tooltip do item.
- Pedido sem concentração mostra "-" em cinza, para a coluna não ficar ambígua entre "não usa" e
  "não calculado".
- **Correção de borda encontrada no caminho:** `c.itemW` usava `math.max(60, c.cost - OGAP - c.item)`.
  O piso de 60 era aplicado mesmo quando não havia 60px, e aí o nome do item passava **por cima** da
  coluna Custo. Virou `math.max(1, ...)`: sem espaço o nome encolhe em vez de sobrepor (o 1 evita
  largura 0, que no WoW significa "sem limite" e deixaria o texto transbordar). Era condição anterior
  — a coluna nova só antecipou o aperto, e aparecia abaixo de ~600px.
- Locale: `Conc` e `Desconta do lucro` (as duas com EN; os outros títulos da tabela já tinham).
- Teste: t107.lua (geometria sem sobreposição em 1200/946/750/520; ordenação com a opcional valendo 0;
  e a prova central — com 2 e com 12 reagentes, a concentração obrigatória **e** a opcional sempre
  somam exatamente 1 ícone). Falha na v1.35.0.
- Muda de propósito: `t99` (colunas deslocadas, 8 OK / 0 FALHA), `t52` (12 → 13 ícones: a
  concentração que antes era descartada) e `t106` (posição do Pegar a 750px).

### Anotação
`Craft/Locale.lua` tem `["Lucro"] = "Profit"` duplicada (linhas 275 e 1007), com o mesmo valor. É
inofensivo (a segunda sobrescreve a primeira com o mesmo texto) e não mexi.

## v1.35.2 — alvo de qualidade por tipo de cliente: NPC para no pedido, jogador vai até a máxima
Print do Rafael: um pedido de NPC pedia qualidade 4, o personagem já fazia qualidade 4 sem
concentração, e o addon mostrava custo de concentração do mesmo jeito. Regra dele:
"não é necessário usar concentração para atingir a qualidade pedida... porém essa regra somente é
válida para ordens de NPC; de player sempre devemos tentar atingir a qualidade máxima".

- Causa: `Queue.OrderPlan` **já acertava** — alcançando a qualidade pedida sem concentração, ele
  devolve "não obrigatória". O problema era o fallback do `Queue.OrderConc`, que nesse caso oferecia
  o custo de subir rumo à qualidade **máxima** e marcava como opcional (`x.concOpt`), sem olhar quem
  pediu. Para NPC isso é desperdício: ele paga o mesmo pela qualidade que pediu.
- O que mudou:
  - `Eval` marca `x.npc`: `o.orderType == 3` (Patrono). Conferido nos 8 pedidos reais do
    SavedVariables — todos `orderType=3`, com NPC nomeado e `npcOrderRewards`. Como reserva,
    `#rewList > 0` também marca NPC, porque só patrono paga recompensa em item/moeda.
  - `Queue.ClaimOrder` guarda `npc` no pedido pego, porque o `OrderConc` roda de novo na fila.
  - `Queue.OrderConc` só aplica o fallback "subir até a máxima" quando **não** é NPC.
  - Pedido pego antes desta versão não tem a marca: cai no `type` guardado (`== L["Patrono"]`).
  - Tooltip explica a regra: "Pedido de jogador: vale subir até a qualidade máxima" no caso opcional,
    e "Obrigatória para chegar na qualidade X que o pedido exige" no obrigatório.
- Comportamento final (t108):

  | quem pede | pede | personagem faz | resultado |
  |---|---|---|---|
  | NPC | q4 | q4 | **nada** (era 180 opcional) |
  | NPC | q5 | q4 | 180 obrigatória |
  | NPC | qualquer | q4 | **nada** (era 180 opcional) |
  | jogador | q4 | q4 | 180 opcional |
  | jogador | q5 | q4 | 180 obrigatória |
  | jogador | qualquer | q4 | 180 opcional |

- Teste: t108.lua (as 6 combinações acima + pedido antigo sem a marca, pelos dois tipos). Falha na
  v1.35.1 com `npc4=180`, que é exatamente o print.
- Muda de propósito, e serve de prova em dado que já existia: `t83` (pedido `orderType=3` pedindo q3
  com o personagem fazendo q3: `conc 351` → `conc nil`) e `t52` (13 → 12 ícones, a concentração que
  não precisa mais ser desenhada).

## v1.35.3 — o filtro de vendas da curva de concentração media o item errado (print do Rafael)
Print: Alquimia do Radunz, 382 pontos, 877,28g em 3x Refreshing Serum. "não está fazendo sentido
para mim dar quase 900g com somente 382 de concentração."

- **Os 877,28g estavam aritmeticamente certos.** Conferido insumo por insumo contra o
  SavedVariables: reagentes (5x 240991 + 8x 236761 + 3x 236770 = 31,85g) com preço concordante em
  **7 fontes**; `opMode = chosen reagents` sem erro, então os 129 pontos vieram da própria API do
  jogo com esses reagentes; venda do Q2 (50,00g) batendo com o `DBRegionSaleAvg` do TSM (51,14g) que
  aparece no tooltip do print; e a fórmula fecha: 50g x 6,80 itens x 0,95 − 30,41g = 292,43g por
  craft, x3 = 877,29g.
  - A divergência do TSM no print ("-221g de lucro") também se explica: o TSM não modela
    concentração, então precifica chegar na Q2 pelos **reagentes caros**. Pelo caminho caro o custo
    é 1.529,54g por craft (305,91g por item) contra 50g de venda = -255,91g por item. Mesmo sinal e
    mesma ordem de grandeza do que o TSM mostra. São duas estratégias diferentes, não um erro.
- **O defeito estava na ESCOLHA da receita, não no número.** `ns.Recommendable(r, forConc)` filtra
  por participação nas vendas da profissão (`recoMinShare`, 1% por padrão), mas usava **sempre**
  `r.spdShare`, que é a participação do item BASE. Receita com concentração vende o item de CIMA.
  Na Alquimia do Radunz isso reprovava as 4 melhores por ouro/ponto e aprovava justo a pior:

  | receita | g/ponto | spdShare (Q1) | concSpd (Q2) | antes |
  |---|---|---|---|---|
  | Liquid Luster | 4,25g | 0,725% | 1.308/dia | reprovada |
  | Potion of Recklessness | 2,73g | 0,397% | **22.726/dia** | reprovada |
  | Refreshing Serum | 2,55g | 2,061% | **276/dia** | **aprovada** |

  Ou seja: o plano mandava fabricar 20 poções cujo Q2 gira 276/dia, e barrava uma cujo Q2 gira
  22.726/dia. O número era real no papel e irrealizável no mercado — que é o que incomodou.
- O que mudou (`Craft/Scanner.lua`):
  - `ApplyABC` passa a calcular `r.concSpdShare = r.concSpd / concSpdTotal`, com denominador próprio
    (só o que é vendável na qualidade de cima). São dois itens diferentes, então são duas
    participações diferentes; cada uma soma 100% no seu universo.
  - `ns.Recommendable` usa `concSpdShare` quando `forConc`, e `spdShare` caso contrário.
  - **Compatibilidade:** `spdShare` fica gravado no SavedVariables (campo antigo), `concSpdShare`
    não. Sem um fallback, todo dado já salvo reprovaria tudo e **o plano inteiro iria a zero** até
    cada profissão ser reaberta — foi o que a suíte acusou (147.993.961 → 0 no t1, e t70/t84 passando
    a dar erro). Com o fallback para `spdShare` quando `concSpdShare` ainda não existe, o plano com
    dados salvos fica **idêntico ao de antes**, e muda só depois do rescan.
- Efeito nos dados reais do Rafael (Alquimia do Radunz, 382 pontos):
  - como está salvo: 877,28g — 3x Refreshing Serum (sem mudança até reabrir a profissão);
  - depois de reabrir a Alquimia: 761,61g — 2x Potion of Recklessness.
- Teste: t109.lua (duas receitas espelhadas + enchimento: a de base forte/cima fraco é aprovada na
  curva base e **reprovada** na de concentração, e a de base fraca/cima forte o contrário; as duas
  participações somam 100% cada). Falha na v1.35.2, onde as duas curvas davam a mesma resposta e
  `concSpdShare` nem existia.

### Anotações (não mexi)
- O Auctionator tem preço absurdo em 8 itens de 5.555 (0,14%): item 241307 a 17.000,84g contra 5,02g
  do TSM (3.386x), 268475 a 26.535g (41x). Não afetou este cálculo porque a fonte configurada é o
  TSM, mas com `priceMode` no Auctionator produziria lucro fantasioso. Vale um guard de sanidade.
- `Liquid Luster`, a melhor por ouro/ponto (4,25g), continua cortada: o Q2 dela gira 1.308/dia, que
  é 0,42% da profissão. Baixar `recoMinShare` de 1% para 0,3% a liberaria e o plano iria a 1.111,66g.
  É decisão de configuração do Rafael; não mudei o padrão.

## v1.36.0 — infraestrutura de teste (ideia 4) e duas falhas de UI que ela achou
Primeiro bloco da lista de melhorias. O objetivo era parar de achar bug de UI por acidente — e já
na primeira execução ele achou dois.

- **`tests/geom.lua` + `t110.lua`: geometria de UI testável.** Os seis harnesses passaram a gravar
  `SetPoint` (`Widget:SetPoint`, `:ClearAllPoints`, `:Rect()`). Sem isso nenhum teste conseguia
  afirmar onde um widget estava — foi por isso que a sobreposição do nome do item sobre a coluna
  Custo (v1.35.1) só apareceu por acaso. `t110` varre **todas as abas** procurando o que é
  inequívoco: widget desenhado fora da largura do canvas, e coluna que invade a seguinte.
  - Texto com largura 0 **não** é defeito (`Canvas:Text` faz `SetWidth(width or 0)` e no WoW isso é
    "largura natural"), então a extensão desses é estimada pelo texto, não tratada como zero.
  - Sobreposição horizontal entre textos também ficou de fora: o canvas desenha rótulo-à-esquerda e
    valor-à-direita na mesma faixa de propósito, e qualquer regra genérica daria dezenas de falsos
    positivos.
- **Falhas achadas pelo t110:**
  - `Craft/Sell.lua`: o rótulo de data do gráfico de preço é centrado em `X(dn) - 22` com largura 44;
    no último dia da série o ponto fica na borda e metade do rótulo saía da janela. Agora é preso
    dentro do canvas.
  - `Craft/Queue.lua` `OrderCols`: em janela estreita demais para os mínimos, as posições (calculadas
    da direita para a esquerda) ficavam **negativas** e as colunas se invertiam. Agora os mínimos
    encolhem na proporção. A aba exige 700px, então é defesa — mas a função não pode devolver
    geometria impossível.
- **`tools/loccheck.py` + `check.sh`**: confere a regra 3 (toda chave `L["..."]` precisa de EN) e
  chaves duplicadas. Achou **8 chaves duplicadas**, uma delas (`"Ganho por semana"`) com **traduções
  EN diferentes** — a segunda vencia em silêncio. As 8 foram removidas mantendo a última ocorrência,
  que é a que o Lua já usava, então nada muda em tela. O acumulado de 241 chaves sem EN no módulo
  Craft continua lá e por isso o check só relata; com ele zerado, `--strict` passa a derrubar.
- **`tests/diff.sh`**: normaliza o ruído que era filtrado à mão a cada rodada (endereço de tabela,
  caminho do addon entre base e nova, caminho do interpretador no erro). Na prática: **8 arquivos
  "diferentes" viraram 2**, e os 2 são diferença de verdade.
- **`tests/legacy/`**: os 32 testes que terminavam em erro desde que a funcionalidade deles mudou
  saíram da rodada normal. A suíte passou a ser **78 testes com zero falhas** — antes era
  "110 arquivos, 32 quebrados, ignore esses". `./run_all.sh ../ out --legacy` traz de volta.
- `CLAUDE.md` atualizado com a estrutura nova.

## v1.37.0 — as quatro melhorias pedidas + o acessório que saía na qualidade errada
Ideias 1, 2, 3 e 5 da lista (a 4 saiu na v1.36.0), mais o bug do print do Saalla.

### Acessório mostrado na qualidade mais baixa (print do Rafael)
"o acessório 1 do Saalla está correto, porém o acessório 2 está mostrando o item na qualidade 2; se
for mostrar um upgrade, mostra sempre o item com a melhor qualidade possível."
- Causa: a tela só conhecia `c.outLink`, o link do scan — e **todos os 171 outLink salvos estão em
  Q5**, por isso o acessório 1 saía certo. Candidato **sem** outLink caía em `tt:SetItemByID`, que
  mostra a peça na qualidade/nível mais baixos. O `CraftedStats` já montava um link na qualidade
  máxima a partir da peça equipada para ler os atributos, mas esse link era **descartado** (3º
  retorno ignorado).
- `EvalAgainst` guarda `res.link`; a tela usa `CandLink`/`CandTier` e a estrela passa a ser a
  qualidade REAL do link mostrado, não um 5 fixo nem o item base.
- Teste: t111.lua.

### 1. O plano limita os crafts ao que o mercado absorve
- `Plan.Absorcao(r)`: teto em unidades = vendas/dia do item que a receita realmente vende x dias de
  horizonte x a sua fatia do giro. `Allocate` converte em crafts (`expQty` por craft) e marca a
  linha com `capped`.
- **E o filtro de participação sai de cena quando o teto está ligado.** `recoMinShare` era um
  substituto grosseiro de "dá para vender o que eu fabricar"; com a pergunta respondida direto, em
  unidades, ele só atrapalhava — era ele que cortava a receita de MAIOR ouro/ponto por ela ter 0,42%
  do giro, quando o certo é deixá-la entrar e limitar quantos crafts fazer.
- Ajustes: `capByMarket` (liga/desliga), `absorbDays` (7) e `absorbShare` (5%).
- Medido nos dados reais: **+11,0%** no plano, e uma receita de fato capada (Quick Lapis, 2 crafts,
  absorve 3 unidades). Com fatia de 1% o teto aperta mais (-0,8%).
- Testes: t114.lua, e t109.lua passou a desligar o teto porque é sobre o filtro.

### 2. Desconto da tendência de preço (com liga/desliga)
- O lucro era projetado pelo preço de HOJE, mas o item é vendido ao longo de dias. A tendência já
  era calculada (`r.trend`, `r.concTrend` — o Refreshing Serum do print estava em -23%) e não entrava
  em lugar nenhum.
- `Scanner.Projected`: metade da tendência (você vende aos poucos), **só na queda** (deixar a alta
  inflar o plano seria recomendar craft por aposta de preço), piso de -50%.
- `r.sale` continua sendo o preço de hoje, que é o que a tela mostra; a conta usa `r.saleProj`. A
  auditoria mostra os dois.
- Ajuste `trendDiscount` (ligado por padrão). Medido nos dados reais: **-15,6%** no plano.
- Teste: t113.lua.

### 3. Descarte de preço fora de escala
- O Auctionator traz valor absurdo em 8 de 5.555 itens: o 241307 a 17.000,84g contra 5,02g do TSM
  (3.386x). Com o TSM na frente nunca apareceu, mas com o Auctionator como fonte vira lucro
  fantasioso sem nenhum sinal.
- Quando há TSM para comparar (consulta já cacheada por 60 s), valor acima de 20x ou abaixo de 1/20
  da referência é descartado, com um aviso no log — uma vez por item.
- Teste: t112.lua.

### 5. Aba Auditoria desenhada
- Era uma parede de texto: servia para copiar, não para entender. Os três bugs de número desta série
  foram diagnosticados lendo o SavedVariables com script, caminho que o usuário não tem.
- `ns.auditOut.row` guarda a linha auditada e a aba desenha a partir dela: **a conta aberta** (venda
  x unidades, taxa da AH, materiais, com barras proporcionais e o preço de hoje vs o projetado),
  **os reagentes** com preço unitário, **as fontes de preço** do item vendido com a escolhida
  marcada, e **operação e decisão** (perícia, stats, vendas/dia, teto de absorção, recomendada ou o
  motivo do corte). Botão alterna para o texto cru, que continua existindo para colar.
- Teste: t115.lua (4 seções presentes, nada fora do canvas, alternância e estado vazio).

### Nota de migração
`ComputeProfit` e `ApplyABC` só rodam no scan, então **os números mudam ao reabrir cada profissão**,
não no `/reload`. É o mesmo comportamento da v1.35.3.

## v1.37.1 — revisão e otimização: tradução EN completa e o check que não deixa regredir
Passada de revisão pedida depois de implementar as quatro ideias.

- **Revisão do código novo**: os 8 usos de `a and b or c` introduzidos na série foram conferidos um
  a um — em todos o ramo `and` devolve string não-vazia ou o `nil` pretendido, então nenhum cai na
  armadilha da regra 2. Nenhuma correção necessária.
- **Desempenho** (mínimo de 3 execuções do `prof.lua`, porque esta máquina oscila muito — o
  LOAD+LOGIN variou de 334 a 972 ms entre rodadas): nada piorou. `LOAD+LOGIN` -23 ms, aba Comprar
  -6 ms, redraw das Receitas -7 ms; o único `+3 ms` (primeira abertura das Receitas) está dentro do
  ruído e o redraw da mesma aba melhorou. Por construção também não há risco: `Projected` são 3
  leituras de config por linha, `Absorcao` 3 por candidato, e o `Sane` reaproveita a consulta do TSM
  que já é cacheada por 60 s.
- **As 241 chaves sem tradução EN foram zeradas.** Eram `Buy.lua` (83), `Sell.lua` (75),
  `RecipeShop.lua` (55) e `SecondProf.lua` (25) — tudo texto de tela que, em cliente em inglês,
  aparecia em português. O adicionador confere que o número de `%s`/`%d` bate entre a chave e a
  tradução, porque contagem diferente quebra o `string.format` só em tempo de execução.
  - Uma chave tem espaço significativo no fim (`"o jogo recusou o anúncio: "`); removê-lo faz o
    `L[]` nunca casar, e foi o que aconteceu na primeira tentativa.
- **`check.sh` passou a rodar em modo estrito**: chave nova sem EN **derruba o check**. Conferido na
  prática — com uma chave falsa o check sai com erro, sem ela sai limpo.
  - E o estrito não funcionava: o `|| bad=1` pegava o status do `tail` no fim do pipe, que é sempre
    0. Agora o status vem do python.
  - `./tools/check.sh --solto` volta ao modo relatório.
- `CLAUDE.md`: regra 3 agora diz que o check falha sem tradução; a "versão atual" deixou de ser
  repetida no texto (vivia desatualizada, apontava 1.25.1).
- Suíte: **83 testes, zero falhas, zero diferenças** — as traduções são aditivas e o harness roda em
  ptBR, onde `L[k]` devolve a própria chave.

## v1.37.2 — a Auditoria acompanha a receita selecionada (pedido do Rafael)
"podemos fazer a audit acompanhar a receita selecionada?"

- Antes só o Alt+clique enchia a aba: auditar três receitas era trocar de aba três vezes. Agora a
  aba segue sozinha a receita selecionada na janela da profissão.
- **`UI.SelectedRecipeID()`**: não existe uma API única para "receita selecionada" — dependendo da
  versão o `recipeID` está em `SchematicForm.currentRecipeInfo`, em `:GetRecipeInfo()`, em
  `recipeSchematic` ou na `transaction`. Tenta os quatro caminhos, cada um sob `pcall`: se a Blizzard
  mudar de lugar de novo, o pior caso é deixar de acompanhar, nunca um erro.
- **O laço só vive enquanto a aba está aberta** (regra 9): `UI.AuditWatch` é ligado/desligado no
  `ShowTab`, roda a cada 0,5 s e só faz trabalho quando o `recipeID` muda (`auditOut.recipeID`).
- **Clique simples na lista** já chamava `C_TradeSkillUI.OpenRecipe`, ou seja, já selecionava a
  receita no jogo. Agora leva a auditoria junto na hora, sem esperar o tique e **sem trocar de aba** —
  quem quer a aba continua usando Alt+clique.
- **Botão "seguir seleção"** no cabeçalho da aba (ligado por padrão, `auditFollow`): desligado,
  congela a auditoria na receita que está, para você comparar com calma. O Alt+clique força mesmo
  congelado.
- O Alt+clique passou a ir pelo `UI.AuditFollow(id, true)` em vez de chamar o `AuditTo` direto: sem
  gravar o `recipeID`, o laço veria "mudou" no tique seguinte e **sobrescreveria** o que você acabou
  de pedir.
- Teste: t116.lua (os quatro caminhos da API + janela fechada, seguir ligado/desligado, o forçado do
  Alt+clique, não re-auditar a mesma receita, e o laço só vivo na aba).
- `t115` muda de propósito: +1 texto e +1 caixa, que são o botão novo.

## v1.37.3 — o Bouquet of Herbs distorcia a profissão inteira (print do Rafael)
"1. Ele não deve ser considerado no sales/day. 2. Ele é uma transmutação, tem carga, temos que
considerar isso. 3. ele é 41% de vendas, ela fode com os cálculos dos demais itens."

- **Causa.** O Bouquet of Herbs vincula ao pegar: não tem preço nem vendas na casa de leilões. Aí o
  addon cai na projeção de baú — `Pricing.Sale` usa o valor do conteúdo (certo, é o que o baú vale)
  e `Pricing.SoldPerDay` devolvia a **velocidade do conteúdo**: `Containers.SoldPerDay` retorna o
  `SoldPerDay` do item mais valioso que sai do baú. São 209.356 vendas/dia — da erva, não do baú.
  Valor e velocidade não são a mesma coisa: o valor do conteúdo responde "quanto vale", a velocidade
  do conteúdo não responde "quantos baús o mercado absorve", porque o baú nem é vendido.
- **Efeito medido na Alquimia do Madunz**: ele era **79,1%** das vendas da profissão e espremia todo
  o resto contra o filtro de 1%. Sem ele, a distribuição real aparece:

  | receita | antes | depois |
  |---|---|---|
  | Bouquet of Herbs | **79,1%** | — (fora) |
  | Silvermoon Health Potion | 7,3% | **34,7%** |
  | Light's Potential | 3,6% | **17,3%** |
  | Entropic Extract | 2,7% | **12,8%** |
  | Enlightenment Tonic | 1,8% | **8,5%** |

- **O que mudou:**
  - `Pricing.SoldPerDay` devolve um 2º valor dizendo que o número é projeção do conteúdo.
  - `Scanner` guarda isso em `r.spdProjected`, e o `ApplyABC` mantém essas linhas **fora do total e
    da participação** — mesmo tratamento que já existia para item de coleta e item que não vai para
    a AH. O `r.concProjected`, que já existia, passou a ter o mesmo efeito.
  - O tooltip passou a dizer que o número é do conteúdo, em vez de mostrar 209 mil/dia como se fosse
    venda do item.
  - `ns.IsAuctionable`: quando o cliente ainda não tem os dados do item, agora **pede ao servidor**.
    Sem isso o "assume vendável" podia virar permanente — foi como um item BoP ficou com
    `notAuctionable = nil` gravado na linha.
- **Cargas (ponto 2).** `ns.Charges(r)` já existia e calculava as cargas disponíveis, mas **nada o
  chamava**: o plano podia pedir 10 crafts de uma receita com 2 cargas. Agora o `Allocate` limita
  pelas cargas. No caso real: o Bouquet está com 1 de 2 cargas, próxima em 23,2 h.
- Teste: t117.lua (participação com e sem o baú somando 100%, o 2º retorno do `SoldPerDay`, as
  cargas em 4 cenários e o teto entrando no plano).

## v1.37.4 — a chave do aviso do baú com `%%` em vez de `%`
Correção imediata da v1.37.3: a tradução EN do aviso "é a velocidade do conteúdo do baú" foi
gravada com `%%`, enquanto a chave no código tem `%` simples — o texto vai direto para o
`AddLine`, não passa por `string.format`, então `%` ali é só um sinal de porcentagem. Com as duas
grafias diferentes, o `L[]` nunca casava e o cliente em inglês veria o texto em português.
O `check.sh` estrito pegou (`locale: 1 sem EN`) — foi a primeira vez que ele barrou algo de verdade.

## v1.37.5 — a coluna "Vendas/dia (%)" tinha o próprio denominador (print do Rafael)
"o ajuste somente foi feito para o Druid? o madunz ainda mostra 41% no sales/day"

- **Não era por personagem.** A v1.37.3 corrigiu o `ApplyABC`, que alimenta o tooltip e o filtro de
  recomendação — e isso funcionou (conferido: o SavedVariables já tinha `spdProjected` nas duas
  linhas do Bouquet, ou seja, o rescan aconteceu). O que ficou para trás foi a **coluna da lista**,
  que calcula a porcentagem dela mesma em `BuildView` (`v.spdPct`) e só excluía item de coleta:

  ```lua
  if type(v.spd) == "number" and not seen[id] and not v.gathered then total = total + v.spd end
  ```

  Duas contas para a mesma pergunta, com regras diferentes. O tooltip dizia uma coisa e a coluna
  outra, e eu só tinha corrigido uma delas.
- **O que mudou:** `BuildView` passou a usar as mesmas exclusões do `ApplyABC` — coleta, item que
  não vai para a casa de leilões, e velocidade projetada do conteúdo do baú. A variante "conc" da
  linha repassa `concProjected`, como já repassava `concNotAuctionable`.
- **A coluna explica por que ficou de fora**, em vez de mostrar só o número: `(baú)` ou `(sem AH)`,
  do mesmo jeito que já fazia com `(coleta)`. Sem isso, 209,4k sem porcentagem continua parecendo
  venda de verdade.
- `UI._BuildView()`: ponta de teste que devolve as linhas montadas, para o teste ler o `spdPct` real
  em vez de reimplementar a regra — a primeira versão deste teste passava no baseline justamente
  porque testava a minha cópia da conta, não o addon.
- Teste: t118.lua (com a marca o baú fica fora; sem a marca ele marca 33,8% da coluna, que é o
  comportamento antigo; item sem AH também fora).

### Nota
A fixture de teste é de 07/10 e não tem `spdProjected`, então o Bouquet dela ainda conta — é o
retrato de quem não reabriu a profissão depois da v1.37.3. Nos dados reais do Rafael a marca já está
gravada.

## v1.37.6 — três lugares ainda calculavam o lucro pelo preço de hoje
Achado ao procurar se o caso do `spdShare` × `spdPct` (v1.37.5) era isolado: não era.

- O desconto de tendência (v1.37.0) mudou a conta do `Scanner` para `saleProj`/`concSaleProj`. Mas
  **três lugares refazem a conta de lucro por conta própria** e ficaram no preço cheio:
  - `Invest.lua` (2x): a aba Investimento ficava mais otimista que as Receitas e o Plano. Com -40%
    de tendência a diferença era de **+38.000 em 142.000 — 27% a mais**.
  - `UI.lua`, tooltip de transmutação: "Sem proc / Esperado / Empata com" saíam do preço cheio.
  - `UI.lua`, tooltip da linha: mostrava **"Venda" pelo preço de hoje e "Lucro esperado" pelo
    projetado, um embaixo do outro** — venda menos custo não batia com o lucro no mesmo tooltip.
- Todos passaram a usar `r.saleProj or r.sale`. O tooltip da linha ganhou uma linha cinza com o
  preço de hoje quando os dois diferem, para a informação não sumir.
- **Teste de classe, não de caso** (t119.lua): além de conferir que Scanner e Invest dão o mesmo
  número, ele **varre o fonte** de 8 arquivos procurando `r.sale *` / `r.concSale *` — a assinatura
  de "estou refazendo a conta de lucro". Quem precisar do preço de hoje de propósito marca a linha
  com `-- preco de hoje de proposito`, como faz a linha nova do tooltip.
  No código anterior o teste acusa **6 suspeitos**.
- Varredura de função exposta que ninguém chama: 6 (`Pricing.NumAuctions`,
  `Scanner.InvalidateCraftMap`, `V.TrendShade`, `Livro/UI.ClearCache`, `root.ClearPriceCache`,
  `root.TopTabTemplate`). Nenhuma é do caminho de cálculo; ficam para uma limpeza futura.

## v1.38.0 — aviso de número velho, confiança da projeção de baú e limpeza
Rodada pedida: "aplique todas, revise, otimize o que conseguir, elimine código morto".

### Aviso de número velho (ideia 3)
Os números de uma receita só mudam quando a profissão é reaberta — `ComputeProfit` e `ApplyABC`
rodam no scan, não no `/reload`. Em **quatro** correções seguidas foi preciso explicar isso à mão.
- `root.Version()` lê a versão do `.toc`; `root.VerCmp` compara como versão e não como texto
  (`1.9.0 < 1.10.0`, que comparação de string erra).
- A entrada do scan passa a guardar `ver`. A barra da profissão mostra
  **"! números da v1.30.0 - reabra a profissão"** quando o dado é de outra versão.

### Confiança da projeção de baú (ideia 4, transmutes)
Transmutação que gera baú não tem preço de AH: o valor sai de `Containers.Value`, que é a **média do
que saiu em N aberturas**. Com 3 aberturas isso é um chute, e aparecia com a mesma cara de um preço
do TSM tirado de milhares de anúncios.
- `Pricing.Sale` passa a devolver também "é projeção" e "quantas aberturas".
- A linha guarda `saleFromContainer` e `saleOpens`; o tooltip diz
  **"Venda projetada pelo conteúdo do baú (N aberturas)"** e avisa quando a amostra é pequena,
  com quantas faltam (`ns.MIN_OPENS = 10`).
- Isso fecha com as cargas (v1.37.3): o que decide "vale a pena pôr no plano" é lucro por carga, e
  agora dá para ver se o lucro em si é confiável. O `t36` mostra o efeito em dado real: a caixa que
  ele testa tem **2 aberturas**.

### Código morto (ideia 6)
Removidas as 6 funções expostas que ninguém chamava — nem o addon, nem os testes:
`Pricing.NumAuctions`, `Scanner.InvalidateCraftMap`, `V.TrendShade`, `Livro/UI.ClearCache`,
`root.ClearPriceCache`, `root.TopTabTemplate`. A varredura agora acusa **zero**.

### Testes
- t120.lua: `VerCmp` em 7 casos (incluindo `1.9.0 < 1.10.0` e versão ausente), o aviso aparecendo só
  quando o dado é de outra versão, e a conferência de que nenhuma função morta ficou.
- t121.lua: os dois retornos novos do `Sale`, a procedência gravada na linha, o limiar de amostra e
  as cargas.
- `t36` muda de propósito: imprime os retornos do `Sale` e agora sai `105000 true 2`.

### Ficaram de fora desta rodada (e por quê)
- **Fonte única para número derivado** (ideia 1): o `t119` já trava a parte perigosa (preço), mas
  unificar `BuildView`/`Invest`/tooltips numa função só é refatoração grande — não às vésperas de
  publicar.
- **Procedência completa** (ideia 2): a parte que pegava bug já entrou (`spdProjected`,
  `saleFromContainer`). Um sistema geral de procedência para todo valor é trabalho à parte.
- **Fixture nova** (ideia 5): regenerar invalida todas as linhas de base ao mesmo tempo, e aí o diff
  desta rodada não distinguiria mudança de código de mudança de dado. Fica para a rodada seguinte,
  sozinha.

## v1.38.1 — fonte única (ideia 1) e procedência num lugar só (ideia 2)
As duas que eu tinha deixado de fora na v1.38.0 por serem grandes demais às vésperas de publicar.

### Fonte única para número derivado
Duas regras estavam escritas em mais de um lugar, e divergir foi a **fábrica dos três últimos
números errados**:
- *"esta linha conta na participação de vendas?"* — `ApplyABC` e `BuildView` tinham cópias
  separadas. Foi o que deixou o Bouquet com 41% na coluna depois de já ter sido excluído do filtro.
- *"lucro = venda × qtd − taxa − custo"* — estava escrita no `Scanner`, duas vezes no `Invest`, em
  dois tooltips e na revenda de NPC. Quando a v1.37.0 mudou o preço de entrada, três cópias ficaram
  para trás.

Agora são `ns.CountsInShare(r, forConc)` e `ns.NetProfit(unit, qty, cost, cut)`, e **todo mundo
chama**. A revenda de NPC, que eu não tinha notado antes, também passou a usar o preço projetado.

### Procedência
"De onde veio este número e quanto dá para confiar nele" estava espalhada em `saleFromContainer`,
`saleOpens`, `spdProjected`, `SpdIsEstimate` e `audit.prices`. Virou `ns.Provenance(r, campo)`, que
devolve fonte, nível (`firme` / `estimado` / `projetado` / `fraco`) e uma nota.
- A aba de Auditoria ganhou o bloco **"Procedência dos números"**: venda, venda ★2, vendas/dia e
  materiais, cada um com a fonte colorida pelo nível.
- Assim fica visível que uma venda de 720.542 saiu da **média de 3 aberturas** de um baú, em vez de
  parecer um preço firme.

### Testes
- t122.lua: `CountsInShare` em 8 casos (as duas curvas, coleta, sem AH, projetado, linha nil),
  `NetProfit` incluindo preço ausente e taxa vinda da config, o Scanner usando a própria função, e
  uma **varredura de fonte** que falha se alguém reescrever `* (1 - cut)` fora dela (com exceções
  marcadas no código: o preço de hoje do tooltip e o "empata com", que é por unidade).
- t123.lua: procedência de venda/vendas-dia/custo em todos os níveis e o bloco novo na Auditoria,
  sem nada fora do canvas.
- `t115` muda de propósito: a aba de Auditoria passou de 66 para 75 textos (o bloco novo).

### Comportamento
A refatoração é **neutra**: fora dos testes novos e do `t115`, a suíte não teve nenhuma diferença.

## v1.38.2 — fixture atual (ideia 5), e o que ela mostrou
Última das seis ideias. Feita sozinha de propósito: regenerar a fixture invalida todas as linhas de
base ao mesmo tempo, e aí o diff não distingue mudança de código de mudança de dado.

- **`fixtures/sv13.lua` + `harness13.lua`**: o SavedVariables de hoje. A sv11 é de 07/10 e não tem
  os campos criados depois (`spdProjected`, `saleFromContainer`, `entry.ver`), então os testes
  rodavam sobre uma realidade que já não existe — é por isso que o Bouquet da sv11 ainda conta 65,9%
  no t118.
- **Os testes antigos ficam na sv11**, de propósito: a linha de base de um teste de regressão só
  vale enquanto o dado não muda. Quem precisar de dado realista usa o 13.
- **t124.lua**: confere as correções desta série sobre o dado real — 965 receitas, as duas contas de
  participação concordando em todas (`CountsInShare`), procedência (755 vendas firmes, 2 fracas), e
  as 8 abas desenhando sem nada fora do canvas.

### O que a fixture nova ensinou
O primeiro teste acusou "Assorted Exotic Spices com 91,9% da Culinária" e eu quase tratei como o
Bouquet de novo. Não era: aquela profissão tem **3 receitas** com venda, e a maior leva 92%
honestamente. Depois apareceu "Bright Linen Bolt com 68,3% da Alfaiataria" — também legítimo: é o
tecido, vende 6.093/dia de verdade, sem projeção e sem vínculo.

**Dominar não é defeito.** O defeito é dominar *sem ser venda real* — projeção de baú ou item que
nem vai para a casa de leilões, que foi o caso do Bouquet. O teste passou a acusar só isso, e
ignora profissão com menos de 10 receitas, onde participação não significa nada.

## v1.38.3 — preço que existe no papel e não se realiza (print do Rafael)
"contou um lucro de 200k de gold, porém é um ganho que não consigo realizar, a receita não vende por
esse preço no goldrinn, e se colocar em outros o valor vai a 1/4" — era uma fórmula de encantamento
que caiu numa imersão.

- **Onde estava**: não era lucro de craft. O Diário do Uriuri tem um lançamento de **167.865,42g**
  em 14/10, conta 3.2.03, item **256753**, de "The Labyrinth of Kindo'jan · Delves". É o Livro
  avaliando o drop.
- **Causa**: `Livro/Price.lua` usava `first(DBMarket, DBRegionMarketAvg, DBMinBuyout)` — o preço do
  **seu reino primeiro**. Num mercado raso (fórmula rara), um número alto em Goldrinn vira "valor de
  mercado", e é exatamente o que o Rafael descreveu ao dizer que fora dali vale 1/4.
- **Correção**: o valor passa a ser o **menor entre o do reino e a média da região**, caindo para o
  que existir quando só há um dos dois. É a mesma regra que o módulo de craft já usa no `saleSource`.
  O Livro é contabilidade: o que entra tem de ser o que dá para realizar, não o melhor número que
  existe em algum lugar.
  - O próprio arquivo já reconhecia essa armadilha para equipamento ("um único anúncio absurdo vira
    o valor de mercado"); agora vale para qualquer item.

### E um buraco no lado do craft, achado no caminho
O `saleSource` padrão já é `min(reino, região)`. Mas **equipamento é precificado pelo item string**
(nível de item exato), e aí a região quase nunca tem dado: o `min()` não resolve, o código cai no
`SALE_FALLBACK` e pega `DBMinBuyout` **cru**. Nos dados do Uriuri isso aparece claramente:

| item | DBMarket (reino) | DBMinBuyout | razão |
|---|---|---|---|
| Embossed Sin'dorei Fur Rug | 2.754g | 10.070g | 3,7× |
| Leather-Bound Haranir Wall Shelf | 2.260g | 8.078g | 3,6× |
| Sin'dorei Jeweler's Cover | 4.201g | 7.031g ← **usado** | 1,7× |

`Pricing.BoundBySale` limita o anúncio ao valor de mercado do reino quando passa de
`saleMaxOverMarket` vezes (padrão 2; 0 desliga). Um anúncio sozinho muito acima não é o preço que
você consegue — você entraria abaixo dele.

- Teste: t125.lua (o caso da imersão com os números reais, os dois lados, e o teto configurável).

### Ressalvas
- **O lançamento de 14/10 fica como está.** A mudança vale para o que entrar daqui para a frente;
  corrigir um lançamento passado é mexer na contabilidade e é decisão do Rafael.
- **A suíte não mudou em nada**, porque o harness não tem TSM e esse caminho não é exercitado. O
  t125 testa a regra isolada, mas o efeito real só dá para ver no jogo. É uma lacuna de cobertura
  conhecida.

## v1.39.0 — aba Simular: todas as combinações de qualidade dos reagentes (pedido do Rafael)
"quero saber qual é a melhor opção entre craftar a light potion com os materiais mais vagabundos
contra craftar com os melhores, e todas as combinações de qualidade dos materiais, e quanto isso
afeta a concentração e quantas vezes eu conseguiria craftar mais vezes se mudar o material."

- **Por que não dá para decidir de cabeça**: a combinação mexe em três coisas ao mesmo tempo —
  o custo dos reagentes, a perícia (e com ela a qualidade que sai **sem** gastar concentração) e o
  custo de concentração para subir uma qualidade. Como a concentração é o recurso escasso, reagente
  barato que exige mais concentração rende **menos crafts** e pode dar menos ouro no total.
- **`Craft/Simulate.lua`**: enumera o produto cartesiano das qualidades de cada slot e pergunta a
  cada combinação para a **API do jogo** (`Scanner.TryOp`, a mesma que o painel de profissão usa) —
  não é fórmula própria, é o único jeito de bater com o que o jogo vai fazer.
- **Colunas**: Reagentes · Custo · Perícia · Qualidade · Concentração · Lucro · Lucro/ponto ·
  **Crafts** · **Total**. Todas ordenáveis; a melhor pelo total ganha fundo verde, e uma linha no
  topo diz quanto o melhor conjunto rende a mais que o mais barato e com quantos crafts a mais.
- **"Crafts"** é a resposta direta ao pedido: `floor((concentração - custo cheio) / custo efetivo) + 1`.
  No teste, subir um slot de qualidade custa 8g a mais em reagente e dá **1 craft a mais e 170,50g
  a mais no total**.
- **Combinação que não usa concentração** não é limitada por ela: aparece como **"livre"** em vez de
  competir no mesmo eixo. Dizer "0 crafts" porque o estoque está vazio seria mentir — o limite ali é
  material e ouro, que se compram.
- **Acompanha a receita selecionada**, igual à Auditoria: as duas leem `ns.auditOut.row`, então não
  há um segundo mecanismo de seleção para aprender. Clique na lista ou selecione na janela da
  profissão.
- Teto de **243 combinações** (3^5): cada uma é uma chamada à API, e isto é uma tela sob demanda.
- Teste: t126.lua (as 4 combinações de uma receita de 2 slots, com a API simulada de forma
  realista — reagente melhor dá mais perícia e menos concentração; a prova de que o mais barato não
  é o melhor; a linha "livre"; receita sem escolha de qualidade; e a aba desenhando sem nada fora
  do canvas).
- `t110` e `t124` mudam de propósito: a aba nova entra nas duas varreduras de geometria, limpa.

### Atenção
O `.toc` ganhou um arquivo, então **precisa reiniciar o WoW** — `/reload` não basta desta vez.

## v1.39.1 — ícone do item na coluna de reagentes da aba Simular (pedido do Rafael)
"consegue colocar o ícone do item com a qualidade? pelo que notei ainda temos bastante tela
disponível, não necessitamos poupar espaço."

- A coluna de reagentes mostrava só as estrelas (`★1★2★1`), o que obriga a decorar a ordem dos
  slots. Agora mostra o **ícone de cada item escolhido**, com a marca de qualidade no canto, a
  quantidade e a borda de raridade. Dá para ler a combinação de relance.
  - Cada ícone tem o próprio tooltip (item, quantidade e custo daquele slot); a área de tooltip da
    linha começa depois deles, para não roubar o mouse.
  - O rótulo em texto continua existindo na linha: é o que ordena e o que os testes leem, já que
    teste não enxerga textura.
- **Tela folgada**, como pedido: a linha passou de 18 para 32px, o ícone é de 26px, e as colunas de
  número foram alargadas (Custo 78→92, Lucro 86→102, Lucro/ponto 80→96, Total 96→112). Sobrava
  espaço morto entre os reagentes e o Custo, e número de ouro apertado é número que se lê errado.
  - A coluna de reagentes cresce com o número de slots: 5 slots pedem 168px e cabem com 68px de
    folga até o Custo.
- Teste: t126.lua passou a conferir que os ícones aparecem (4 combinações × 2 slots + 1 do cabeçalho
  = 9) e que cada linha sabe o item e a qualidade de cada slot. No código anterior ele acusa
  **1 ícone em vez de 9**.

## v1.39.2 — a marca de qualidade estava achatada e de um tamanho diferente em cada tela
"consegue aumentar o tamanho do ícone da qualidade, deixar igual ou semelhante ao usado no jogo, o
feito pelo addon tem proporção do tamanho do ícone da qualidade diferente do jogo padrão, se
possível mantenha igual para todos os ícones usados no addon."

- **Causa da proporção errada**: `ns.QIcon` montava a marca com
  `CreateAtlasMarkup(atlas, size, size)` — **quadrada**. A marca do jogo não é: o link que o próprio
  jogo gera usa **17 de altura por 15 de largura**. Forçar quadrado achatava o ícone.
- Agora a **altura manda** e a largura sai da proporção real do atlas
  (`C_Texture.GetAtlasInfo`). Em 16 de altura a marca sai 16x14, como o jogo. Sem a API, continua
  caindo no texto ("Q2"), sem erro.
- **Um tamanho padrão** (`ns.QICON_SIZE = 16`, era 14) em vez de 10, 11, 12 e 14 escolhidos a dedo
  em cada chamada. As 11 marcas em texto espalhadas pelo addon passaram a usar o padrão.
- **Marca sobre ícone de item**: `ns.QIconOn(q, maxQ, tamanhoDoÍcone)` usa uma **proporção fixa**
  (`ns.QICON_FRAC = 0.45`), como o jogo faz. Antes o tamanho era solto: 12 sobre um ícone de 34
  dava 35%, e sobre um de 22 dava 55% — a mesma marca aparecia de um jeito em cada tela. Os 11
  pontos que desenham marca sobre ícone (Fila, Plano, Investimento, Simular, Receitas) foram
  convertidos.
- Teste: t127.lua (a proporção em 4 tamanhos, o tamanho padrão, a proporção fixa em 6 tamanhos de
  ícone, uma varredura de fonte que falha se alguém voltar a passar tamanho solto, e o caminho sem
  a API do atlas).

### Nota
A suíte não muda fora do t127 porque o harness não tem o atlas do jogo e a marca cai no texto — por
isso o t127 simula a API explicitamente. O efeito visual só aparece no jogo.

## v1.39.3 — a marca de qualidade virou TEXTURA, como no jogo (print do Rafael)
Dois prints lado a lado, um do addon e um do jogo: "quero que os ícones do addon demonstrem a
qualidade da mesma forma".

- **Por que a v1.39.2 não bastou.** Lá eu corrigi a proporção do atlas, mas a marca continuava sendo
  um **FontString com markup**. FontString tem métrica de fonte: a linha tem altura própria e o
  glifo fica centrado nela, com folga em volta. Por isso a marca nunca encostava no canto nem
  alcançava o tamanho do jogo, por mais que o número subisse. O jogo desenha uma **textura ancorada
  no canto** — e agora o addon também.
- `Canvas:Icon` ganhou `btn.qtex`, uma textura em OVERLAY ancorada no `TOPLEFT` com 1px de
  transbordo, como a do jogo. A opção nova é `qTier`/`qMax` (números); a antiga `quality` (texto)
  continua existindo para onde a marca aparece dentro de uma frase.
- `ns.QAtlas(q, maxQ)` escolhe o atlas **certo para ícone**: prefere `Professions-Icon-Quality-...`
  (o que o jogo usa sobre reagentes) em vez do `ChatIcon`, que é feito para texto. `ns.QAtlasW`
  devolve a largura que mantém a proporção.
- As **11 chamadas** que desenham marca sobre ícone (Fila, Plano, Investimento, Simular, Receitas)
  foram convertidas. A `ns.QIconOn`, criada na v1.39.2, ficou sem uso e foi removida — a varredura
  de função morta voltou a zero.
- **Proporção em 50%** da altura do ícone, que é a que o jogo usa nos reagentes (`ns.QICON_FRAC`).
  Num ícone de 32 a marca sai 14x16; num de 26, 11x13.
- Sem o atlas no cliente, continua caindo no texto ("Q2"), sem erro.
- Teste: t127.lua passou a testar o caminho que de fato roda — o atlas escolhido, a proporção em 6
  tamanhos de ícone, e o `Canvas:Icon` mostrando a textura e limpando o texto (e escondendo a
  textura quando não há qualidade).

### Nota
Fora do t127 a suíte não muda: o harness não tem o atlas do jogo. **O efeito só aparece no jogo** —
se a marca ficar grande ou pequena demais, é um número só (`ns.QICON_FRAC`, hoje 0,50).

## v1.39.4 — "Qualidade" em português no cliente em inglês, e a cegueira que deixou passar
Print do Rafael com a aba Simular aberta: as abas e as colunas em inglês (Recipes, Cost, Skill,
Reagents) e **uma coluna em português: "Qualidade"**.

- **A chave não tinha tradução EN** — e o `check.sh` estrito, que eu liguei na v1.37.1 justamente
  para isso, não acusou. O motivo está escrito no próprio CLAUDE.md como limite conhecido:
  o verificador só enxerga `L["literal"]`. O rótulo da coluna vai como **variável** para o `Head`,
  que resolve `L[rotulo]` lá dentro — e escapava.
- **`tools/loccheck.py` passou a seguir rótulo indireto**: para `OHead` e `Head` (as duas funções do
  addon que resolvem `L[]` por dentro), ele separa os argumentos respeitando aspas e parênteses e
  confere o rótulo. Conferido na prática: removendo "Qualidade" do Locale, o check acusa
  `[Craft\Simulate.lua (via Head)] Qualidade` e falha. O limite deixou de ser um limite.
  - De quebra, passou a enxergar **34 rótulos** que antes não contava (todos já traduzidos).
- **Mensagem de resumo da aba Simular**: no print, o conjunto mais barato pede ~396 de concentração
  e o Rafael tem 290 — ou seja, rende **0 crafts**. Dizer "o melhor rende 601g a mais que o mais
  barato" quando o mais barato não rende nada é conversa estranha. Agora, nesse caso, a linha diz
  que **o mais barato não cabe na sua concentração**, quanto ele pede e quanto você tem.
- Teste: t126.lua ganhou o cenário de concentração insuficiente (o do print).

## v1.40.0 — a aba Acerto (previsto x realizado) e o TSM simulado nos testes
Duas das melhorias que o Rafael aprovou ("implemente o 1, e 2"), e a limpeza da 6.

### 1. Aba Acerto: o addon prevê lucro o tempo todo, e nada conferia se deu certo
Esta era a lacuna mais feia do addon. Três correções de preço saíram com **zero** diferença na
suíte, e um lucro de 200k do Uriuri era preço de outro reino — nos dois casos, a previsão e o
realizado nunca se encontravam em lugar nenhum da tela.

O motor da comparação **já existia** em `Craft/Sales.lua` desde que a aba Vendas foi para o Livro:
`Sales.GetRows()` calcula previsto, obtido, erro e lucro realizado por receita, e **ninguém o
chamava**. Faltava a tela.

- **`Craft/Acerto.lua`** (novo, aba 12 do grupo Craft). Para cada item que você **vendeu de fato**
  na janela (`salesDays`, 14 por padrão):
  - `previsto` = o `r.sale` que a aba Receitas usou para calcular o lucro;
  - `obtido` = a média do que a venda rendeu (TSM Accounting, ou o correio da AH sem TSM);
  - `erro` = obtido / previsto - 1, com cor (verde até 10%, amarelo até 30%, vermelho acima);
  - **`impacto`** = quantidade x (obtido - previsto) x (1 - comissão). É a coluna que importa e a
    ordenação padrão: 300% de erro em 1 item vendido é ruído, 20% em 400 itens é dinheiro.
- **O veredito no cabeçalho é o erro ponderado pelo volume**, não a média dos erros soltos. Na
  fixture do teste os dois dão respostas opostas (-35,15% ponderado contra +12,85% de média solta):
  a média solta deixa o item de 1 venda pesar igual ao de 400.
- Agrupado por personagem, grupos minimizáveis, linhas zebradas, clique na linha abre a receita na
  janela da profissão. Erro e impacto ordenam **pelo módulo**: errar 40% para baixo interessa tanto
  quanto 40% para cima.
- Separa "vendido sem previsão guardada" do resto e diz quantos são, em vez de misturar na conta.

### 2. TSM simulado no harness: os caminhos de preço passaram a ser testados
As três correções de preço citadas acima não saíram com zero diferença porque estivessem certas:
**sem TSM o `root.TSMPrice` devolve nil e o caminho inteiro nunca roda**. "Só dá para ver no jogo"
é lacuna, não característica.

- **`tests/tsmstub.lua`** (novo): interpreta a linguagem de preço do TSM (`first()`, `min()`,
  `max()`, `fonte * N`, nome de fonte) com preços tirados do que **o próprio addon já gravou** em
  `r.audit.prices` — ou seja, preços de um TSM de verdade, não inventados.
- **`tests/t128.lua`** (novo) exercita o que antes não rodava: o `min(reino, região)` do Livro
  (v1.38.3, o caso da imersão: 167.865g no reino contra 42.000g na região), o teto do anúncio fora
  do mercado (v1.38.3, o couro do Uriuri a 3,7x o mercado) e o teto do `saleSource`. Com o stub,
  **755 das 965 receitas da fixture passam a ter preço de venda** nos testes.
- `root._ResetPriceCache()` em `Brand.lua`: o preço fica guardado por 60 s e o `GetTime` do harness
  quase não anda, então trocar um preço no meio do teste exigia zerar o cache. Conferido que é
  necessário, não enfeite: rodando o t128 contra a v1.39.4, o segundo preço volta o primeiro e o
  teste **falha**.

### 6. Limpeza: as abas Histórico e Apostas
`TAB.SALES` e `TAB.BETS` são `nil` desde que as telas saíram (a de vendas foi para o Livro, a de
apostas na v1.0.15), e `ns.History` / `ns.Bets` não existem como módulo. `id == nil` nunca é
verdade, então eram 14 linhas em 5 lugares do `UI.lua` que não rodavam nunca — inclusive dentro do
`SetShown` do painel de texto. Foram embora.

### Testes
- **t129.lua** (novo): injeta vendas com erro **conhecido** (o item vendeu a 80%, 150%, 40%, 220%
  do previsto) e cobra os números de volta — erro, impacto, erro ponderado, ordenação pelo módulo,
  o item não fabricável ficando fora da tabela, o grupo fechando e abrindo, e a tela sem venda
  nenhuma. Foi ele que achou que abaixo de 952px o nome do item entrava na coluna Vend. (a mesma
  classe de defeito da v1.35.1): a aba passou a declarar `MIN_W`, e o `UI.TabMinWidth` devolve isso.
- Diff da suíte: 5 arquivos, todos esperados — t110 e t124 ganham a aba nova na varredura de
  geometria (0 widgets fora do canvas), t128 e t129 são os testes novos, e o t74 difere só no
  prefixo do caminho do baseline.
- A dica de cada coluna chega ao `Head` **já traduzida**, em vez de como chave: rótulo passado por
  variável é exatamente o ponto cego que levou "Qualidade" em português para a tela em inglês.

### 4. Agenda de cargas: carga parada é carga perdida
A v1.37.3 fez a carga **limitar** o plano de concentração, mas nada dizia que havia carga parada no
máximo. Carga volta ~1/dia e **não acumula além do teto**: quem está cheio joga uma carga fora por
dia. É o mesmo desperdício da barra de concentração cheia, que já era avisado no login desde sempre.

- **`Plan.Cargas()`** e o bloco **Agenda de cargas** no fim da aba Plano: receita, personagem,
  cargas agora, quando nasce a próxima, lucro por carga e o total gastando as de agora. Clique abre
  a receita na janela da profissão.
- **Ordena pelo lucro por carga, não por "está cheia".** Ordenar pelo cheio parecia certo e estava
  errado: nos dados reais enterrava a melhor receita (Sunfire Silk Bolt, 40,10o por carga, em 27/30)
  embaixo de quatro transmutações cheias e **todas dando prejuízo**. A urgência do cheio aparece no
  destaque vermelho da linha; a ordem responde "onde gasto a carga".
- **O aviso conta só o que vale gastar.** Dos 20 encargos cheios da conta do Rafael, 18 são
  transmutações com lucro negativo pelo preço de hoje — não craftar essas é a decisão certa, não
  desperdício. Avisar sobre 20 cargas viraria um alarme que se aprende a ignorar; o aviso diz 2.
- **Piso de 1o por carga** (`Plan.CARGA_PISO`) no aviso, não na tabela. O Arcanoweave Bolt fica
  30/30 a 0,79o por carga: tecnicamente é ouro parado, na prática ninguém loga para fazer 30 crafts
  de 0,79o. Na tabela ele continua, porque lá você foi olhar de propósito.
- Baú cujo conteúdo o addon ainda não aprendeu aparece com **"sem preço"** e fora da conta, em vez
  de 0 parecendo "não vale".
- Teste: **t130.lua**.

### 5. Aba Reinos: onde o item vale mais, e quando o preço do seu reino está mentindo
A receita de encantamento que o Uriuri pegou numa imersão contou **200k de lucro** que não dava para
realizar: no Goldrinn ninguém pagava aquilo e em outro reino caía a 1/4. A v1.38.3 passou a
**limitar** o preço (min(reino, região) no Livro, teto do anúncio fora do mercado) — mas limitar é
remendo. O `min()` devolvia o menor e pronto, **sem nunca dizer que os dois lados estavam a 4x de
distância**.

- **`Craft/Realms.lua`** (nova aba, no grupo Mercado). Duas coisas:
  1. compara o preço do **seu reino** com a média da **região**, agora, e marca o que está fora.
     Reino muito acima da região costuma ser um anúncio solitário caro, não mercado — vermelho.
     Muito abaixo é lugar bom de comprar — azul;
  2. **guarda o preço de cada reino em que você loga** (`RoyalRevenueDB.realms`, que é da conta
     inteira), para "no Medivh isso valia o dobro" deixar de ser palpite. O retrato é gravado no fim
     do `RepriceAll`, que já roda no login depois do TSM carregar: enche sozinho conforme ele joga
     os alts de Medivh, Illidan, Stormrage e Azralon.
- **Razão alta sozinha não basta:** tem piso em ouro (`realmGapMin`, 50o). 4x num item de 4o é 3o de
  diferença, não notícia. Ajustes: `realmGapRatio` (2x) e `realmGapMin`.
- **Defeito achado ao escrever o teste:** a tela usava `r.name` e `r.quality` da linha da receita
  para as três variantes (normal, concentração, mix). Mas `r.name` é o nome da **receita** e
  `r.quality` é a da variante normal — o item do mix saía com o nome e a estrela errados. É a mesma
  classe do acessório 2 do Saalla. Agora cada variante leva o seu (`itemID` → `quality`,
  `concItemID` → `concQuality`, `mix.itemID` → `mix.quality`), como o `Sales.RecipeMap` já fazia.
- Teste: **t131.lua**, com o par de números do bug real (167.865o no reino contra 42.000o na região).

### 6. Limpeza
- **`recoMinShare` não era vestigial** — era mal explicado. Ele filtra a lista de receitas (caminho
  sem concentração) e continua fazendo sentido lá: é "não recomende o que não gira". O que estava
  errado é a configuração não contar que ela é **ignorada no plano de concentração** enquanto
  "Limitar os crafts ao que o mercado absorve" está ligado (onde o teto em unidades responde a mesma
  pergunta direto). A dica da configuração agora diz isso.
- **`Sales.Refresh()`**: função vazia, zero chamadores desde que a tela de vendas foi para o Livro.
  Removida.
- **`ns.Acerto.Invalidate()`** passou a ser chamada de verdade, quando o correio registra uma venda
  nova — senão a aba Acerto ficaria até 60 s mostrando o número velho logo depois de uma venda.
- Varredura de funções públicas sem chamador: sobraram 3, e as 3 são ganchos de teste deliberados
  (`_ResetCharKey` x2, `_ResetPriceCache`).

### Diff da suíte (10 arquivos, todos esperados)
- **t110, t124**: as duas abas novas entram na varredura de geometria e o bloco de cargas engorda a
  aba Plano (247 → 433 widgets) — **0 widgets fora do canvas** em todas.
- **t128, t129, t130, t131**: os testes novos (falham na v1.39.4 por falta dos módulos, como esperado).
- **t90, t91, t92**: o aviso novo de cargas paradas no login, mais jitter de milissegundos.
- **t74**: difere só no prefixo do caminho do baseline.

### 7. Correio de pedido de fabricação: quem encomendou não teve receita
Achado investigando o Light's Potential nos dados reais, a pedido do Rafael.

O Livro lançava **todo** item que chega por correio de pedido como receita ("Recompensas pelo
correio", conta 3.2.13). Mas são dois casos opostos:

- **você fabricou para alguém**: a comissão e a recompensa são receita de verdade;
- **você encomendou**: o item que chega é produção que *você pagou* (reagente + comissão da ordem).
  Lançar como receita conta **duas vezes**, porque a venda na casa de leilões vem depois.

Na conta do Rafael isso deu **19.005,74o de receita fantasma só no Light's Potential**: 1.487
unidades que ele encomendou nos próprios alts (pagou 25,02o de taxa de pedido em 13/10 e comprou
5.766,00o de reagente no mesmo dia).

- **O jogo distingue, e agora o addon usa isso.** `C_Mail.GetCraftingOrderMailInfo(i)` devolve
  `crafterName` quando a outra parte é o fabricante (logo o cliente sou eu) e `customerName` quando
  a outra parte é o cliente (logo fabriquei eu). Confirmado contra o
  `LibTSMWoW/Source/API/Inbox.lua` do TSM, que lê os mesmos campos.
- Item de pedido **que eu encomendei** passa a ser **conversão** (`Ledger.ItemConv`, conta 5.3.02,
  valor 0 e valor de mercado só informativo em `e.x`) — a mesma vala do Desencantar, que existe
  justamente para "o material chegou mas não é receita nova".
- **Pedido que não se completou** (`reason ~= RcoCloseFulfill`) devolve material próprio: também
  conversão, não receita.
- Sem a API (cliente antigo), cai no comportamento de antes sem erro.

**Leilão que não vendeu já estava certo.** O Rafael lembrou que venda que falha devolve o item pelo
correio; conferido que isso nunca virou receita — correio da casa de leilões não casa com nenhuma
palavra do `ORDER_WORDS`, e o caminho de item do correio sai antes de lançar ("compras, correio,
trocas e bancos não são ganho de atividade"). O teste fixa esse caso para não regredir.

- Teste: **t132.lua**, com os seis casos (encomendei, fabriquei, pedido expirado, leilão devolvido,
  sem a API, e o efeito no DRE). Precisou stubar o correio e os globais de mensagem de loot, que o
  harness não tinha — o `Ledger.BuildPatterns` montava lista vazia e nenhuma mensagem casava.

**Dado histórico não foi mexido.** Dos 57.232,18o lançados em 3.2.13 como receita de item,
**26.718,00o** (37 lançamentos) são de itens que a conta sabe fabricar — candidatos a receita
fantasma. Mas parte pode ser recompensa legítima de pedido de NPC (o `Transmute: Mote of Light`, com
4.004 unidades, tem cara disso), e o lançamento salvo não guarda de que lado do pedido ele veio.
Uma correção única (`Ledger.MoveEntry(c, e, nil, nil, hist)` já reclassifica e acerta os totais do
dia) fica à espera da decisão do Rafael, porque mexe no livro-caixa dele.

### 8. O `count` da venda no correio estava na posição errada (achado na mesma apuração)
As 13 vendas de Light's Potential no log próprio do addon estavam **todas com `qty = 0`**, e o
`price` guardava o total da carta em vez do preço unitário.

- **Causa:** `Own.lua` lia `count` como o **10º** retorno de `GetInboxInvoiceInfo`, e ele é o **11º**
  — o 10º é `etaMin`, que vem 0. Conferido contra o `LibTSMWoW/Source/API/Inbox.lua`, que lista a
  ordem completa (`invoiceType, itemName, playerName, bid, buyout, deposit, consignment, _,
  etaHour, etaMin, count`).
- **E o 0 passou batido** porque `count or 1` não cai no padrão quando `count` é 0: **0 é verdadeiro
  em Lua**. É a regra 2 do CLAUDE.md pegando de novo, no mesmo lugar onde já pegou no ajuste do
  Livro. Agora a guarda é explícita (`count > 0`).
- Importa porque é o caminho **sem TSM Accounting**: é dele que a nova aba Acerto tira as vendas
  quando o TSM não está instalado, e com `qty = 0` ela compararia quantidade nenhuma.
- Teste: t132.lua, blocos 7 (200 unidades por 247o -> 1,24o/unidade) e 7b (carta sem `count` cai no 1).

### 9. "Rendimento real" subestimava — e isso trocou o sinal de uma apuração de lucro
Saiu da pergunta do Rafael: "o multicraft dessa poção chegou a sair 20 unidades com o custo de 1
craft, considerando isso precisamos alterar algo?". Precisava, mas não era onde parecia.

- **O modelo de multicraft está certo e não foi mexido.** Conferido contra as 279 fabricações dele
  do Light's Potential: o addon usa 34,64% de chance de proc, o medido deu **34,77%** — 0,05 desvio
  padrão. O `ExtraPerProc` já come o extra medido por proc (7,76), então a parte do cálculo que
  importa já vinha dos dados dele. As 20 unidades que ele lembra são cauda: o multicraft proca em
  ~1 de cada 3 fabricações e, quando proca, soma ~7,8 — nos outros dois terços sai a base e pronto.
- **O defeito estava na exibição.** O tooltip da receita mostrava `o.items / o.n`, mas o `n` conta a
  fabricação e o `base`/`items` só entram quando a **saída é observada**. No dado dele o `n` diz 279
  e a base observada equivale a 269 fabricações: o tooltip anunciava **7,43 por fabricação** enquanto
  o cálculo usava **7,69**.
- Agora normaliza pela base observada (`items / (base / qty)`) e a contagem mostrada é a de
  fabricações com saída observada, não o `n` cru.
- **Por que isso não é cosmético:** numa margem de ~0,5o por unidade, 3,5% de rendimento é metade do
  lucro. Foi essa diferença que fez a apuração do Q1 do Light's Potential parecer prejuízo. Medido
  no dado da fixture: 7,37 → custo 11,23o/un → margem +0,50o/un; normalizado 7,72 → custo 10,73o/un
  → margem +1,01o/un. Em 1.600 unidades, a diferença entre 801o e 1.609o.
- Teste: **t133.lua** — valida o modelo de proc contra as fabricações registradas (e documenta que
  ele está certo, para ninguém "consertar" o que funciona) e cobra a normalização. O valor absoluto
  não entra na asserção porque muda com a fixture; o que se cobra é a relação.

### 10. A aba Reinos saiu (o Rafael estava certo), e o que ela queria dizer foi para a Auditoria
Feedback dele depois de abrir a aba: "todos os itens ali são craftados, todos super inflados e com
vendas beirando a inexistência; não vejo uso a não ser ver o que não vai me dar lucro".

Medido no dado dele, e ele tem razão — o problema é a **premissa**, não o acabamento:

- a aba marcava **156 de 558** itens; **73% deles vendem menos de 1/dia** (na população geral são
  24%). Só 5% passam de 10/dia, contra 60% da população;
- dos 156 marcados, ele vendeu **exatamente zero**;
- o maior da lista, `Junker's Multitool`, tinha razão de **389x** e gira **0,04/dia**. Depois dele:
  `Hobbyist Rolling Pin` 59x a 0,23/dia, `Hobbyist Scribe's Quill` 97x a 0,08/dia.

A razão é circular: **preço divergente é causado por falta de liquidez.** Um anúncio solitário caro
num item morto. Filtrar por divergência é filtrar pelo sintoma de "não tem mercado", e a aba virou
uma lista do que não dá para vender. Somando: o que ele de fato vende é commodity (poção, tecido),
e commodity negocia na casa de leilões da **região inteira** — não existe diferença de reino para
explorar ali. O que sobrava na lista era equipamento, ferramenta de profissão e decoração, que é
justamente o que não gira.

**O que motivou a aba era real** (a receita de encantamento da imersão, com 200k de lucro
irrealizável), e isso fica — no lugar certo:

- **`Pricing.RealmGap(itemID)`**: razão entre o preço do seu reino e a média da região.
- **`ns.Provenance`** passa a devolver `nivel = "fraco"` para a venda quando a razão passa de
  `realmGapRatio` (2x), com a nota "seu reino está N,Nx a região: provável anúncio solitário". Isso
  aparece na **Auditoria**, em "Procedência dos números", para a receita que ele está olhando —
  onde ele já vai conferir de onde veio o número, em vez de uma aba com 156 itens mortos.
- O addon **já limitava** o preço nesse caso (`BoundBySale`, v1.38.3). O que faltava era *dizer* que
  o número é frágil, em vez de limitar calado.

Saíram: `Craft/Realms.lua`, a aba 13, o gancho que gravava o retrato de preço de cada reino no
`RepriceAll` (ninguém mais lê, e eram ~558 itens por reino no SavedVariables), o `realmGapMin` e as
19 chaves de tradução da aba. `realmGapRatio` ficou, agora com emprego.

- Teste: **t131.lua** reescrito — confere que a aba não existe mais, o `RealmGap` nos quatro casos
  (incluindo os números reais da imersão), a procedência virando "fraco" só acima do limiar, o
  limiar configurável, o comportamento sem TSM, e a Auditoria desenhando com o aviso.

### 11. Encantamento não existia para o addon (print/relato do Rafael)
"No enchant, quando se quer vender na AH usamos um material e pronto, temos um enchant para vender;
só que o addon não reconhece porque o nome e o ID mudam."

- **Causa:** encantamento não produz item, produz um efeito. Para vender, aplica-se num **Pergaminho
  Encantado** e aí sai um item, com `itemID` e nome próprios. O `GetOutputItemID` não achava saída
  nenhuma e o scan descartava a receita inteira (`if not itemID then skipped = skipped + 1`).
- **Medido no SavedVariables real:** das 36 receitas de Encantamento do Radünz-Medivh, **zero** eram
  encantamento. Só varas, óleos, ilusões, Gleeful Glamours e brinquedos — exatamente o que já
  produz item. Toda a parte que dá dinheiro estava invisível.
- **O jogo não expõe esse itemID.** O CraftSim resolve com uma tabela mantida à mão
  (`ENCHANT_RECIPE_DATA[craftingDataID] = { q1, q2, q3 }`), e ela é privada (`select(2, ...)`): não
  dá para ler de outro addon. Então o addon **aprende**, que é o padrão da casa (Containers aprende
  o baú, Salvage aprende a saída, `yieldBy` aprende o multicraft). Três caminhos:
  1. **ao fabricar** — o `TRADE_SKILL_ITEM_CRAFTED_RESULT` já trazia `data.itemID` junto de
     `data.isEnchant`, e o handler de rendimento **lia esse número e jogava fora**. É o único lugar
     em que o jogo entrega o itemID do pergaminho. Guarda por qualidade (`data.craftingQuality`);
  2. **pela bolsa** — o pergaminho se chama igual à receita, então item na bolsa com nome idêntico
     resolve na hora, sem fabricar;
  3. **pelo scan da casa de leilões** — o `Own.lua` já lê nome e `itemID` de **todo** anúncio. O
     encantamento que sobrou sem pergaminho fica anotado pelo nome (`LucroCraftDB.enchantPend`) e o
     scan fecha a conta, reprecifica e avisa no log.
- `LucroCraftDB.enchantItem[recipeID] = { [qualidade] = itemID }`, da conta inteira (o pergaminho é
  o mesmo item em qualquer personagem). `ns.EnchantItem(recipeID, q)` devolve a qualidade pedida ou
  a mais baixa conhecida, igual à convenção do `qualityItemIDs[1]`.
- **O rendimento segue de fora:** encantamento não tem multicraft, e o `yieldBy` continua sem
  receber essas fabricações. Conferido no teste, porque era fácil poluir ao mexer nesse handler.
- Teste: **t134.lua** — o mapa (gravar, ler, qualidade, a mais baixa por padrão, recusar lixo), o
  aprendizado no evento de craft com a checagem de que o `yieldBy` ficou limpo, o craft normal
  continuando a contar rendimento, o pendente resolvido por nome (e não resolvido por nome errado),
  e a ligação nos dois pontos de scan conferida na fonte.

#### Correção do próprio conserto (relato: "fiz o reload no priest, scan da ah feito, porém não carregou")
O primeiro desenho tinha uma **dependência de ordem** que eu não vi e cuja instrução eu passei
errada. Ele rodou o scan da casa de leilões **antes** de abrir a profissão de Encantamento: naquele
momento `LucroCraftDB.enchantPend` ainda era `nil`, a guarda curto-circuitou, e o scan passou por
~50 mil anúncios sem resolver nada. Só depois a profissão anotou os 100+ pendentes — tarde demais.
Confirmado no SavedVariables dele: `enchantPend` com 100+ nomes reais (`Enchant Chest - Mark of
Nalorakk`...) e `enchantItem` **inexistente**.

- **`ns.ItemIDByName(nome)`**: `C_Item.GetItemInfo` aceita **nome** e devolve o link, de onde sai o
  itemID, para qualquer item que o cliente já tenha em cache — e o pergaminho está, porque ele já
  vendeu esses encantamentos (achei "Enchant Chest - Mark of the Worldsoul" e "Enchant Weapon -
  Berserker's Rage" no log de vendas do próprio addon, com nome **idêntico** ao da receita, o que
  também confirma que o casamento por nome é válido). Sem ordem, sem bolsa, sem fabricar, sem scan.
- O scan da profissão tenta **o nome primeiro**, depois a bolsa, e só então anota como pendente.
- **`ns.ResolvePendingEnchants()`** varre a lista de pendentes e roda no fim do `RepriceAll` (login,
  depois que o TSM carrega e com o cache de itens quente), então quem já tinha pendente não precisa
  reabrir a profissão: resolve no próximo login e diz quantos no log.
- Teste: t134.lua ganhou os blocos do `ItemIDByName` (nome conhecido, desconhecido, entradas
  inválidas) e da varredura (resolve o que dá, **guarda o que o cliente ainda não conhece**, e some
  com a lista quando fecha tudo).

#### A qualidade do pergaminho (auditoria pedida pelo Rafael, priest + warlock)
Com o conserto no ar, 6 encantamentos entraram e **38 seguiram pendentes** — e os 6 que entraram
mostravam prejuízo em todos: resolveram **só a qualidade 1**, e o pergaminho q1 vale de 0,14o a
5,00o. O dinheiro está no q3.

Causa: as três qualidades do pergaminho **se chamam igual** (são 3 itemIDs com o mesmo nome), então
o caminho por nome não distingue e tudo entra como q1.

Era tentador deduzir pela ordem do itemID. **Não dá:** na tabela do CraftSim, 96 de 103
encantamentos têm `q1 < q2 < q3`, mas **7 estão fora de ordem** (4 decrescentes, 3 embaralhados).
Trocar q1 por q3 num cálculo de lucro é pior que não mostrar nada. Então a qualidade só entra por
fonte definitiva:

- **`C_TradeSkillUI.GetRecipeQualityItemIDs(recipeID)`**, tentada primeiro no scan: devolve um itemID
  por tier. O CraftSim não a usa para encantamento (resolve pela tabela à mão), mas tentar é de
  graça — e se o jogo responder, sai q1/q2/q3 certo de uma vez e os 38 pendentes somem juntos.
- **o evento de craft**, que traz `craftingQuality` junto do itemID.
- o caminho por nome continua, mas **só quando a API não responde**, e entra como q1 assumido.
- Teste: t134.lua ganhou o bloco de qualidade (a ordem das tentativas conferida na fonte, mais o
  craft de q1 e q3 gravando cada um no seu tier).

- **Limitação que sobra:** se o cliente nunca viu o item (conta nova, encantamento que ele nunca
  anunciou nem vendeu), o nome não resolve e a receita segue pendente até fabricar um, ter o
  pergaminho na bolsa, ou um scan da AH que pegue o anúncio.

#### O que a auditoria achou na Alfaiataria (e não é defeito)
- **Nenhuma receita faltando:** 68 no priest e 29 no warlock, todas listadas e com custo calculado.
- 27 (priest) e 6 (warlock) **sem preço de venda**, e isso está certo: são os conjuntos Martyr's,
  Sunfire e Arcanoweave, as peças de profissão Thalassian e as 6 capas cosméticas. O `audit.prices`
  dessas receitas tem preço dos reagentes e **nenhum registro para o item final** — o TSM devolveu
  nil. Cruzando com a contabilidade dele: esses 28 itens não aparecem em **nenhuma** das 60 mil+
  transações registradas (51.512 vendas e 6.121 compras no Goldrinn, 8.707 no Medivh).
- O que diferencia: `Martyr's Vestments` é épico (IQ4) com bônus de ilvl e `lowVolume=true` —
  equipamento fabricado que se entrega por **pedido**, não pela casa de leilões. As capas são IQ2
  "Wardrobe Enhancements" com `difficulty=0` e sem tiers de qualidade: cosmético. Em contraste,
  `Elegant Artisan's Alchemy Coveralls` (mesma categoria, tier anterior) tem preço completo do TSM.
- Fica como ideia, não como correção: para equipamento vendido por pedido, a referência de valor é a
  **comissão do pedido**, não um preço de AH que não existe.

#### O tier do pergaminho (relato: "abri a profissão, fiz o scan da ah e mesmo assim não funcionou")
A identificação **funcionou**, e mais do que ele viu: depois do scan da casa de leilões, 44
pergaminhos achados, **0 pendentes**, e o Encantamento do priest saltou de 42 para **66 receitas**.
O que não funcionou foi o número: **todos entraram no tier 1**, e 27 das 30 receitas apareciam com
prejuízo. De fora, "não funcionou" — e com razão, porque uma lista de prejuízos falsos não serve.

- **Causa:** as qualidades do pergaminho são **itens diferentes com o mesmo nome**. Resolver por nome
  acha *um* dos tiers e não há como saber qual, então tudo entrava como q1. Pior: sem o id do outro
  tier, a curva de concentração ficava sem o preço do item que ele de fato vende.
- **A fonte definitiva existia e o TSM já usa:**
  `C_TradeSkillUI.GetItemCraftedQualityByItemInfo(itemID)` devolve o tier de um item fabricado
  (`LibTSMWoW/Source/API/TradeSkill.lua:400`, com `GetItemReagentQualityByItemInfo` como reserva).
  Agora `ns.CraftedTier(itemID)` pergunta ao jogo, e o `LearnEnchantItem` sem tier explícito
  **pergunta em vez de assumir q1**.
- **`ns.RetierEnchants()`** refaz o que já está gravado, movendo cada pergaminho para o tier certo.
  Roda no fim do `RepriceAll` (login) e diz quantos moveu — os 44 da conta dele se acertam sozinhos.
- **O nome da receita passou a ser permanente** (`LucroCraftDB.enchantName`, migrando o
  `enchantPend`). Antes era apagado no primeiro acerto, e por isso o **segundo tier nunca entrava**:
  o scan da casa de leilões via o outro id e não tinha mais com o que casar.
- **O scan monta a lista de qualidades** com o que aprendeu (`qIDs`), que é o que faz o cálculo usar
  os dois tiers. Só monta com a sequência **completa a partir do tier 1**: com buraco no meio o
  `#qIDs` mentiria e a qualidade sairia trocada.

**Defeito grave que o teste pegou antes de ir para o jogo:** `ns.EnchantItem(recipeID, q)` caía para
o tier mais baixo quando o tier pedido não existia. O laço que monta o `qIDs` nunca chegaria a `nil`
e **giraria para sempre** — travaria o scan da profissão. Agora tier pedido é ou tem ou não tem.

- Teste: t134.lua ganhou os blocos do tier (`CraftedTier`, aprender sem tier perguntando ao jogo,
  `RetierEnchants` movendo o gravado errado e **não** mexendo no que o jogo não sabe, o segundo tier
  entrando depois do primeiro, e o buraco no meio não virando lista).

#### As receitas não aprendidas (relato: "carregou boa parte, porém não carregou os recipes que eu não sei fazer no priest")
**Elas estão carregadas.** No dado dele o Encantamento do priest tem **28 receitas não aprendidas**
guardadas em `entry.unknown`, com itemID e preço — `Enchant Boots - Shaladrassil's Roots` a 1.022o,
`Enchant Chest - Mark of the Rootwarden` a 899o, e por aí. (Procurei no lugar errado na primeira
passada: as não aprendidas ficam em `entry.unknown`, não em `entry.rows`.)

O que as esconde é o filtro do terceiro grupo da lista de receitas, e é **por desenho**: receita não
aprendida só aparece com `profit > 0` (`UI.lua`, "receitas desconhecidas: só as variações que dão
lucro"). Faz sentido — o grupo existe para dizer o que vale a pena aprender. Mas com **um tier só**
de pergaminho o lucro sai negativo, e aí elas somem. Das 28, 13 passam o filtro; das 14 que são
pergaminho, só 3.

Ou seja: **mesma causa raiz, não um defeito novo.** O conserto é completar o tier.

- **Segunda fonte definitiva de tier:** `GetRecipeOutputItemData(recipeID, {}, nil, q)` — a **mesma**
  API que o addon já usa para pegar o link do equipamento em cada qualidade (`OutLinkAt`). Para
  encantamento nunca tinha sido tentada, porque o `GetOutputItemID` a chama **sem** qualidade, e sem
  qualidade ela não responde para encantamento. Com a qualidade explícita é outra consulta.
  - só aceita o resultado quando os tiers devolvem itens **diferentes**: um id repetido em todas as
    qualidades não diz nada sobre tier;
  - um id só para todas as qualidades entra sem tier, e aí o `CraftedTier` decide;
  - não repete o trabalho quando o tier 2 já é conhecido, para scan repetido não pagar as chamadas.
- **E enquanto falta tier, a Auditoria passa a dizer.** `ns.Provenance` devolve `nivel = "fraco"` com
  "só uma qualidade do pergaminho é conhecida: o lucro está incompleto". Mostrar prejuízo com cara de
  certeza, quando o preço é de um tier e o custo é do craft inteiro, é pior que admitir o furo.
  Receita que não é encantamento não é afetada (conferido no teste).
- Teste: t134.lua ganhou o bloco das não aprendidas (o filtro de lucro confirmado na fonte do
  `UI.lua`), a ordem das tentativas da API nova, e o aviso de tier incompleto aparecendo só para
  encantamento com um tier.

### 12. Travamento relatado no CurseForge: infinito chegando no formatador de ouro do jogo
Primeiro bug reportado por alguém de fora. Comentário do **Lokir** em 19/10:

```
17x integer overflow attempting to store nan
Blizzard_SharedXML/FormattingUtil.lua:92   GetMoneyString
RoyalRevenue/Craft/Pricing.lua:481
RoyalRevenue/Craft/UI.lua:1079
locals: money = Infinite · goldString = "nan|TInterface\MoneyFrame\UI-GoldIcon:0:0:2:0|t"
```

- **Causa:** `if r.concCost and r.concSale then ... r.perConc = r.concProfit / r.concEff`.
  Com `concCost = 0` a guarda **passava**, porque **`0` é verdadeiro em Lua** — regra 2 do CLAUDE.md,
  e a **terceira** vez nesta base (o ajuste de saldo do Livro e o `count` do invoice foram as outras
  duas). O `EffectiveConc` devolvia o próprio `0` no ramo sem stats, e `concProfit / 0` = infinito.
  O infinito ia para o `GetMoneyString` do jogo e derrubava a interface.
- **Por que o fixture não pegava:** com stats ligados o `EffectiveConc` cai em
  `math.max(conc - ing*refund, 1)`, e o piso de 1 salvava. O estouro exige o outro ramo —
  `not Cfg("useStats") or not st or st.ing <= 0` —, que é o de quem joga com os stats **desligados**
  ou numa receita sem engenhosidade.
- **`concCost = 0` é a receita cuja qualidade de cima sai sem gastar concentração** — justamente o
  caso que o Rafael levantou nesta sessão (pedido pedindo Q4 que a perícia já alcança). Isso nunca
  foi jogada de concentração: é craft normal numa qualidade melhor, e "ouro por ponto" não existe
  ali. Agora marca `r.concFree` e **preserva o `concProfit`**, para a receita não desaparecer.
- **Conserto em três níveis**, porque um só não bastava:
  1. a divisão exige `concCost > 0` e `concEff > 0`;
  2. `EffectiveConc` devolve `nil` para `conc <= 0` em vez de devolver o zero;
  3. `Pricing.Finito(n)` barra `nan` e `±infinito` no `FormatGold`/`FormatMoney`. Venha de onde vier
     uma divisão por zero futura, a tela mostra travessão em vez de derrubar a interface.
- Teste: **t135.lua**, com a reprodução medida nas duas pontas. Na v1.39.4:
  `concEff=0 · perConc=-1.#INF · FormatMoney="-1.#INFc"`. Na v1.40.0: `nil`, `nil` e `—`.
  Mais a varredura que confirma zero campo com infinito/nan em toda a fixture.

## v1.40.1 — valor secreto comparado (BugGrabber do hunter)
Erro capturado no BugGrabber, sessão 239, 26/10 08:46, na coleta do Nazdru:

```
Craft/Gather.lua:269: attempt to compare field 'duration'
(a secret number value, while execution tainted by 'RoyalRevenue')
locals: cd = { duration=<secret number>, startTime=<secret number>, modRate=<secret number> }
        spellID = 1270573
```

- **Causa, e a parte fina:** o código **já tinha** guarda de tipo —
  `if ok and cd and type(cd.duration) == "number" and cd.duration > 2 then` — e ela **não protege**.
  `type()` de um número secreto devolve `"number"`: os locals do relato mostram literalmente
  `(*temporary)="number"`. A guarda passa, e a comparação seguinte estoura. Só `issecretvalue`
  (`root.AnySecret`) protege. É a regra 5 do CLAUDE.md, e duas linhas acima, na **mesma função**, o
  `name` já era conferido com `issecretvalue` — o cooldown não era.
- O cenário: Overload numa coleta dentro de instância ou em combate, onde o recarregamento do
  feitiço vem secreto.
- **Irmãos consertados na mesma passada**, achados por varredura:
  - `InvestView.lua`: `a.expirationTime` de uma **aura** usada em conta. Aura é um dos casos que a
    regra 5 cita, e isso roda no handler de `UNIT_AURA`, que dispara justamente em combate;
  - `Scanner.lua` e `Salvage.lua`: os retornos de `GetRecipeCooldown` — mesma família de API do
    `GetSpellCooldown` que estourou. `(v or 0) > 0` também não protege, porque número secreto não é
    `nil`.
  - Os outros acertos da varredura foram descartados com motivo: preço do TSM/Auctionator, dados da
    janela de profissão, atlas e `UnitStat("player")` não vêm secretos, e
    `GetConcentrationCostForSkill` é método do CraftSim, não API do jogo.
- Teste: **t136.lua**. Demonstra a armadilha (`type(secreto) == "number"` e `(secreto or 0) > 0`
  passando), cobre o `AnySecret` com vários argumentos e sem a API no cliente, confere os quatro
  pontos guardados, e **varre** as famílias `GetSpellCooldown` / `GetRecipeCooldown` /
  `expirationTime` exigindo guarda por perto — conferido que a varredura falha de verdade quando uma
  guarda é removida, senão não valeria nada.

### O outro erro do BugGrabber era velho
`Craft/UI.lua:245: attempt to call a nil value`, 24 vezes em 18/10, com `aba=10` (Auditoria) e um
recipeID nos temporários: o laço que acompanha a receita selecionada chamando algo inexistente.
Sessão **155** contra a **240** atual, e foi no meio do dia em que eu estava reescrevendo o `UI.lua`
— estado transitório de um `/reload` com o código entre duas formas. As quatro funções do laço
(`AuditWatch`, `AuditFollowing`, `SelectedRecipeID`, `AuditFollow`) existem hoje, e o t136 fixa isso.

## v1.40.2 — consumível no banco não entra na masmorra (relato do Rafael)
"Na aba Mercado > Consumíveis diz que tenho comida, porém no banco e em outros personagens não me
adianta: tenho que ter elas na bag para poder usar na dg."

- **Causa:** `Consum.Groups` usava `Plan.Count.own` → `OwnCountRaw` →
  `C_Item.GetItemCount(id, true, false, true, false)` — `includeBank` e `includeReagentBank`
  **ligados**. Para **craftar** isso está certo, e é de propósito: o `Stock.Usable` soma bolsa +
  banco do personagem + banco do bando, porque tudo aquilo serve para fabricar. Para **consumível**
  não serve: o que está no banco não entra na masmorra com você.
- **O conserto não é mandar comprar.** Seria gastar ouro no que ele já tem. São **três** estados, e
  agora a lista mostra os três:
  - **na bolsa** → pronto;
  - **no banco** (dele ou do bando) → `pegue N no banco`, em amarelo, e **não** entra no "comprar";
  - **nem um** → comprar, como antes.
- `Stock.InBags(itemID)` expõe a divisão que o `RawUsable` **já calculava** e não devolvia: na bolsa,
  no banco do personagem, no banco do bando. O `Stock.Usable` segue somando tudo — não mexi nele,
  porque para o craft a conta antiga é a correta (conferido no teste).
- **Outro personagem: o addon admite que não sabe.** O retrato guardado
  (`LucroCraftDB.inv[char].items`) soma bolsa e banco sem separar, então não há como afirmar que está
  na bolsa. Esse número entra como "tem, em algum lugar" e a linha diz
  "(de outro personagem: pode estar no banco)". Melhor que fingir precisão que o dado não tem.
- O tooltip trocou "Tem (bolsa + banco)" por "Na bolsa (é o que serve na masmorra)" mais as linhas
  do banco, para a lista de consumíveis. As outras listas (Plano, Fila) seguem com o rótulo antigo,
  porque lá a conta antiga é a certa.
- Teste: **t137.lua** — a divisão do `Stock.InBags`, o caso exato do relato (precisa 20, bolsa 0,
  banco 20 → não diz que tem e não manda comprar), os cinco estados de bolsa/banco, o banco do bando
  contando como "pegar", o alt admitindo que não sabe, e a aba Comprar desenhando dentro do canvas.

## v1.40.3 — interface 120107 (patch 12.1.7 do jogo)
- O jogo subiu para **12.1.7** (build 71240, lido de `.build.info`), então a interface passa a ser
  `120107`. Conferido por duas fontes independentes: 90 addons instalados já declaram `120107`
  (incluindo `!BugGrabber` e Auctionator) e a página "Patch 12.1.7/API changes" da Warcraft Wiki
  lista `TOC: 120107`.
- `RoyalRevenue.toc`: `## Interface: 120107, 120105, 120100, 120007, 120005`. O valor novo entra
  **primeiro** pelo mesmo motivo da v1.34.7 (`cut -d, -f1` no `Build release.json`).
- Mudanças de API do 12.1.7 conferidas contra o código — nenhuma afeta o addon:
  - **GUID ofuscado** (servidor e spawn ID de cast, criatura, veículo, pet e objeto): o único uso de
    GUID é o de **item** no `OnLootReady` (`Livro/Ledger.lua`, `^Item%-` → `C_Item.GetItemIDByGUID`),
    fora da lista.
  - **`[Game]`/`[Family]` no `.toc` deixam de ser expandidos**: o `.toc` não usa nenhum dos dois.
- Validação: os 37 arquivos do `.toc` existem; `check.sh` limpo; 106 saídas dos testes com **zero**
  diferenças contra a v1.40.2. BugGrabber: os 3 erros do Royal Revenue registrados (18/10, 26/10,
  04/11) são anteriores às correções da v1.40.0/v1.40.1; nenhum novo. O jogo ainda não foi aberto no
  12.1.7 (`lastAddonVersion` = 120105), então falta o teste no jogo.
