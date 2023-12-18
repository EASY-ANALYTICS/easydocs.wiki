**Introdução:**

Se na sua operação há a necessidade de emitir Cupom Fiscal (NFC-e), o Easy.Mobile oferece a opção de perguntar: 'Deseja imprimir o Cupom Fiscal?' Se confirmado, o sistema envia os dados para o ERP e aguarda o retorno para garantir o processamento bem-sucedido da impressão do Cupom Fiscal, seguindo um processo padrão. Se a opção 'Não (Cancelar)' for selecionada, o sistema encaminhará imediatamente as informações para o ERP, sem esperar mais pelo processo de impressão.

**Benefícios:**

* Sem a obrigatoriedade do cupom fiscal, o sistema estará pronto para uma nova venda;
* Agiliza o processamento da operação se o cliente optar por não imprimir o cupom."

**Processo de implementação:**

1. Atualizar o Easy.Mobile com pacote (Patch) na versão **20231218** ou mais atualizado.
2. Criar uma nova tarefa no Schedule chamado a rotina EMT_JFVDA;

> _Caso não deseje imprimir o cupom fiscal o sistema sempre irá considerar o parâmetro (EM_FVDABT - Informa se grava os dados de documentos dentro da transação), como verdadeiro gravando as informações de documento fiscal._


`Maickon Queiroz`