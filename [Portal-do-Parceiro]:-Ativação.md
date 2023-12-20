Essa documentação descreve o processo para realizar a publicação e a ativação do portal do parceiro (Integrado com o Manutenção de Ativos);

1. Aplicar o Patch no ERP PROTHEUS atualizado na sua versão;
2. Publicar os artefatos do portal (HTML);


**Arquivos para Download: <br>**
link: [Artefatos do Portal do Parceiro](https://drive.google.com/drive/folders/1lflFqpGAMYYO1jJrfFOit_prP3ooy9PS?usp=drive_link)

**Configuração:**

Necessário realizar a edição do arquivo localizado na pasta **"JS"** com nome **"custom-init"**

Nas linhas iniciais terá o conteúdo:

> var url = "http://setelocsa150020.protheus.cloudtotvs.com.br:1656/rest"; <br>
> var userAuth = {<br>
>     username: "api",<br>
>     password: "sete@1007"<br>
>   };<br>
> var urlFiles = ""; <br>
> var cnpj_empresa = "20611180000155"<br>

<br>
Deverá editar o arquivo e realizar a manutenção informando:

* url = Informar a URL REST
* username= Usuário do REST
* password= Senha do REST
* cnpj_empresa= CNPJ da empresa utilizada

Depois de realizar essa manutenção no arquivo o ambiente estará pronto para ser iniciado.

