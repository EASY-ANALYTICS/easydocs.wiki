**Introdução:**

O Easy.Mobile oferece a opção do sistema perguntar: **Deseja imprimir o Cupom Fiscal?**

Recurso disponível para acelerar o processamento da venda, se confirmado, o sistema envia os dados para o ERP e aguardará o retorno para garantir o processamento bem-sucedido da impressão do Cupom Fiscal, se a opção 'Não (Cancelar)' for selecionada, o sistema entenderá que não deverá aguardar o processamento do cupom fiscal e encaminhará imediatamente as informações para o ERP, sem esperar pelo processamento da venda, transmissão do cupom fiscal, liberando a operação para executar nova venda.

**Benefícios:**

* O sistema Easy.Mobile estará rapidamente pronto para uma nova venda;
* Agiliza o processamento da operação caso optar por não imprimir o cupom;

> Ainda será possível realizar a impressão do cupom fiscal, basta selecionar a rotina "Reimprimir Cupom" no menu do equipamento Smart;

**Processo de implementação:**

1. Atualizar o Easy.Mobile com pacote (Patch) na versão **20231201** ou superior.
2. Criar uma nova tarefa no Schedule chamado a rotina EMT_JFVDA;
(`A tarefa poderá ser criada com a recorrência "sempre ativa" assim garantirá sempre a execução.`)

> _Caso não deseje imprimir o cupom fiscal o sistema sempre irá considerar o parâmetro (EM_FVDABT - Informa se grava os dados de documentos dentro da transação), como verdadeiro gravando as informações de documento fiscal. Caso não exista deverá ser criado no ambiente Protheus._

> _Nome do Parametro: EM_FVDABT_<br>
> _Tipo: Lógico_<br>
> _Conteúdo: .T. (Default .F.)_<br>
> _Descrição: Informa se grava os dados de documentos dentro da transação;_<br>

**Utilização do Recurso:**

Quando acessar a parte da pagamentos e estiver concluído o sistema irá apresentar uma pergunta na tela "Deseja imprimir o cupom fiscal", caso informe "cancelar" será processado a venda imediatamente liberando o ponto de venda para outra operação.

https://github.com/EASY-ANALYTICS/easydocs/assets/20743337/a3d6c762-4004-412d-afa2-512e7a5385ef

Observação: Para que a mensagem seja apresentada, depois de executado o procedimento deverá ser iniciado um chamado via portal do cliente TOTVS solicitando a ativação da pergunta "deseja imprimir o cupom fiscal?", caso contrário a mensagem não será apresentada.
