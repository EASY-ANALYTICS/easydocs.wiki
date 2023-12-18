
### PEERES01 – Ponto de Entrada Ao fazer uma busca de produto

Parâmetros que o PE PEERES01 irá disponibilizar:

* cBusca = O texto digitado na pesquisa do produto
* tbSelect = Tabela de preço caso tenha selecionado
* aJsonfields = Todas as propriedades e valores do Json de busca

Retorno: A nova query a ser usada na busca, lembrando que na nova query deve manter os nossos ‘apelidos’ das colunas já usadas.
São elas:

* CODIGO;
* NOME;
* VALOR;
* ESTOQUE; 
* B1_TIPO;
* B2_LOCAL;
* B2_LOCALIZ;

Exemplo de chamada:
cQuery := ExecBlock("PEERES01",.F.,.F.,{cBusca,tbSelect,aJsonfields})

### PEGORC01 – Ponto de entrada no início do processo da venda
Parâmetros:
* _aCab = Cabeçalho da venda, nesse caso será vazio
* _aItemOC = Itens da venda, nesse caso será vazio
* _aParcela = Parcelas, nesse caso será vazio
* Origem da chamada = Nesse caso enviará a string "EASY_GERORC_INICIO"
* nOpc = Opção da operação, nesse caso será NIL
* lGeraPV = Se gera pedido de venda ou venda assistida, busca doparâmetro SuperGetMv("MV_EASYGPV",,.F.)

Retorno: Nenhum 

Exemplo de chamada: ExecBlock("PEGORC01",.F.,.F.,{{},{},{},"EASY_GERORC_INICIO",,@lGeraPV})


### PEGORC01 – Ponto de entrada para manipular os itens do orçamento

### PEGORC01 – Ponto de entrada antes do execauto de venda assistida

### PEGORC01 – Ponto de entrada depois de fazer execauto de venda assistida

### PEGORC01 – Ponto de entrada após a transmissão da NFC-e

### PEGORC01 – Ponto de entrada após a transmissão da NFC-e

### PEGORC01 – Ponto de entrada para manipulação dos itens do pedido de venda

### PEGORC01 – Depois de fazer execauto do pedido de venda(MATA410)

